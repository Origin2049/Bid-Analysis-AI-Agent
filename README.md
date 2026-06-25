# Bid-Analysis-AI-Agent（标智析）

> 智能解析招标文件、提取关键信息、辅助投标决策的 AI Agent

## 项目简介

**标智析（Bid-Analysis-AI-Agent）** 是一款面向招投标场景的 AI Agent，基于 LangGraph 多智能体框架构建，能够自动解析招标文件（PDF / DOCX / PPTX / XLSX 等格式），提取资格要求、技术参数、评分标准、商务条款等关键信息，并结合历史投标数据生成结构化分析报告，辅助企业高效完成投标决策。

### 核心能力

| 能力 | 说明 |
|------|------|
| **招标文件智能解析** | 支持 PDF、Word、PPT、Excel 等多格式招标文档的自动读取与内容提取 |
| **关键信息结构化抽取** | 自动识别资格条件、技术要求、评分细则、投标截止时间、保证金等关键要素 |
| **多轮对话分析** | 基于 LangGraph 状态图的多轮交互式分析，支持追问与深度挖掘 |
| **异步长任务处理** | 支持大文件长时间分析任务的异步提交与状态查询 |
| **流式实时响应** | SSE 流式输出，分析过程实时可见 |
| **持久化存储** | 分析记录与对话历史持久化到 PostgreSQL，支持断点续传 |
| **S3 文件管理** | 招标文件上传、下载、签名 URL 生成，支持分片与流式传输 |

## 项目架构

```
┌─────────────────────────────────────────────────────────┐
│                    FastAPI HTTP Server                    │
│  /run  /stream_run  /async_run  /cancel  /node_run      │
│  /v1/chat/completions  /health  /graph_parameter        │
├─────────────────────────────────────────────────────────┤
│                    GraphService                           │
│         流式调度 · 同步运行 · 节点调试 · 取消控制           │
├──────────────────┬──────────────────────────────────────┤
│   Agent Builder  │         Storage Layer                 │
│  (agents/agent)  │  ┌──────────┬──────────┬──────────┐  │
│                  │  │ Memory   │ Database │ S3       │  │
│  LangChain Agent │  │ Saver    │ (PG)     │ Storage  │  │
│  + ChatOpenAI    │  └──────────┴──────────┴──────────┘  │
│  + System Prompt │                                       │
├──────────────────┼──────────────────────────────────────┤
│   Utils Layer    │         Async Runtime                 │
│  File 文件解析    │    长任务提交 / 状态查询 / 超时控制     │
└──────────────────┴──────────────────────────────────────┘
```

### 模块职责

| 模块 | 路径 | 招标分析场景下的职责 |
|------|------|---------------------|
| **API 入口** | `src/main.py` | 提供 REST API 服务，接收招标文件分析请求，调度 Agent 执行 |
| **Agent 构建器** | `src/agents/agent.py` | 加载 LLM 配置与 System Prompt，构建招标分析专用 Agent 实例 |
| **LLM 配置** | `config/agent_llm_config.json` | 模型参数与招标分析 System Prompt 配置（角色定义、工作流程、输出规范） |
| **文件解析** | `src/utils/file/file.py` | 解析招标文件：PDF 逐页提取、DOCX 结构化读取、PPTX 幻灯片提取、XLSX 表格解析 |
| **对话记忆** | `src/storage/memory/memory_saver.py` | 基于 PostgresSaver 持久化分析对话上下文，支持 MemorySaver 内存降级 |
| **数据库** | `src/storage/database/db.py` | PostgreSQL 连接池管理，带重试机制，支撑分析记录持久化 |
| **对象存储** | `src/storage/s3/s3_storage.py` | S3 兼容存储：招标文件上传/下载、分片流式传输、预签名 URL 生成 |
| **环境加载** | `scripts/load_env.py` | 从 Coze 平台加载数据库连接、API Key 等运行时环境变量 |
| **脚本** | `scripts/*.sh` | 依赖安装、HTTP 服务启动、本地运行、依赖锁定 |

### 请求处理流程（招标分析场景）

```
用户上传招标文件 (PDF/DOCX/XLSX)
        │
        ▼
 POST /run 或 /stream_run
        │
        ▼
 File 工具解析文档内容 ──► 提取原始文本
        │
        ▼
 Agent 按 System Prompt 执行分析
   · 识别招标基本信息（采购人、项目编号、预算）
   · 提取资格条件（资质、业绩、人员要求）
   · 提取技术参数与评分标准
   · 分析商务条款（付款方式、质保期、保证金）
        │
        ▼
 结构化分析结果（Markdown / JSON）
        │
        ▼
 存储至 S3 + 数据库持久化
```

## 环境要求

| 组件 | 版本要求 |
|------|---------|
| Python | >= 3.12 |
| PostgreSQL | 14+（用于对话记忆持久化） |
| uv | 最新版（Python 包管理器） |
| S3 兼容存储 | 用于文件上传下载（可选，本地开发可跳过） |

## 依赖

核心依赖如下（完整列表见 `pyproject.toml`）：

| 类别 | 依赖 |
|------|------|
| **AI 框架** | `langchain>=1.0.3`, `langgraph>=1.0.2`, `langchain-openai>=1.0.1` |
| **Web 服务** | `fastapi>=0.121`, `uvicorn>=0.38` |
| **文档解析** | `pypdf>=6.4`, `docx2python>=3.5`, `openpyxl>=3.1`, `python-pptx>=1.0` |
| **数据处理** | `pandas>=2.2`, `Pillow>=10.3`, `opencv-python>=4.12` |
| **数据库** | `SQLAlchemy>=2.0`, `psycopg2-binary>=2.9`, `psycopg[binary]>=3.3`, `alembic>=1.16` |
| **云存储** | `boto3>=1.40` |
| **平台 SDK** | `coze-coding-utils>=0.2.8`, `coze-workload-identity>=0.1.4`, `cozeloop>=0.1.25` |

## 安装与配置

### 1. 克隆项目

```bash
git clone <your-repo-url>
cd Bid-Analysis-AI-Agent
```

### 2. 安装依赖

```bash
# 方式一：自动安装（推荐）
bash scripts/setup.sh

# 方式二：手动安装
uv sync
```

### 3. 配置环境变量

创建 `.env` 文件或通过 Coze 平台配置以下环境变量：

```bash
# LLM API 配置
COZE_WORKLOAD_IDENTITY_API_KEY=<your-api-key>
COZE_INTEGRATION_MODEL_BASE_URL=<model-base-url>

# 数据库（PostgreSQL）
PGDATABASE_URL=postgresql://user:password@host:5432/dbname

# S3 存储（可选）
COZE_BUCKET_ENDPOINT_URL=<s3-endpoint>
COZE_BUCKET_NAME=<bucket-name>

# 工作空间
COZE_WORKSPACE_PATH=/workspace/projects
```

### 4. 配置 Agent System Prompt

编辑 `config/agent_llm_config.json`，将 `sp` 字段替换为招标分析专用的 System Prompt。该文件包含：

```json
{
    "config": {
        "model": "doubao-seed-2-0-lite-260215",
        "temperature": 0.7,
        "top_p": 0.9,
        "max_completion_tokens": 10000,
        "timeout": 600,
        "thinking": "disabled"
    },
    "sp": "<招标分析 System Prompt>",
    "tools": []
}
```

System Prompt 建议包含：角色定义（招标分析专家）、分析工作流（文件解析→信息提取→结构化输出→决策建议）、输出规范（Markdown 表格）、安全边界等。

## 运行方式

### 启动 HTTP 服务（生产模式）

```bash
# 默认端口 5000
bash scripts/http_run.sh

# 自定义端口
bash scripts/http_run.sh -p 8080
```

### 本地命令行运行

```bash
# 同步运行完整工作流
bash scripts/local_run.sh -m flow -i '{"text": "分析这份招标文件"}'

# 运行单个节点
bash scripts/local_run.sh -m node -n node_1 -i '{"text": "测试输入"}'

# Agent 模式（流式输出）
bash scripts/local_run.sh -m agent
```

### 直接使用 Python

```bash
# HTTP 模式
python src/main.py -m http -p 5000

# 同步运行
python src/main.py -m flow -i '{"text": "分析招标文件"}'

# 运行指定节点
python src/main.py -m node -n node_id -i '{"input": "data"}'
```

## API 接口

| 接口 | 方法 | 说明 |
|------|------|------|
| `/run` | POST | 同步执行分析任务，返回完整结果 |
| `/stream_run` | POST | SSE 流式执行，实时返回分析进度 |
| `/async_run` | POST | 异步提交长任务，返回 task_id |
| `/task/{task_id}` | GET | 查询异步任务状态与结果 |
| `/cancel/{run_id}` | POST | 取消正在执行的分析任务 |
| `/node_run/{node_id}` | POST | 单独调试指定节点 |
| `/v1/chat/completions` | POST | OpenAI 兼容 Chat API |
| `/health` | GET | 健康检查 |
| `/graph_parameter` | GET | 获取 Graph 输入输出 Schema |

### 调用示例

```bash
# 同步分析
curl -X POST http://localhost:5000/run \
  -H "Content-Type: application/json" \
  -d '{"message": "请分析附件中的招标文件", "files": ["s3://bids/2026/project-001.pdf"]}'

# 流式分析
curl -X POST http://localhost:5000/stream_run \
  -H "Content-Type: application/json" \
  -d '{"message": "提取招标文件中的资格条件"}'

# 异步分析（大文件）
curl -X POST http://localhost:5000/async_run \
  -H "Content-Type: application/json" \
  -d '{"message": "全文分析并生成投标建议"}'
```

## 项目结构

```
Bid-Analysis-AI-Agent/
├── .coze                          # Coze 平台构建/运行配置
├── .gitignore
├── pyproject.toml                 # 项目元数据与依赖声明
├── uv.lock                       # 依赖锁定文件
├── README.md                     # 项目文档（本文件）
│
├── config/
│   └── agent_llm_config.json     # LLM 模型参数 & Agent System Prompt
│
├── src/
│   ├── __init__.py
│   ├── main.py                   # FastAPI 入口，GraphService，HTTP 路由
│   │
│   ├── agents/
│   │   ├── __init__.py
│   │   └── agent.py              # Agent 构建器（LangChain create_agent）
│   │
│   ├── graphs/
│   │   ├── __init__.py
│   │   └── nodes/
│   │       └── __init__.py       # 自定义 Graph 节点（可扩展）
│   │
│   ├── tools/
│   │   └── __init__.py           # Agent 工具函数（可扩展）
│   │
│   ├── utils/
│   │   ├── __init__.py
│   │   └── file/
│   │       ├── __init__.py
│   │       └── file.py           # 文件解析（PDF/DOCX/PPTX/XLSX）
│   │
│   └── storage/
│       ├── __init__.py
│       ├── database/
│       │   ├── __init__.py
│       │   ├── db.py             # PostgreSQL 连接管理
│       │   └── shared/
│       │       ├── __init__.py
│       │       └── model.py      # SQLAlchemy ORM Base
│       ├── memory/
│       │   ├── __init__.py
│       │   └── memory_saver.py   # PostgresSaver / MemorySaver 兜底
│       └── s3/
│           ├── __init__.py
│           └── s3_storage.py     # S3 对象存储（上传/下载/签名URL）
│
└── scripts/
    ├── setup.sh                  # 依赖安装
    ├── http_run.sh               # HTTP 服务启动
    ├── local_run.sh              # 本地命令行运行
    ├── pack.sh                   # 依赖锁定
    ├── load_env.sh               # 环境变量加载（Shell）
    └── load_env.py               # 环境变量加载（Python）
```

## 扩展指南

### 1. 自定义 System Prompt（招标分析场景）

编辑 `config/agent_llm_config.json` 中的 `sp` 字段，推荐按以下结构编写：

- **角色定义**：定位为招标分析专家，明确能力边界
- **分析工作流**：文档接收 → 全文扫描 → 结构化提取 → 交叉验证 → 输出报告
- **提取维度**：基本信息（采购人/编号/预算）、资格条件、技术参数、评分标准、商务条款、投标须知
- **输出规范**：使用 Markdown 表格，字段对齐，标注信息来源页码
- **安全边界**：不替用户做投标决策，仅提供客观分析

### 2. 扩展自定义工具

在 `src/tools/__init__.py` 中注册新工具函数，并在 `src/agents/agent.py` 的 `tools=[]` 参数中引入：

```python
# 示例：添加投标报价计算工具
def calculate_bid_price(base_price: float, discount: float) -> float:
    """根据基准价和折扣计算投标报价"""
    return base_price * (1 - discount)
```

### 3. 添加自定义 Graph 节点

在 `src/graphs/nodes/` 下新增 Python 文件，实现自定义节点函数，适用于需要多阶段分析的复杂招标场景（如"资格预审 → 技术评审 → 商务评审"流水线）。

### 4. 接入新的文档格式

在 `src/utils/file/file.py` 的 `_parse_document_bytes()` 方法中添加新格式解析逻辑，利用项目已有的 `pypdf`、`docx2python`、`openpyxl` 等库扩展。

### 5. API 鉴权

在 `src/main.py` 的 FastAPI 路由中添加依赖注入实现 API Key 鉴权，保护分析接口不被未授权访问。

## 许可证

本项目仅供内部使用，未经授权不得对外分发。
