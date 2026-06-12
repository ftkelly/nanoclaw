# Trae Agent 代码维基 (Code Wiki)

> **项目简介**: Trae Agent 是一个基于大语言模型（LLM）的通用软件工程任务 Agent。它提供强大的 CLI 接口，能够理解自然语言指令，并通过调用各种工具（文件编辑、Shell 执行、代码思考等）来执行复杂的软件工程工作流。
>
> **技术栈**: Python 3.12+, YAML, asyncio
>
> **版本**: 0.1.0
>
> **License**: MIT

---

## 1. 项目整体架构

### 1.1 架构总览

Trae Agent 采用**分层模块化**架构设计，核心思想是将 LLM 推理、工具调用、配置管理、用户交互与轨迹记录解耦。整体数据流如下：

```
┌──────────────────────┐      ┌──────────────────────┐      ┌──────────────────────┐
│   CLI (trae-cli)     │─────▶│     Agent 层         │─────▶│   LLM Clients 层      │
│ (cli.py)             │      │ (base_agent,         │      │ (openai, anthropic,   │
│                      │      │  trae_agent,         │      │  azure, google,       │
│ 解析命令/配置/任务    │      │  agent.py)           │      │  doubao, ollama,      │
└──────────────────────┘      │                      │      │  openrouter)          │
                              │ 管理任务生命周期     │      └──────────────────────┘
                              │ 循环思考-调用工具    │
                              │ 维护消息上下文       │
┌──────────────────────┐      │                      │      ┌──────────────────────┐
│   工具 (Tools)       │◀─────│                      │─────▶│  工具基础 (utils)     │
│ bash_tool, edit_tool,│      │                      │      │ config, trajectory,    │
│ json_edit_tool,      │      │                      │      │ lake_view, mcp_client, │
│ sequential_thinking, │      │                      │      │ cli console,           │
│ task_done, ckg, mcp  │      │                      │      │ llm_basics             │
└──────────────────────┘      └──────────────────────┘      └──────────────────────┘
                                      │
                                      ▼
                             ┌──────────────────────┐
                             │ Docker 执行环境      │
                             │ (docker_manager,      │
                             │  docker_tool_executor)│
                             └──────────────────────┘
```

### 1.2 核心目录结构

```
trae-agent/
├── trae_agent/                     # 核心 Python 包
│   ├── __init__.py                 # 暴露主要公开类（BaseAgent, TraeAgent, Tool, LLMClient）
│   ├── cli.py                      # 命令行入口 (trae-cli)
│   ├── agent/                      # Agent 核心逻辑
│   │   ├── __init__.py
│   │   ├── agent.py                # 顶层 Agent 包装器（编排 Docker/MCP/Console）
│   │   ├── base_agent.py           # BaseAgent 抽象基类（核心执行循环）
│   │   ├── trae_agent.py           # TraeAgent 具体实现（软件工程场景）
│   │   ├── agent_basics.py         # 数据结构：AgentExecution/AgentStep/AgentState
│   │   └── docker_manager.py       # Docker 容器生命周期管理
│   ├── tools/                      # 工具模块（Agent 与外部世界交互的唯一通道）
│   │   ├── __init__.py             # tools_registry 注册表
│   │   ├── base.py                 # Tool/ToolCall/ToolExecutor 抽象基类
│   │   ├── bash_tool.py            # Shell 命令执行工具
│   │   ├── edit_tool.py            # 文本文件编辑工具（str_replace 模式）
│   │   ├── edit_tool_cli.py        # 编辑工具 CLI 版本（供 Docker 模式使用）
│   │   ├── json_edit_tool.py       # JSON 文件编辑工具
│   │   ├── json_edit_tool_cli.py   # JSON 编辑工具 CLI 版本
│   │   ├── sequential_thinking_tool.py  # 结构化思考工具
│   │   ├── task_done_tool.py       # 任务完成声明工具
│   │   ├── mcp_tool.py             # MCP（Model Context Protocol）工具桥接
│   │   ├── docker_tool_executor.py # Docker 环境下的工具执行器
│   │   ├── ckg/                    # Code Knowledge Graph（CKG）数据库
│   │   └── run.py                  # 工具运行辅助
│   ├── prompt/                     # Prompt 模板
│   │   ├── __init__.py
│   │   └── agent_prompt.py         # TRAE_AGENT_SYSTEM_PROMPT（角色定义与工具使用规范）
│   ├── utils/                      # 通用工具模块
│   │   ├── config.py               # YAML/JSON 配置解析与合并
│   │   ├── constants.py            # 项目常量
│   │   ├── legacy_config.py        # 旧版 JSON 配置兼容层
│   │   ├── lake_view.py            # 精简摘要生成（Lakeview）
│   │   ├── mcp_client.py           # MCP 协议客户端实现
│   │   ├── trajectory_recorder.py  # 执行轨迹记录（JSON 持久化）
│   │   ├── cli/                    # CLI 交互 / 控制台输出
│   │   │   ├── cli_console.py      # CLIConsole 抽象
│   │   │   ├── console_factory.py  # 工厂：simple / rich
│   │   │   ├── simple_console.py   # 简洁文本输出
│   │   │   └── rich_console.py     # 基于 textual 的富交互 UI
│   │   └── llm_clients/            # 多模型供应商客户端
│   │       ├── llm_client.py       # LLMClient 调度中心（按 provider 分发）
│   │       ├── llm_basics.py       # 通用数据结构：LLMMessage/LLMResponse/LLMUsage
│   │       ├── base_client.py      # BaseLLMClient 抽象
│   │       ├── retry_utils.py      # 请求重试策略
│   │       ├── openai_client.py    # OpenAI / 兼容协议
│   │       ├── anthropic_client.py # Anthropic Claude
│   │       ├── azure_client.py     # Azure OpenAI
│   │       ├── google_client.py    # Google Gemini
│   │       ├── doubao_client.py    # 字节跳动 Doubao
│   │       ├── ollama_client.py    # 本地 Ollama
│   │       ├── openrouter_client.py# OpenRouter 聚合
│   │       └── readme.md
│   └── dist/                       # 构建产物（PyInstaller 打包的工具二进制）
│       └── dist_tools/             # (edit_tool, json_edit_tool)
├── evaluation/                     # 评测框架（SWE-bench 等）
│   ├── patch_selection/            # Patch 选择与评估
│   ├── run_evaluation.py
│   ├── setup.sh
│   └── utils.py
├── tests/                          # 单元测试
├── docs/                           # 文档与路线图
├── trae_config.yaml.example        # YAML 配置模板（推荐）
├── trae_config.json.example        # JSON 配置模板（旧版）
├── pyproject.toml                  # 项目定义与依赖
└── Makefile                        # 开发辅助脚本
```

---

## 2. 主要模块职责

### 2.1 `agent` 模块 — Agent 核心编排

| 文件 | 职责 |
|------|------|
| `agent.py` | 最上层的 Agent 包装类：根据配置实例化具体 Agent（TraeAgent），管理 TrajectoryRecorder、CLIConsole、MCP 初始化与清理、Docker 模式。提供 `run()` 异步方法作为任务执行入口。 |
| `base_agent.py` | `BaseAgent` 抽象基类，实现 **"思考-调用-反思"** 的核心循环（`execute_task()` → `_run_llm_step()` → `_tool_call_handler()`）。定义工具调用、消息上下文管理、token 统计、CLI 状态更新、轨迹记录等通用逻辑。 |
| `trae_agent.py` | `TraeAgent` 具体实现，面向软件工程任务：定义系统 prompt、处理 `project_path`/`issue`/`must_patch`/`patch_path` 任务参数，实现 `task_done` 工具的完成检测、生成 git diff。 |
| `agent_basics.py` | 数据结构：`AgentExecution`（执行总览）、`AgentStep`（单步状态：THINKING/CALLING_TOOL/REFLECTING/COMPLETED/ERROR）、`AgentState`、`AgentError`。 |
| `docker_manager.py` | Docker 容器的创建、启动、挂载、销毁，负责把工具二进制与代码映射到容器内执行。 |

### 2.2 `tools` 模块 — 与世界交互的通道

Agent 与外部环境（文件系统、Shell、网络、第三方 MCP 工具）的唯一交互方式。所有工具继承自 `Tool` 基类，并通过 `tools_registry` 字典注册。

| 工具 | 职责 |
|------|------|
| `BashTool` | 执行 Shell 命令（持久化会话，带超时与输出截断）。 |
| `TextEditorTool` | 基于字符串替换的文本编辑：view / str_replace / insert / undo_edit / create_file / write_to_file。 |
| `JSONEditTool` | 基于 JSONPath 的 JSON 文件修改（insert / upsert / delete）。 |
| `SequentialThinkingTool` | 结构化「思考」工具，帮助模型在调用工具前组织思路（不会产生副作用，纯文本记录）。 |
| `TaskDoneTool` | 任务完成声明工具；触发 `BaseAgent` 跳出执行循环并进入 completion 判定。 |
| `CKGTool` | 代码知识图谱查询（基于 tree-sitter 解析）。 |
| `MCPTool` | Model Context Protocol 桥接工具，动态发现并注册 MCP 服务器暴露的工具。 |

### 2.3 `utils/llm_clients` 模块 — 多供应商 LLM 适配

核心思想是 **统一接口 + 按 provider 分发**。`LLMClient` 根据 `model_config.model_provider.provider` 字段实例化对应供应商客户端。所有客户端继承 `BaseLLMClient`，统一返回 `LLMResponse`，内部包含文本内容、tool_calls、token 使用量（`LLMUsage`）。

**支持的供应商**：OpenAI、Anthropic Claude、Azure OpenAI、Google Gemini、字节 Doubao、Ollama（本地）、OpenRouter（聚合）。

关键协议要点：
- 所有供应商的原生 tool_calls 格式都会被规范化为 `ToolCall(name, call_id, arguments, id)`。
- 所有供应商的使用量都会被规范化为 `LLMUsage(input_tokens, output_tokens, reasoning_tokens, cache_*)`。
- Anthropic 支持 prompt caching 与 system prompt 分区。
- OpenAI 支持 strict mode 的 JSON Schema（自动补充 `additionalProperties: false`）。

### 2.4 `utils` 模块 — 基础设施

| 组件 | 职责 |
|------|------|
| `config.py` | YAML/JSON 配置加载与合并（CLI > 配置文件 > 环境变量 > 默认值）。核心数据类：`Config`、`AgentConfig`、`TraeAgentConfig`、`ModelConfig`、`ModelProvider`、`MCPServerConfig`、`LakeviewConfig`。 |
| `trajectory_recorder.py` | 记录每次执行的完整轨迹：task、provider、model、max_steps、每步状态（THINKING/tool_calls/tool_results/reflection/error）、最终结果。输出为 JSON，可复现与分析。 |
| `lake_view.py` | 将 Agent 的思考-执行过程压缩成可读的精简摘要。 |
| `mcp_client.py` | MCP 协议客户端：支持 stdio、SSE、HTTP streamable、WebSocket 四种传输；动态工具发现与调用。 |
| `cli/cli_console.py` 系列 | CLI 控制台抽象：`SIMPLE` 模式输出文本，`RICH` 模式基于 `textual` 提供类 TUI。 |

---

## 3. 关键类与函数说明

### 3.1 `Agent` （[agent.py](file:///workspace/trae-agent/trae_agent/agent/agent.py)）

**职责**: 顶层入口，负责配置的装配、生命周期的管理。

**构造参数**:
- `agent_type`: 字符串，目前只支持 `"trae_agent"`；内部映射为 `AgentType` 枚举。
- `config`: `Config` 实例（包含 `trae_agent`、`model_providers`、`models`、`mcp_servers` 等配置节）。
- `trajectory_file`: 轨迹输出文件路径；若为 `None` 则自动生成 `trajectories/trajectory_<timestamp>.json`。
- `cli_console`: `CLIConsole` 实例（simple 或 rich）。
- `docker_config` / `docker_keep`: Docker 模式配置（容器镜像、Dockerfile、容器 ID、持久化选项）。

**关键方法**:

- `async run(task, extra_args=None, tool_names=None) -> AgentExecution`
  - **用途**: 执行一次 Agent 任务的完整生命周期。
  - **流程**: 1) 调用底层 Agent 的 `new_task()` 构建初始 system + user 消息；2) 若启用 MCP，则调用 `initialise_mcp()` 动态发现工具；3) 调用 `execute_task()` 进入核心循环；4) 确保 MCP 客户端清理（`cleanup_mcp_clients()`）与 CLI 控制台刷新。

### 3.2 `BaseAgent` （[base_agent.py](file:///workspace/trae-agent/trae_agent/agent/base_agent.py)）

**职责**: 定义 Agent 的核心循环与可扩展点。子类通过重写下列方法定制行为。

**关键属性**:
- `_llm_client: LLMClient` — 当前任务绑定的 LLM 客户端。
- `_tools: list[Tool]` — 可用工具列表。
- `_tool_caller: ToolExecutor | DockerToolExecutor` — 负责调用工具（Docker 模式替换为 DockerToolExecutor）。
- `_initial_messages: list[LLMMessage]` — 任务开始前的 system/user 消息。
- `_max_steps: int` — 最大步数，防止无限循环。

**核心方法**:

- `async execute_task() -> AgentExecution`
  - **主循环**：按 `step_number` 从 1 到 `_max_steps` 迭代，每步调用 `_run_llm_step()`。循环结束时统计 token 用量、执行时间、最终状态（RUNNING / COMPLETED / ERROR）。

- `async _run_llm_step(step, messages, execution) -> list[LLMMessage]`
  - 1) 更新状态为 **THINKING**；2) 调用 `llm_client.chat()` 获取 `LLMResponse`；3) 根据 completion 指示（`llm_indicates_task_completed`）判断是否完成；4) 否则进入 `_tool_call_handler` 工具调用分支。

- `async _tool_call_handler(tool_calls, step) -> list[LLMMessage]`
  - 支持 `parallel_tool_call`（并行 `asyncio.gather`）与 `sequential_tool_call`（顺序 await）两种模式，由 `ModelConfig.parallel_tool_calls` 控制。将每个工具执行结果包装为 `LLMMessage(role="user", tool_result=...)` 喂给下一轮。

- `reflect_on_result(tool_results) -> str | None`
  - 钩子：对失败的工具调用生成反思文本，附加为一条 assistant 消息。默认实现为对每个失败生成一句提示。`TraeAgent` 覆盖为 `None`（不启用反思）。

- `llm_indicates_task_completed(llm_response) -> bool`
  - 判定 LLM 是否声明任务完成。默认检查文本关键词；`TraeAgent` 覆盖为检查是否调用 `task_done` 工具。

### 3.3 `TraeAgent` （[trae_agent.py](file:///workspace/trae-agent/trae_agent/agent/trae_agent.py)）

**职责**: 面向软件工程任务的具体 Agent 实现。

**独有字段**:
- `project_path: str` — 代码仓库路径。
- `must_patch: str` — 是否要求产生代码变更（`"true"` 时，如果 `git diff` 为空则任务不算完成）。
- `patch_path: str | None` — 若提供，执行结束时将 git diff 写入该文件。
- `mcp_servers_config` / `allow_mcp_servers` / `mcp_tools` / `mcp_clients` — MCP 工具管理。

**关键方法**:

- `new_task(task, extra_args, tool_names=None)`
  - 解析 `project_path` / `issue` / `base_commit` / `must_patch` / `patch_path`；拼接 system prompt（`TRAE_AGENT_SYSTEM_PROMPT`）与 user prompt（项目路径 + 问题描述）；启动 TrajectoryRecorder。

- `async initialise_mcp()` / `async discover_mcp_tools()`
  - 遍历 `mcp_servers_config` 中声明的服务器，调用 `MCPClient.connect_and_discover()` 动态注册工具；失败时静默跳过。

- `get_git_diff() -> str` / `remove_patches_to_tests(model_patch) -> str`
  - `get_git_diff`：生成当前工作区相对 `base_commit`（若提供）或 HEAD 的 diff。
  - `remove_patches_to_tests`：过滤 patch 中对测试目录的变更，用于 SWE-bench 类评测场景（防止模型通过改写测试「骗分」）。

### 3.4 `Tool` & `ToolExecutor` （[tools/base.py](file:///workspace/trae-agent/trae_agent/tools/base.py)）

**`Tool`（抽象基类）**:
- `abstract get_name() -> str`
- `abstract get_description() -> str`
- `abstract get_parameters() -> list[ToolParameter]`
- `abstract async execute(arguments: ToolCallArguments) -> ToolExecResult`
- `json_definition() -> dict` — 生成符合 LLM tool-calling 规范的 JSON Schema。针对 `openai` 自动启用 strict mode（`additionalProperties: false`、可选参数标记 `nullable`）。

**`ToolExecutor`**:
- `execute_tool_call(tool_call) -> ToolResult` — 通过归一化的工具名（小写+去下划线）查找并调用；统一捕获异常转为 `ToolResult(success=False)`。
- `parallel_tool_call(tool_calls)` / `sequential_tool_call(tool_calls)` — 并行 vs 顺序调用。
- `close_tools()` — 释放每个工具的资源（BashTool 的子进程、MCP 连接等）。

### 3.5 `LLMClient` （[utils/llm_clients/llm_client.py](file:///workspace/trae-agent/trae_agent/utils/llm_clients/llm_client.py)）

**职责**: 多供应商调度中心。

**构造逻辑**:
```
根据 model_config.model_provider.provider (enum)
→ OPENAI     → OpenAIClient
→ ANTHROPIC  → AnthropicClient
→ AZURE      → AzureClient
→ DOUBAO     → DoubaoClient
→ OLLAMA     → OllamaClient
→ OPENROUTER → OpenRouterClient
→ GOOGLE     → GoogleClient
```

**方法**:
- `chat(messages, model_config, tools, reuse_history=True) -> LLMResponse`
- `set_trajectory_recorder(recorder)` — 将轨迹记录器透传给底层客户端。

### 3.6 `Config` （[utils/config.py](file:///workspace/trae-agent/trae_agent/utils/config.py)）

**职责**: YAML/JSON 配置解析、CLI 与环境变量覆盖。

**优先级**: `CLI 参数 > 配置文件 > 环境变量（<PROVIDER>_API_KEY, <PROVIDER>_BASE_URL）> 默认值`

**数据类**:
- `Config` — 根配置；`create()` 工厂方法接受 `.yaml` / `.yml` / `.json`。
- `AgentConfig` — Agent 通用配置（model, tools, max_steps 等）。
- `TraeAgentConfig(AgentConfig)` — TraeAgent 专属配置（enable_lakeview, mcp_servers_config, allow_mcp_servers）。
- `ModelConfig` — 模型配置（model, temperature, top_p, top_k, parallel_tool_calls, max_retries, max_tokens/max_completion_tokens）。
- `ModelProvider` — 供应商配置（provider, api_key, base_url, api_version）。
- `MCPServerConfig` — MCP 服务器配置（stdio / SSE / HTTP / WebSocket）。

### 3.7 `TrajectoryRecorder` （[utils/trajectory_recorder.py](file:///workspace/trae-agent/trae_agent/utils/trajectory_recorder.py)）

**职责**: 结构化记录 Agent 的完整执行过程，用于调试、复现与研究。

**关键方法**:
- `start_recording(task, provider, model, max_steps)`
- `record_agent_step(step_number, state, llm_messages, llm_response, tool_calls, tool_results, reflection, error)`
- `finalize_recording(success, final_result)`

### 3.8 `MCPClient` （[utils/mcp_client.py](file:///workspace/trae-agent/trae_agent/utils/mcp_client.py)）

**职责**: 连接 MCP 服务器，将其暴露的工具动态注册为 `Tool`。

**传输协议支持**: stdio（本地子进程）、SSE、streamable HTTP、WebSocket。

**关键方法**:
- `async connect_and_discover(server_name, mcp_server_config, mcp_tools, provider)` — 连接、列出工具、动态注册。
- `async cleanup(server_name)` — 关闭连接，释放资源。

---

## 4. 依赖关系

### 4.1 模块间依赖图（简化版）

```
cli.py
 └──▶ agent/agent.py  (Agent)
       ├──▶ agent/trae_agent.py  (TraeAgent)
       │    ├──▶ agent/base_agent.py  (BaseAgent)
       │    │    ├──▶ utils/llm_clients/llm_client.py  (LLMClient)
       │    │    │    └──▶ utils/llm_clients/{openai,anthropic,azure,google,doubao,ollama,openrouter}_client.py
       │    │    ├──▶ tools/__init__.py  (tools_registry)
       │    │    │    └──▶ tools/base.py, bash_tool.py, edit_tool.py, json_edit_tool.py, sequential_thinking_tool.py, task_done_tool.py, mcp_tool.py, ckg_tool.py
       │    │    ├──▶ tools/docker_tool_executor.py
       │    │    │    └──▶ agent/docker_manager.py
       │    │    ├──▶ utils/mcp_client.py
       │    │    ├──▶ utils/trajectory_recorder.py
       │    │    └──▶ utils/cli/cli_console.py
       │    └──▶ prompt/agent_prompt.py
       ├──▶ utils/config.py  (Config / TraeAgentConfig)
       └──▶ utils/cli/console_factory.py
```

### 4.2 关键模块依赖关系矩阵

| 消费者模块 | 依赖的模块 | 用途 |
|-----------|-----------|------|
| `agent/trae_agent.py` | `agent/base_agent.py`, `prompt/agent_prompt.py`, `tools/__init__.py`, `utils/mcp_client.py`, `utils/config.py` | 继承 BaseAgent；组装系统 prompt；调用工具注册；管理 MCP；解析任务参数 |
| `agent/base_agent.py` | `tools/base.py`, `agent/docker_manager.py`, `utils/llm_clients/llm_client.py`, `utils/llm_clients/llm_basics.py`, `utils/trajectory_recorder.py`, `utils/cli/cli_console.py` | 定义 Agent 通用的「思考-工具调用」循环；对接 TrajectoryRecorder 和 CLIConsole |
| `utils/llm_clients/llm_client.py` | `utils/llm_clients/base_client.py`, 各供应商客户端 | 多供应商调度中心；统一封装为 `LLMResponse` |
| `tools/base.py` | （无内部依赖，纯数据结构） | 定义 Tool/ToolCall/ToolResult/ToolExecutor 协议 |
| `cli.py` | `agent/agent.py`, `utils/config.py`, `utils/cli/*` | 解析命令行 → 装配 Config → 实例化 Agent → 异步执行 |
| `utils/mcp_client.py` | `mcp` 第三方库, `tools/base.py` | MCP 协议握手、工具发现与桥接 |
| `tools/docker_tool_executor.py` | `agent/docker_manager.py`, `tools/base.py` | 在容器内执行 edit_tool / bash / json_edit_tool（通过挂载的二进制） |

### 4.3 第三方依赖（节选，源自 [pyproject.toml](file:///workspace/trae-agent/pyproject.toml)）

| 依赖 | 用途 |
|------|------|
| `openai >= 1.86.0` | OpenAI 兼容协议（openai、doubao、openrouter、azure 客户端共享） |
| `anthropic <= 0.60.0` | Anthropic Claude SDK |
| `google-genai` | Google Gemini SDK |
| `ollama` | 本地 Ollama 推理 |
| `mcp == 1.12.2` | Model Context Protocol SDK |
| `click` | CLI 参数解析 |
| `asyncclick` | 异步 CLI 支持 |
| `rich`, `textual` | Rich 模式控制台与 TUI（lakeview 摘要与交互模式） |
| `pyyaml` | YAML 配置解析 |
| `pydantic` | 配置数据校验 |
| `python-dotenv` | .env 文件加载 |
| `tree-sitter`, `tree-sitter-languages` | CKGTool 代码解析 |
| `jsonpath-ng` | JSON 路径查询（JSONEditTool） |
| `socksio` | 异步 IO 工具 |
| `ruff` | 代码风格检查 |
| `pyinstaller` | 打包 edit_tool / json_edit_tool 为二进制（Docker 模式使用） |

---

## 5. 项目运行方式

### 5.1 环境准备

```bash
# 1. 克隆仓库
git clone https://github.com/bytedance/trae-agent.git
cd trae-agent

# 2. 同步依赖（推荐使用 UV）
uv sync --all-extras
source .venv/bin/activate
```

### 5.2 配置文件

复制模板并修改：

```bash
cp trae_config.yaml.example trae_config.yaml
```

最小可用 `trae_config.yaml` 示例：

```yaml
agents:
  trae_agent:
    enable_lakeview: true
    model: trae_agent_model
    max_steps: 200
    tools:
      - bash
      - str_replace_based_edit_tool
      - sequentialthinking
      - task_done

model_providers:
  anthropic:
    api_key: sk-ant-xxxxxxxxxxxx              # 也可通过 ANTHROPIC_API_KEY 环境变量设置
    provider: anthropic

models:
  trae_agent_model:
    model_provider: anthropic
    model: claude-sonnet-4-20250514
    temperature: 0.5
    max_tokens: 4096
    parallel_tool_calls: true
    max_retries: 3
    top_p: 1.0
    top_k: 0
```

> 可配置的供应商：`openai` / `anthropic` / `azure` / `google` / `doubao` / `ollama` / `openrouter`。
>
> 优先级：CLI 参数 > 配置文件 > 环境变量（`<PROVIDER>_API_KEY`, `<PROVIDER>_BASE_URL`）> 默认值。

### 5.3 常用命令

```bash
# 执行一次性任务（最常用）
trae-cli run "请在 README.md 中补充运行方式章节"

# 指定模型与供应商（覆盖配置文件）
trae-cli run "修复 main.py 中的 bug" --provider openai --model gpt-4o

# 指定工作目录
trae-cli run "为 utils 模块添加单元测试" --working-dir /path/to/project

# 强制要求产生代码 patch
trae-cli run "修复登录逻辑中的 SQL 注入问题" --must-patch

# 保存执行轨迹
trae-cli run "重构数据库模块" --trajectory-file debug_session.json

# 查看配置
trae-cli show-config

# 查看可用工具
trae-cli tools

# 交互式模式（支持多轮对话）
trae-cli interactive --provider anthropic --model claude-sonnet-4-20250514
```

### 5.4 Docker 模式

Trae Agent 支持在隔离的 Docker 容器中执行工具，防止对本地环境产生不可逆变更。

```bash
# 指定一个官方 Python 镜像
trae-cli run "编写一个 hello world Python 脚本" --docker-image python:3.12

# 从本地 Dockerfile 构建运行环境
trae-cli run "安装依赖并跑测试" --dockerfile-path ./Dockerfile

# 附加到已存在的容器
trae-cli run "分析日志" --docker-container-id <container-id>

# 加载本地镜像 tar
trae-cli run "执行任务" --docker-image-file ./trae_agent_custom.tar

# 任务结束后删除容器
trae-cli run "执行任务" --docker-image python:3.12 --docker-keep false
```

**Docker 模式原理**：首次运行时，通过 `pyinstaller` 把 `edit_tool_cli.py` 与 `json_edit_tool_cli.py` 打包为二进制，放入 `trae_agent/dist/`。启动容器时将该目录与代码目录一同挂载到容器内的 `/workspace`，`DockerToolExecutor` 通过 `docker exec` 在容器内调用这些二进制或执行 Shell 命令。

### 5.5 MCP（Model Context Protocol）扩展

在 `trae_config.yaml` 中添加 MCP 服务配置：

```yaml
agents:
  trae_agent:
    allow_mcp_servers:
      - playwright

mcp_servers:
  playwright:
    command: npx
    args:
      - "@playwright/mcp@0.0.27"
    description: Playwright browser automation tools
```

MCP 工具在 `TraeAgent.initialise_mcp()` 启动时被动态发现并注册到 `self._tools`，可被 LLM 直接调用。支持的传输方式：stdio、SSE、streamable HTTP、WebSocket。

### 5.6 开发与测试

```bash
# 运行单元测试
pytest tests/

# 代码风格检查
ruff check trae_agent/

# 查看 pre-commit 钩子
cat .pre-commit-config.yaml
```

---

## 6. 执行流程图（单次任务）

```
用户输入 (trae-cli run "...")
       │
       ▼
[cli.py] click 解析参数 → resolve_config_file() → Config.create() → resolve_config_values()
       │
       ▼
[agent.py:Agent] __init__()
  ├─ 根据 AgentType 实例化 TraeAgent（含 DockerToolExecutor 选择）
  ├─ 初始化 TrajectoryRecorder
  └─ 绑定 CLIConsole（Simple / Rich）
       │
       ▼
Agent.run(task, extra_args)
  ├─ TraeAgent.new_task() → 组装 system + user 消息
  ├─ TraeAgent.initialise_mcp() → 动态注册 MCP 工具（如有）
  └─ TraeAgent.execute_task() → BaseAgent.execute_task()
       │
       ├────────────────────────────────────────────────────────┐
       │                      核心循环 (<= max_steps)           │
       │  ┌──────────────────────────────────────────────────┐  │
       │  │ step.state = THINKING                             │  │
       │  │ LLMClient.chat(messages, model_config, tools)    │  │
       │  │  └─→ 具体供应商客户端（OpenAI / Anthropic / ...） │  │
       │  │ step.state = CALLING_TOOL (若有 tool_calls)       │  │
       │  │  └─→ ToolExecutor.{parallel|sequential}_tool_call │  │
       │  │        └─→ Tool.execute()（bash/edit/json/mcp/..）│  │
       │  │ step.state = REFLECTING（可选，若 reflect_on_result）││
       │  │ step.state = COMPLETED                             │  │
       │  │ TrajectoryRecorder.record_agent_step(...)          │  │
       │  │ CLIConsole.update_status(...)                      │  │
       │  │ 检查 llm_indicates_task_completed → 若完成则 break │  │
       │  └──────────────────────────────────────────────────┘  │
       └────────────────────────────────────────────────────────┘
       │
       ▼
TraeAgent.execute_task() post-processing:
  ├─ TrajectoryRecorder.finalize_recording()
  ├─ get_git_diff() → patch_path 输出（若提供）
  └─ cleanup_mcp_clients() / DockerManager.stop()
       │
       ▼
CLI 打印结果 → 退出进程（exit code 反映成功与否）
```

---

## 7. 设计亮点与扩展点

### 7.1 设计亮点

1. **高度模块化**：LLM 供应商、工具、配置、控制台、Docker 环境、轨迹记录全部解耦，每个模块仅有一个核心职责。
2. **供应商无关的统一接口**：`LLMClient` 通过 `LLMProvider` 枚举调度，输出统一的 `LLMResponse` / `LLMMessage` / `ToolCall`，上层 Agent 无需关心底层差异。
3. **严格的 OpenAI strict mode**：`Tool.get_input_schema()` 会根据 `model_provider == "openai"` 自动生成符合 strict mode 的 JSON Schema（`additionalProperties: false` + 可选参数标记 nullable），减少幻觉调用。
4. **Docker 隔离执行**：`DockerToolExecutor` + `DockerManager` 提供与本地完全一致的工具语义，但执行发生在容器内；edit_tool 与 json_edit_tool 通过 PyInstaller 打包保证在最小镜像中也能运行。
5. **动态 MCP 工具发现**：无需修改 Python 代码即可接入任何符合 MCP 协议的工具生态。
6. **完整的轨迹记录**：每一步的 THINKING / tool_calls / tool_results / reflection / error 都被结构化保存，便于研究、调试与复现。
7. **Test-time scaling 友好**：`max_steps`、`must_patch`、`patch_path`、`remove_patches_to_tests` 等机制专门为 SWE-bench 类评测设计。

### 7.2 主要扩展点

| 扩展方向 | 做法 |
|---------|------|
| 新增 LLM 供应商 | 在 `utils/llm_clients/` 新增 `xxx_client.py`，继承 `BaseLLMClient`，返回 `LLMResponse`；在 `LLMClient.__init__` 的 match 中新增一条分支；更新 `LLMProvider` 枚举。 |
| 新增自定义工具 | 继承 `Tool` 抽象基类，实现 `get_name`/`get_description`/`get_parameters`/`async execute`；在 `tools/__init__.py` 的 `tools_registry` 中注册；在配置的 `agents.trae_agent.tools` 列表中启用。 |
| 新增 Agent 变体 | 继承 `BaseAgent`，覆盖 `new_task`/`llm_indicates_task_completed`/`_is_task_completed`/`reflect_on_result` 等钩子；在 `agent.py` 的 `AgentType` 中新增枚举分支。 |
| 自定义控制台 UI | 实现 `CLIConsole` 接口，在 `ConsoleFactory` 中注册一种新的 console type。 |
| 自定义轨迹后处理 | 继承或替换 `TrajectoryRecorder`，或直接消费其生成的 JSON 文件做分析（`evaluation/` 目录提供了一批示例）。 |

---

## 8. 参考阅读

- `trae_config.yaml.example` — 完整的 YAML 配置模板。
- [docs/tools.md](file:///workspace/trae-agent/docs/tools.md) — 每个工具的参数与示例。
- [docs/TRAJECTORY_RECORDING.md](file:///workspace/trae-agent/docs/TRAJECTORY_RECORDING.md) — 轨迹文件格式说明。
- [docs/roadmap.md](file:///workspace/trae-agent/docs/roadmap.md) — 项目路线图。
- [evaluation/](file:///workspace/trae-agent/evaluation/) — 评测脚本与 Patch 选择工具。
- [tests/](file:///workspace/trae-agent/tests/) — 单元测试用例（可作为各模块 API 的使用示例）。
