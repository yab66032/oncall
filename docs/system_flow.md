# SuperBizAgent 系统运行流程文档

## 概述

本文档详细描述了从前端发送信息后，经过main.py的整体运行流程，精确到.py文件级别。

---

## 1. 应用启动阶段 (`app/main.py`)

当应用启动时：

- **Lifespan管理**：通过`lifespan()`函数管理应用生命周期
- **Milvus连接**：调用`milvus_manager.connect()`连接向量数据库
- **路由注册**：注册4个主要路由模块
  - `health.router` - 健康检查
  - `chat.router` - 对话接口（前缀`/api`）
  - `file.router` - 文件管理（前缀`/api`）
  - `aiops.router` - AIOps智能运维（前缀`/api`）

---

## 2. 前端请求处理流程

### 场景A：普通对话请求 (`POST /api/chat`)

**请求流程**：
```
前端 → main.py → chat.py → rag_agent_service.py → LangGraph Agent → 工具调用 → 返回结果
```

**详细步骤**：

1. **接收请求**：`chat.py`接收`ChatRequest`（包含`id`和`question`）
2. **调用服务**：调用`rag_agent_service.query(question, session_id)`
3. **初始化Agent**：`rag_agent_service._initialize_agent()`
   - 获取MCP客户端：`get_mcp_client_with_retry()`
   - 加载MCP工具：`mcp_client.get_tools()`
   - 合并工具：本地工具(`retrieve_knowledge`, `get_current_time`) + MCP工具
   - 创建Agent：`create_agent(model, tools, checkpointer)`
4. **构建消息**：`[SystemMessage, HumanMessage]`
5. **执行Agent**：`agent.ainvoke(input, config)`
6. **返回结果**：提取最后一条消息的`content`

### 场景B：流式对话请求 (`POST /api/chat_stream`)

**请求流程**：
```
前端 → main.py → chat.py → rag_agent_service.py → LangGraph Agent → SSE事件流
```

**详细步骤**：

1. **接收请求**：同普通对话
2. **流式处理**：`rag_agent_service.query_stream(question, session_id)`
3. **SSE事件生成**：
   - `content`事件：文本内容块
   - `tool_call`事件：工具调用状态
   - `complete`事件：完成信号
   - `error`事件：错误信息
4. **返回SSE流**：`EventSourceResponse(event_generator())`

### 场景C：AIOps诊断请求 (`POST /api/aiops`)

**请求流程**：
```
前端 → main.py → aiops.py → aiops_service.py → Plan-Execute-Replan工作流 → SSE事件流
```

**详细步骤**：

1. **接收请求**：`AIOpsRequest`（包含`session_id`）
2. **调用服务**：`aiops_service.diagnose(session_id)`
3. **执行工作流**：`aiops_service.execute(user_input, session_id)`
   - **初始化状态**：`PlanExecuteState`
   - **流式执行**：`graph.astream(input, config, stream_mode="updates")`
4. **节点执行**：
   - **Planner节点**：制定执行计划
     - 查询内部文档：`retrieve_knowledge.ainvoke()`
     - 获取工具列表：本地工具 + MCP工具
     - 生成计划：`planner_chain.ainvoke()`
   - **Executor节点**：执行单个步骤
     - 创建LLM：`ChatQwen`绑定工具
     - 创建ToolNode：`ToolNode(all_tools)`
     - 执行工具调用：`tool_node.ainvoke()`
     - 生成结果：`llm_with_tools.ainvoke()`
   - **Replanner节点**：重新规划或生成最终响应
     - 评估已执行步骤
     - 决策：`continue`、`replan`、`respond`
     - 生成最终响应：`_generate_response()`
5. **返回SSE流**：包含`plan`、`step_complete`、`report`、`complete`事件

---

## 3. 关键组件说明

### 工具系统 (`app/tools/`)

- **`retrieve_knowledge`**：从Milvus向量数据库检索知识
- **`get_current_time`**：获取当前时间
- **MCP工具**：通过`mcp_client`动态加载

### MCP客户端 (`app/agent/mcp_client.py`)

- **单例模式**：全局唯一实例
- **重试机制**：`retry_interceptor`实现指数退避重试
- **多服务器支持**：配置多个MCP服务器（cls、monitor）

### 向量存储 (`app/services/vector_store_manager.py`)

- **Milvus集成**：使用`langchain_milvus.Milvus`
- **批量处理**：支持批量添加文档
- **相似度搜索**：支持K近邻搜索

### 配置管理 (`app/config.py`)

- **环境变量**：从`.env`文件加载
- **DashScope配置**：API密钥、模型名称
- **Milvus配置**：主机、端口
- **RAG配置**：top_k、模型选择

---

## 4. 数据流示例

### 普通对话数据流

```
1. 前端发送: {"Id": "session-123", "Question": "什么是向量数据库？"}
2. chat.py接收: ChatRequest(id="session-123", question="什么是向量数据库？")
3. rag_agent_service.query():
   - 初始化Agent（加载工具）
   - 构建消息: [SystemMessage, HumanMessage]
   - 执行Agent: agent.ainvoke()
   - 工具调用: retrieve_knowledge("向量数据库")
   - 返回结果: "向量数据库是一种..."
4. chat.py返回: {"code": 200, "data": {"answer": "向量数据库是..."}}
```

### AIOps诊断数据流

```
1. 前端发送: {"session_id": "session-123"}
2. aiops.py接收: AIOpsRequest(session_id="session-123")
3. aiops_service.diagnose():
   - 执行固定任务描述
   - Planner: 制定6步计划
   - Executor: 逐步执行
   - Replanner: 评估并生成报告
4. 返回SSE流: plan → step_complete → report → complete
```

---

## 5. 错误处理机制

- **工具调用失败**：MCP重试拦截器自动重试3次
- **Agent执行异常**：捕获异常并返回错误信息
- **流式中断**：SSE事件流包含错误事件
- **会话管理**：支持清空会话历史

---

## 6. 文件结构概览

```
app/
├── main.py                    # FastAPI应用入口
├── config.py                  # 配置管理
├── api/
│   ├── chat.py               # 对话接口
│   ├── aiops.py              # AIOps诊断接口
│   ├── health.py             # 健康检查
│   └── file.py               # 文件管理
├── services/
│   ├── rag_agent_service.py  # RAG Agent服务
│   ├── aiops_service.py      # AIOps服务
│   ├── vector_store_manager.py # 向量存储管理
│   └── vector_embedding_service.py # 向量嵌入服务
├── agent/
│   ├── mcp_client.py         # MCP客户端管理
│   └── aiops/
│       ├── state.py          # 状态定义
│       ├── planner.py        # Planner节点
│       ├── executor.py       # Executor节点
│       ├── replanner.py      # Replanner节点
│       └── utils.py          # 工具函数
├── tools/
│   ├── knowledge_tool.py     # 知识检索工具
│   └── time_tool.py          # 时间工具
├── models/
│   ├── request.py            # 请求模型
│   ├── response.py           # 响应模型
│   └── aiops.py              # AIOps模型
└── core/
    └── milvus_client.py      # Milvus客户端
```

---

## 7. 技术栈

- **Web框架**：FastAPI
- **AI框架**：LangChain + LangGraph
- **大模型**：阿里千问 (ChatQwen)
- **向量数据库**：Milvus
- **工具协议**：MCP (Model Context Protocol)
- **流式传输**：SSE (Server-Sent Events)

---

*文档生成时间：2026-05-07*
