# MarkYangKp

**Agent Harness R&D** — the layer between the model and the work: how context is assembled and
compacted, how tool calls are executed and checked, and when an agent is allowed to stop.

<sub>M.S. @ Beijing University of Chemical Technology · College of Information Science & Technology</sub>

## Open questions

- **Context assembly** — what does compaction actually cost in task success, and where does it break first?
- **Completion judgement** — an agent that cannot tell it is done is not autonomous. How do we check it?
- **Tool-call failure attribution** — planning, arguments, observation misread, or environment?
- **Multi-agent decomposition** — where do scheduling and conflict resolution fail once the task is real?

## Shipped

| Project | What it is | Signal |
|---|---|---|
| [**dsh-intelligence-ui**](https://github.com/MarkYangKp/dsh-intelligence-ui) | Generative UI for DeepSeek Harness — model-authored OpenUI fences and structured Markdown compiled into 44 theme-native components | MIT · CI · [gallery](https://markyangkp.github.io/dsh-intelligence-ui/gallery.html) |
| [**bitsrun_buct**](https://github.com/MarkYangKp/bitsrun_buct) | Srun / 深澜 campus-network auto-login for BUCT, in Python | 10★ |
| [**ZhengFangJY**](https://github.com/MarkYangKp/ZhengFangJY) | ZhengFang course-registration automation, in Python | 10★ |

## Stack

`Python` (primary) · `TypeScript` · `FastAPI` · `PostgreSQL` / `Redis` · `Docker` · Claude Agent SDK · MCP

## Elsewhere

[Blog](https://mkgamer.top/) · [PyPI](https://pypi.org/user/markyangkp/) · markyangkp@outlook.com

<details>
<summary>中文</summary>

研究方向：LLM Agent Harness —— 上下文组织与压缩、工具执行控制、长任务的状态与完成性判定、
多 Agent 分解与调度、Agent 评测与失败归因。

已开源：DeepSeek Harness 的生成式 UI 插件（44 个组件，MIT，CI 全绿）、校园网认证工具、
正方教务自动化脚本。代码按"能被别人跑起来"的标准写：有测试、有 CI、有文档。

</details>
