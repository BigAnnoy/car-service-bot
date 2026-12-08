# 智能车管家 · LangGraph 车主客服 Agent

![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1.2.11-1C3C3C)
![Streamlit](https://img.shields.io/badge/Streamlit-1.51-FF4B4B?logo=streamlit&logoColor=white)
![Milvus](https://img.shields.io/badge/Milvus-langchain--milvus-00A1EA)

面向私家车主的智能客服：日常用车问题直接对话解答；需要看车况时，基于车辆使用数据生成月度报告，报告先经 AI 质检，再由车主确认后才算定稿。系统同时记录车主的车型、充电习惯、报告要求等信息，用得越久越贴合个人情况。

## 界面预览

| 车主进入会话，按账号区分历史会话 | 围绕用车、保养、故障等问题多轮问答 |
| --- | --- |
| ![首页](docs/screenshots/01-home.png) | ![聊天问答](docs/screenshots/02-chat.png) |
| **报告生成后交由车主确认**：可接受、提修改意见或取消 | **基于车辆使用数据生成报告**：先 AI 质检，再交人工审阅 |
| ![报告审阅](docs/screenshots/03-report-review.png) | ![报告正文](docs/screenshots/04-report-content.png) |

## 核心能力

- **两类需求分开处理**：日常用车问题即时对话回复；涉及月度车辆报告时进入专门的报告流程，避免闲聊和出报告互相干扰。
- **报告先自检，再交人审**：初稿生成后由 AI 按统一标准打分，不达标自动重写（最多 3 轮）；通过或重试耗尽后交给车主确认，可接受、提修改意见或取消，确认后报告归档入库。
- **车主的要求会被记住**：确认环节提出的修改意见会存为长期偏好，下次出报告自动遵守，不需要每次重复交代。
- **越用越懂车主**：车型、车龄、充电习惯、常用路线、报告要求等分类沉淀；对话过长时自动摘要压缩，长篇沟通也不会丢上下文。
- **回答有据可依**：车辆手册、保养规范等资料入库检索，涉及专业问题时优先引用手册内容，而不是只凭模型常识作答。
- **异常不打断服务**：工具调用失败自动重试并记录日志，重试无效时给出提示继续往下走；质检环节出问题直接转人工审阅，不会把车主卡在半路。
- **效果可回归验证**：内置评测用例，检查改动后工具是否调对、报告是否正常进入审阅、内部报错是否泄漏给车主，改一处不至于坏一片。

## 架构总览

```mermaid
flowchart TD
    U["车主输入"] --> A["Streamlit 前端"]
    A --> P["会话总入口"]
    P --> S["历史整理<br/>对话过长时自动摘要"]
    S --> I{"判断车主需求"}

    I -->|"日常用车问题"| C1["对话解答"]
    I -->|"要看车辆报告"| R1["读取车主历史偏好"]

    C1 --> C2{"需要查资料?"}
    C2 -->|"是"| C3["调用工具<br/>手册检索 · 记忆读写 · 报告回查"]
    C3 --> C1
    C2 -->|"否"| E["回复车主"]

    R1 --> R2["拉取车辆数据<br/>生成报告初稿"]
    R2 --> R3{"还需要补数据?"}
    R3 -->|"是"| R4["调用工具<br/>车辆数据 · 手册 · 历史报告"]
    R4 --> R2
    R3 -->|"否"| R5["AI 质检打分<br/>0~100"]
    R5 -->|"低于 80 分且未超 3 轮"| R2
    R5 -->|"达标 / 重写次数用尽 / 质检异常"| R6["交车主确认<br/>流程挂起等待"]
    R6 -->|"接受"| R7[("报告归档入库")]
    R6 -->|"提修改意见"| R8["记录为长期偏好"] --> R2
    R6 -->|"取消"| E
    R7 --> E
```

- 会话总入口在 [agent/graph_agent.py](agent/graph_agent.py)：对话过程用 `SqliteSaver` 存检查点、车主长期信息用 `SqliteStore` 保存，所以车主确认报告时流程可以挂起，之后从原位置继续，不用重跑整段对话。
- 日常问答与报告生成各自闭环，分别在 [chat_subgraph.py](agent/subgraphs/chat_subgraph.py) 与 [report_subgraph.py](agent/subgraphs/report_subgraph.py)。

## 关键实现

### 1. 报告自检与重写

报告初稿不会直接给车主，先由质检模型按统一标准打分（0~100），不达标就带着质检意见重写：

| 情况 | 处理 |
| --- | --- |
| 分数 ≥ 80 | 进入车主确认环节 |
| 分数 < 80 且重写次数 ≤ 3 | `Command(goto="report_scene_node")` 带质检意见重新生成 |
| 分数 < 80 且重写次数 > 3 | 降级为人工确认（`quality_score = -1`） |
| 质检结果解析失败 | 同样转人工确认，不中断整条链路 |

### 2. 报告确认环节

`user_decision_node` 内调用 `interrupt()` 把草稿报告交给前端，Streamlit 用 `segmented_control` 收集车主的决定：

- **接受**：报告写入 `artifacts` 表并返回 `artifact_id`，后续可随时回查。
- **修改**：修改意见存为追加型偏好，回到生成节点重写。
- **取消**：结束本次报告流程。

### 3. 记忆分层

| 层级 | 载体 | 隔离键 | 说明 |
| --- | --- | --- | --- |
| 短期会话 | `SqliteSaver`（`databases/memory.db`） | `thread_id` | 多轮上下文与断点续跑，中断状态也存这里 |
| 长期用户 | `SqliteStore` + [long_term_memory_service.py](services/long_term_memory_service.py) | `user_id` | 用户画像 / 偏好 / 事实，属性受 `config/memory.yaml` 枚举约束 |
| 追加型记忆 | 同上，`append_attrs: [报告要求]` | `user_id` | 同 key 多次写入累积去重，超上限截断；其余分类为覆盖型 |
| 历史压缩 | `summarize_node` | `thread_id` | 消息数超 `summarization_trigger` 时摘要旧消息并重建消息列表 |
| 会话管理 | [session_service.py](services/session_service.py) | `user_id` | 会话创建与查询，始终按 `user_id` 过滤 |
| 报告归档 | [artifact_service.py](services/artifact_service.py) | `user_id` | 定稿报告落 `databases/business.db` |

### 4. 数据与操作能力

工具定义在 [agent/tools/agent_tools.py](agent/tools/agent_tools.py)，车主身份由 `RunnableConfig` 注入，模型无法指定别人：

| 工具 | 作用 |
| --- | --- |
| `rag_search` | 检索车辆手册与保养规范 |
| `get_current_month` / `get_weather` / `get_user_location` | 时间、天气、定位 |
| `fetch_external_data` | 按月份读取车主车辆数据（档案 / 健康 / 耗材 / 横向对比） |
| `save_long_term_memory` / `get_long_term_memory` | 长期记忆读写，分类与属性有固定取值范围，避免记错位置 |
| `get_user_artifacts_overview` / `get_user_artifact_detail` | 历史报告概览与详情 |

聊天子图挂载 8 个工具，报告子图挂载 5 个。

### 5. 知识库问答

- 车辆手册与保养规范按段落切分后存入向量库，检索时按语义相似度取最相关的几段作为回答依据。
- 分块长度、重叠长度与分隔符都在 [config/milvus.yaml](config/milvus.yaml) 中可调，改配置即可，不用动代码。
- 同一份文件重复入库会被 MD5 记录拦住，避免重复内容影响检索结果。
- 采用 `langchain-milvus` 本地文件模式（`milvus.db/`），无需单独部署向量库服务。

### 6. 效果回归评测

```bash
python -m evals.runner    # 全绿退出码 0，任一断言失败退出码 1
```

- [evals/trace_handler.py](evals/trace_handler.py)：`ToolTrace` 采集工具名、工具报错、实际执行节点，**只写不判**。
- [evals/evaluators.py](evals/evaluators.py)：通用算子 `subset` / `disjoint` / `equals` / `not_contains` / `is_empty` + `SPEC` 注册表，加验证点只需加一行映射。
- [evals/cases.jsonl](evals/cases.jsonl)：声明 `expect_tools` / `expect_scene` / `expect_interrupted` / `expect_no_tools` 与多轮 `resume_decision`。
- [evals/runner.py](evals/runner.py)：每次运行重置评测库（带路径校验），逐 case 新建隔离用户与线程，支持两轮中断恢复。

断言的是**行为**（调了哪个工具、进哪个子图、是否中断、是否把内部错误漏给车主），不是文本措辞，因此不会因为模型换了说法就误报失败。

## 快速开始

### 1. 安装依赖

```bash
pip install -r requirements.txt
```

### 2. 配置环境变量

在项目根目录创建 `.env`（参考 `.env.example`，已被 `.gitignore` 忽略）：

| 变量 | 说明 |
| --- | --- |
| `ollama_base_url` | Ollama 服务地址，默认 `http://localhost:11434` |
| `ollama_api_key` | Ollama 占位密钥 |
| `deepseek_base_url` / `deepseek_api_key` | 使用 DeepSeek 时填写 |

### 3. 准备模型

模型名称在 [config/rag.yaml](config/rag.yaml) 中，通过 provider 前缀（`ollama:` / `deepseek:`）切换，不改代码：

```yaml
chat_model_name: ollama:qwen3.5:9b
embedding_model_name: ollama:qwen3-embedding:4b
# chat_model_name: deepseek:deepseek-chat
```

```bash
ollama pull qwen3.5:9b
ollama pull qwen3-embedding:4b
```

### 4. 知识库入库

```bash
python -m rag.vector_store    # 首次运行，需要在项目根目录以模块方式执行
```

### 5. 启动前端

```bash
streamlit run app.py
```

### 6. 运行评测

```bash
python -m evals.runner
```

## 项目结构

```text
agent/graph_agent.py          会话总入口：判断需求、整理历史、流式输出、报告确认挂起
agent/subgraphs/              chat_subgraph.py（日常问答与工具调用）
                              report_subgraph.py（出报告 - 质检 - 车主确认）
agent/tools/agent_tools.py    工具定义
model/factory.py              模型工厂与 provider 注册表
rag/                          rag_service.py 检索服务
                              vector_store.py 分块入库与 MD5 去重
services/                     会话、报告归档、长期记忆
utils/                        配置、日志、路径、提示词、钩子、流式提示
config/                       agent / business / memory / milvus / prompt / rag
prompts/                      system / report / report_quality / intent / summary
data/                         知识库源文件与外部业务数据
evals/                        行为采集 + 表驱动断言 + 执行入口
docs/screenshots/             README 展示截图
app.py                        Streamlit 入口（流式渲染、报告确认面板）
```

## 配置说明

| 文件 | 内容 |
| --- | --- |
| `config/rag.yaml` | 对话 / 嵌入模型名（provider 前缀决定走哪个工厂） |
| `config/milvus.yaml` | 向量库目录、集合名、top-k、分块与分隔符、维度 |
| `config/memory.yaml` | 记忆库路径、长期记忆分类与属性枚举、追加型 attr、摘要阈值 |
| `config/business.yaml` | 业务库路径、报告归档与会话表名 |
| `config/prompt.yaml` | 五个提示词模板路径 |
| `config/agent.yaml` | 外部报告数据源路径 |

## 技术栈

| 类别 | 选型 |
| --- | --- |
| 编排框架 | LangGraph 1.2.11（父图 + 双子图、checkpointer、store、interrupt / resume） |
| 模型接入 | LangChain 1.3.16 `init_chat_model` / `init_embeddings`，Ollama / DeepSeek |
| 向量库 | Milvus（langchain-milvus 本地文件模式） |
| 持久化 | SQLite（检查点、Store、会话、报告归档、业务数据） |
| 前端 | Streamlit 1.51 |
| 语言 | Python 3.13 |

## 说明

- 仓库内车辆数据为演示数据（`data/external/records.csv`），`app.py` 默认以 `user_id=1010` 演示，可替换为真实车主数据源。
- 天气、定位、当前月份为演示实现，接入真实服务只需替换对应工具函数，上层流程不用改。
- 换模型只改 `config/rag.yaml` 一行；密钥与地址统一走 `.env`，不入库不入仓。
