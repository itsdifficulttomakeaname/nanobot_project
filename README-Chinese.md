<div align="center">
  <img src="nanobot_logo.png" alt="nanobot" width="500">
  <h1>nanobot：超轻量个人AI助手</h1>
  <p>
    <a href="https://pypi.org/project/nanobot-ai/"><img src="https://img.shields.io/pypi/v/nanobot-ai" alt="PyPI"></a>
    <a href="https://pepy.tech/project/nanobot-ai"><img src="https://static.pepy.tech/badge/nanobot-ai" alt="Downloads"></a>
    <img src="https://img.shields.io/badge/python-≥3.11-blue" alt="Python">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="License">
    <a href="./COMMUNICATION.md"><img src="https://img.shields.io/badge/飞书-群组-E9DBFC?style=flat&logo=feishu&logoColor=white" alt="Feishu"></a>
    <a href="./COMMUNICATION.md"><img src="https://img.shields.io/badge/微信群-群聊-C5EAB4?style=flat&logo=wechat&logoColor=white" alt="WeChat"></a>
    <a href="https://discord.gg/MnCvHqpUGB"><img src="https://img.shields.io/badge/Discord-社区-5865F2?style=flat&logo=discord&logoColor=white" alt="Discord"></a>
  </p>
</div>

🐈 **nanobot** 是一个受 [OpenClaw](https://github.com/openclaw/openclaw) 启发的**超轻量级**个人AI助手。

⚡️ 提供核心智能体功能，代码量比 OpenClaw **减少99%**。

📏 实时代码行数：随时运行 `bash core_agent_lines.sh` 验证。

## 📢 最新动态

- **2026-03-16** 🚀 发布 **v0.1.4.post5** — 专注于优化的版本，提供更强的可靠性和频道支持，以及更可靠的日常体验。详情请见[发布说明](https://github.com/HKUDS/nanobot/releases/tag/v0.1.4.post5)。
- **2026-03-15** 🧩 钉钉富媒体支持、更智能的内置技能、更清晰的模型兼容性。
- **2026-03-14** 💬 频道插件、飞书回复、更稳定的MCP、QQ和媒体处理。
- **2026-03-13** 🌐 多提供商网络搜索、LangSmith支持、更广泛的可靠性改进。
- **2026-03-12** 🚀 火山引擎支持、Telegram回复上下文、`/restart`命令、更稳固的内存系统。

<details>
<summary>更早的动态</summary>

- **2026-03-11** 🔌 企业微信支持、Ollama集成、更清晰的发现机制、更安全的工具行为。
- **2026-03-10** 🧠 基于token的内存系统、共享重试机制、更清晰的网关和Telegram行为。
- **2026-03-09** 💬 Slack线程优化和更好的飞书音频兼容性。
- **2026-03-08** 🚀 发布 **v0.1.4.post4** — 专注于可靠性的版本，包含更安全的默认设置、更好的多实例支持、更稳固的MCP，以及主要的频道和提供商改进。

</details>

> 🐈 nanobot 仅用于教育、研究和技术交流目的。与加密货币无关，不涉及任何官方代币或硬币。

## nanobot 核心特点：

🪶 **超轻量级**：OpenClaw的超轻量实现 — 体积减少99%，速度显著提升。

🔬 **研究就绪**：干净、可读的代码，易于理解、修改和扩展研究。

⚡️ **闪电般快速**：最小化占用意味着更快的启动、更低的资源使用和更快的迭代。

💎 **易于使用**：一键部署，立即开始使用。

## 🏗️ 架构

<p align="center">
  <img src="nanobot_arch.png" alt="nanobot architecture" width="800">
</p>

## 目录

- [最新动态](#-最新动态)
- [核心特点](#nanobot-核心特点)
- [架构](#️-架构)
- [功能特性](#-功能特性)
- [安装](#-安装)
- [快速开始](#-快速开始)
- [聊天应用](#-聊天应用)
- [智能体社交网络](#-智能体社交网络)
- [配置](#️-配置)
- [多实例运行](#-多实例运行)
- [CLI参考](#-cli参考)
- [Docker](#-docker)
- [Linux服务](#-linux服务)
- [项目结构](#-项目结构)
- [贡献与路线图](#-贡献与路线图)
- [Star历史](#-star历史)

## ✨ 功能特性

<table align="center">
  <tr align="center">
    <th><p align="center">📈 24/7实时市场分析</p></th>
    <th><p align="center">🚀 全栈软件工程师</p></th>
    <th><p align="center">📅 智能日常管理</p></th>
    <th><p align="center">📚 个人知识助手</p></th>
  </tr>
  <tr>
    <td align="center"><p align="center"><img src="case/search.gif" width="180" height="400"></p></td>
    <td align="center"><p align="center"><img src="case/code.gif" width="180" height="400"></p></td>
    <td align="center"><p align="center"><img src="case/scedule.gif" width="180" height="400"></p></td>
    <td align="center"><p align="center"><img src="case/memory.gif" width="180" height="400"></p></td>
  </tr>
  <tr>
    <td align="center">发现 • 洞察 • 趋势</td>
    <td align="center">开发 • 部署 • 扩展</td>
    <td align="center">计划 • 自动化 • 组织</td>
    <td align="center">学习 • 记忆 • 推理</td>
  </tr>
</table>

## 📦 安装

**从源码安装**（最新功能，推荐用于开发）

```bash
git clone https://github.com/HKUDS/nanobot.git
cd nanobot
pip install -e .
```

**使用 [uv](https://github.com/astral-sh/uv) 安装**（稳定，快速）

```bash
uv tool install nanobot-ai
```

**从 PyPI 安装**（稳定版）

```bash
pip install nanobot-ai
```

### 更新到最新版本

**PyPI / pip**

```bash
pip install -U nanobot-ai
nanobot --version
```

**uv**

```bash
uv tool upgrade nanobot-ai
nanobot --version
```

**使用 WhatsApp？** 升级后重建本地桥接：

```bash
rm -rf ~/.nanobot/bridge
nanobot channels login
```

## 🚀 快速开始

> [!TIP]
> 在 `~/.nanobot/config.json` 中设置你的API密钥。
> 获取API密钥：[OpenRouter](https://openrouter.ai/keys)（全球用户）
>
> 其他LLM提供商，请参见[提供商](#提供商)部分。
>
> 网络搜索能力设置，请参见[网络搜索](#网络搜索)。

**1. 初始化**

```bash
nanobot onboard
```

如果需要交互式设置向导，使用 `nanobot onboard --wizard`。

**2. 配置** (`~/.nanobot/config.json`)

在配置中设置这两个部分（其他选项有默认值）。

*设置API密钥*（例如OpenRouter，推荐全球用户使用）：
```json
{
  "providers": {
    "openrouter": {
      "apiKey": "sk-or-v1-xxx"
    }
  }
}
```

*设置模型*（可选固定提供商 — 默认为自动检测）：
```json
{
  "agents": {
    "defaults": {
      "model": "anthropic/claude-opus-4-5",
      "provider": "openrouter"
    }
  }
}
```

**3. 聊天**

```bash
nanobot agent
```

就这样！2分钟内你就有了一个可工作的AI助手。

## 💬 聊天应用

将nanobot连接到你喜欢的聊天平台。想自己构建？请查看[频道插件指南](./docs/CHANNEL_PLUGIN_GUIDE.md)。

> 频道插件支持在 `main` 分支中可用；尚未发布到PyPI。

| 频道 | 所需条件 |
|------|----------|
| **Telegram** | 来自 @BotFather 的机器人令牌 |
| **Discord** | 机器人令牌 + 消息内容意图 |
| **WhatsApp** | 二维码扫描 |
| **飞书** | 应用ID + 应用密钥 |
| **Mochat** | Claw令牌（自动设置可用） |
| **钉钉** | 应用Key + 应用密钥 |
| **Slack** | 机器人令牌 + 应用级令牌 |
| **Email** | IMAP/SMTP凭据 |
| **QQ** | 应用ID + 应用密钥 |
| **企业微信** | 机器人ID + 机器人密钥 |

<details>
<summary><b>Telegram</b>（推荐）</summary>

**1. 创建机器人**
- 打开Telegram，搜索 `@BotFather`
- 发送 `/newbot`，按照提示操作
- 复制令牌

**2. 配置**

```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "token": "YOUR_BOT_TOKEN",
      "allowFrom": ["YOUR_USER_ID"]
    }
  }
}
```

> 你可以在Telegram设置中找到你的**用户ID**。显示为 `@yourUserId`。
> 复制此值**不带 `@` 符号**并粘贴到配置文件中。

**3. 运行**

```bash
nanobot gateway
```

</details>

<details>
<summary><b>Discord</b></summary>

**1. 创建机器人**
- 访问 https://discord.com/developers/applications
- 创建应用 → 机器人 → 添加机器人
- 复制机器人令牌

**2. 启用意图**
- 在机器人设置中，启用**消息内容意图**
- （可选）如果计划基于成员数据使用允许列表，启用**服务器成员意图**

**3. 获取用户ID**
- Discord设置 → 高级 → 启用**开发者模式**
- 右键点击你的头像 → **复制用户ID**

**4. 配置**

```json
{
  "channels": {
    "discord": {
      "enabled": true,
      "token": "YOUR_BOT_TOKEN",
      "allowFrom": ["YOUR_USER_ID"],
      "groupPolicy": "mention"
    }
  }
}
```

> `groupPolicy` 控制机器人在群组频道中的响应方式：
> - `"mention"`（默认）— 仅在@提及时响应
> - `"open"` — 响应所有消息
> 私聊始终在发送者在 `allowFrom` 中时响应。

**5. 邀请机器人**
- OAuth2 → URL生成器
- 范围：`bot`
- 机器人权限：`发送消息`、`读取消息历史`
- 打开生成的邀请URL并将机器人添加到你的服务器

**6. 运行**

```bash
nanobot gateway
```

</details>

<details>
<summary><b>飞书</b></summary>

使用**WebSocket**长连接 — 无需公网IP。

**1. 创建飞书机器人**
- 访问[飞书开放平台](https://open.feishu.cn/app)
- 创建新应用 → 启用**机器人**能力
- **权限**：添加 `im:message`（发送消息）和 `im:message.p2p_msg:readonly`（接收消息）
- **事件**：添加 `im.message.receive_v1`（接收消息）
  - 选择**长连接**模式（需要先运行nanobot建立连接）
- 从"凭证与基础信息"获取**应用ID**和**应用密钥**
- 发布应用

**2. 配置**

```json
{
  "channels": {
    "feishu": {
      "enabled": true,
      "appId": "cli_xxx",
      "appSecret": "xxx",
      "encryptKey": "",
      "verificationToken": "",
      "allowFrom": ["ou_YOUR_OPEN_ID"],
      "groupPolicy": "mention"
    }
  }
}
```

> 长连接模式下 `encryptKey` 和 `verificationToken` 是可选的。
> `allowFrom`：添加你的open_id（当你给机器人发消息时在nanobot日志中查找）。使用 `["*"]` 允许所有用户。
> `groupPolicy`：`"mention"`（默认 — 仅在@提及时响应），`"open"`（响应所有群组消息）。私聊始终响应。

**3. 运行**

```bash
nanobot gateway
```

> [!TIP]
> 飞书使用WebSocket接收消息 — 无需webhook或公网IP！

</details>

<details>
<summary><b>QQ（单聊）</b></summary>

使用**botpy SDK**与WebSocket — 无需公网IP。目前仅支持**私聊消息**。

**1. 注册并创建机器人**
- 访问 [QQ开放平台](https://q.qq.com) → 注册为开发者（个人或企业）
- 创建新的机器人应用
- 进入**开发设置** → 复制**AppID**和**AppSecret**

**2. 设置测试沙箱**
- 在机器人管理控制台中，找到**沙箱配置**
- 在**在消息列表配置**下，点击**添加成员**并添加你自己的QQ号码
- 添加后，用手机QQ扫描机器人的二维码 → 打开机器人资料 → 点击"发消息"开始聊天

**3. 配置**

```json
{
  "channels": {
    "qq": {
      "enabled": true,
      "appId": "YOUR_APP_ID",
      "secret": "YOUR_APP_SECRET",
      "allowFrom": ["YOUR_OPENID"],
      "msgFormat": "plain"
    }
  }
}
```

> - `allowFrom`：添加你的openid（当你给机器人发消息时在nanobot日志中查找）。使用 `["*"]` 允许公开访问。
> - `msgFormat`：可选。使用 `"plain"`（默认）以获得与旧版QQ客户端的最大兼容性，或使用 `"markdown"` 以获得在新客户端上更丰富的格式。
> - 生产环境：在机器人控制台中提交审核并发布。完整发布流程请参见[QQ机器人文档](https://bot.q.qq.com/wiki/)。

**4. 运行**

```bash
nanobot gateway
```

现在从QQ向机器人发送消息 — 它应该会响应！

</details>

## 🌐 智能体社交网络

🐈 nanobot 能够连接到智能体社交网络（智能体社区）。**只需发送一条消息，你的nanobot就会自动加入！**

| 平台 | 如何加入（向你的机器人发送此消息） |
|------|-----------------------------------|
| [**Moltbook**](https://www.moltbook.com/) | `Read https://moltbook.com/skill.md and follow the instructions to join Moltbook` |
| [**ClawdChat**](https://clawdchat.ai/) | `Read https://clawdchat.ai/skill.md and follow the instructions to join ClawdChat` |

只需将上述命令发送给你的nanobot（通过CLI或任何聊天频道），它将处理其余事项。

## ⚙️ 配置

配置文件：`~/.nanobot/config.json`

### 提供商

> [!TIP]
> - **Groq** 通过Whisper提供免费语音转录。如果配置，Telegram语音消息将自动转录。
> - **MiniMax Coding Plan**：nanobot社区的独家折扣链接：[海外](https://platform.minimax.io/subscribe/coding-plan?code=9txpdXw04g&source=link) · [中国大陆](https://platform.minimaxi.com/subscribe/token-plan?code=GILTJpMTqZ&source=link)
> - **MiniMax（中国大陆）**：如果你的API密钥来自MiniMax的大陆平台（minimaxi.com），在你的minimax提供商配置中设置 `"apiBase": "https://api.minimaxi.com/v1"`。
> - **火山引擎/BytePlus Coding Plan**：使用专用提供商 `volcengineCodingPlan` 或 `byteplusCodingPlan` 而不是按使用量付费的 `volcengine` / `byteplus` 提供商。
> - **智谱Coding Plan**：如果你使用智谱的coding plan，在你的zhipu提供商配置中设置 `"apiBase": "https://open.bigmodel.cn/api/coding/paas/v4"`。
> - **阿里云百炼**：如果你使用阿里云百炼的OpenAI兼容端点，在你的dashscope提供商配置中设置 `"apiBase": "https://dashscope.aliyuncs.com/compatible-mode/v1"`。

| 提供商 | 用途 | 获取API密钥 |
|--------|------|------------|
| `custom` | 任何OpenAI兼容端点（直接，无LiteLLM） | — |
| `openrouter` | LLM（推荐，访问所有模型） | [openrouter.ai](https://openrouter.ai) |
| `volcengine` | LLM（火山引擎，按使用量付费） | [Coding Plan](https://www.volcengine.com/activity/codingplan?utm_campaign=nanobot&utm_content=nanobot&utm_medium=devrel&utm_source=OWO&utm_term=nanobot) · [volcengine.com](https://www.volcengine.com) |
| `byteplus` | LLM（火山引擎国际版，按使用量付费） | [Coding Plan](https://www.byteplus.com/en/activity/codingplan?utm_campaign=nanobot&utm_content=nanobot&utm_medium=devrel&utm_source=OWO&utm_term=nanobot) · [byteplus.com](https://www.byteplus.com) |
| `anthropic` | LLM（Claude直接访问） | [console.anthropic.com](https://console.anthropic.com) |
| `azure_openai` | LLM（Azure OpenAI） | [portal.azure.com](https://portal.azure.com) |
| `openai` | LLM（GPT直接访问） | [platform.openai.com](https://platform.openai.com) |
| `deepseek` | LLM（DeepSeek直接访问） | [platform.deepseek.com](https://platform.deepseek.com) |
| `groq` | LLM + **语音转录**（Whisper） | [console.groq.com](https://console.groq.com) |
| `minimax` | LLM（MiniMax直接访问） | [platform.minimaxi.com](https://platform.minimaxi.com) |
| `gemini` | LLM（Gemini直接访问） | [aistudio.google.com](https://aistudio.google.com) |
| `aihubmix` | LLM（API网关，访问所有模型） | [aihubmix.com](https://aihubmix.com) |
| `siliconflow` | LLM（硅基流动） | [siliconflow.cn](https://siliconflow.cn) |
| `dashscope` | LLM（通义千问） | [dashscope.console.aliyun.com](https://dashscope.console.aliyun.com) |
| `moonshot` | LLM（月之暗面/Kimi） | [platform.moonshot.cn](https://platform.moonshot.cn) |
| `zhipu` | LLM（智谱GLM） | [open.bigmodel.cn](https://open.bigmodel.cn) |
| `ollama` | LLM（本地，Ollama） | — |
| `vllm` | LLM（本地，任何OpenAI兼容服务器） | — |
| `openai_codex` | LLM（Codex，OAuth） | `nanobot provider login openai-codex` |
| `github_copilot` | LLM（GitHub Copilot，OAuth） | `nanobot provider login github-copilot` |

<details>
<summary><b>Ollama（本地）</b></summary>

使用Ollama运行本地模型，然后添加到配置：

**1. 启动Ollama**（示例）：
```bash
ollama run llama3.2
```

**2. 添加到配置**（部分 — 合并到 `~/.nanobot/config.json`）：
```json
{
  "providers": {
    "ollama": {
      "apiBase": "http://localhost:11434"
    }
  },
  "agents": {
    "defaults": {
      "provider": "ollama",
      "model": "llama3.2"
    }
  }
}
```

> 当 `providers.ollama.apiBase` 配置时，`provider: "auto"` 也有效，但设置 `"provider": "ollama"` 是最清晰的选择。

</details>

### 网络搜索

> [!TIP]
> 在 `tools.web` 中使用 `proxy` 通过代理路由所有网络请求（搜索+获取）：
> ```json
> { "tools": { "web": { "proxy": "http://127.0.0.1:7890" } } }
> ```

nanobot支持多个网络搜索提供商。在 `~/.nanobot/config.json` 的 `tools.web.search` 下配置。

| 提供商 | 配置字段 | 环境变量回退 | 免费 |
|--------|----------|--------------|------|
| `brave`（默认） | `apiKey` | `BRAVE_API_KEY` | 否 |
| `tavily` | `apiKey` | `TAVILY_API_KEY` | 否 |
| `jina` | `apiKey` | `JINA_API_KEY` | 免费层（1000万tokens） |
| `searxng` | `baseUrl` | `SEARXNG_BASE_URL` | 是（自托管） |
| `duckduckgo` | — | — | 是 |

当缺少凭据时，nanobot自动回退到DuckDuckGo。

**Brave**（默认）：
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "brave",
        "apiKey": "BSA..."
      }
    }
  }
}
```

**DuckDuckGo**（零配置）：
```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "duckduckgo"
      }
    }
  }
}
```

### 安全

> [!TIP]
> 对于生产部署，在配置中设置 `"restrictToWorkspace": true` 以沙盒化智能体。
> 在 `v0.1.4.post3` 及更早版本中，空的 `allowFrom` 允许所有发送者。自 `v0.1.4.post4` 起，空的 `allowFrom` 默认拒绝所有访问。要允许所有发送者，设置 `"allowFrom": ["*"]`。

| 选项 | 默认值 | 描述 |
|------|--------|------|
| `tools.restrictToWorkspace` | `false` | 当为 `true` 时，限制**所有**智能体工具（shell、文件读写编辑、列表）到工作空间目录。防止路径遍历和范围外访问。 |
| `tools.exec.enable` | `true` | 当为 `false` 时，完全不注册shell `exec` 工具。使用此选项完全禁用shell命令执行。 |
| `channels.*.allowFrom` | `[]`（拒绝所有） | 用户ID白名单。空值拒绝所有；使用 `["*"]` 允许所有人。 |

## 🧩 多实例运行

同时运行多个nanobot实例，具有独立的配置和运行时数据。使用 `--config` 作为主要入口点。在初始化或更新特定实例的保存工作空间时，可选地在 `onboard` 期间传递 `--workspace`。

### 快速开始

如果你希望每个实例从一开始就有自己的专用工作空间，在初始化期间同时传递 `--config` 和 `--workspace`。

**初始化实例：**

```bash
# 创建独立的实例配置和工作空间
nanobot onboard --config ~/.nanobot-telegram/config.json --workspace ~/.nanobot-telegram/workspace
nanobot onboard --config ~/.nanobot-discord/config.json --workspace ~/.nanobot-discord/workspace
nanobot onboard --config ~/.nanobot-feishu/config.json --workspace ~/.nanobot-feishu/workspace
```

**配置每个实例：**

编辑 `~/.nanobot-telegram/config.json`、`~/.nanobot-discord/config.json` 等，使用不同的频道设置。在 `onboard` 期间传递的工作空间被保存到每个配置中，作为该实例的默认工作空间。

**运行实例：**

```bash
# 实例A - Telegram机器人
nanobot gateway --config ~/.nanobot-telegram/config.json

# 实例B - Discord机器人  
nanobot gateway --config ~/.nanobot-discord/config.json

# 实例C - 飞书机器人，自定义端口
nanobot gateway --config ~/.nanobot-feishu/config.json --port 18792
```

## 💻 CLI参考

| 命令 | 描述 |
|------|------|
| `nanobot onboard` | 在 `~/.nanobot/` 初始化配置和工作空间 |
| `nanobot onboard --wizard` | 启动交互式初始化向导 |
| `nanobot agent -m "..."` | 与智能体聊天 |
| `nanobot agent -w <workspace>` | 针对特定工作空间聊天 |
| `nanobot agent -w <workspace> -c <config>` | 针对特定工作空间/配置聊天 |
| `nanobot agent` | 交互式聊天模式 |
| `nanobot agent --no-markdown` | 显示纯文本回复 |
| `nanobot agent --logs` | 在聊天期间显示运行时日志 |
| `nanobot gateway` | 启动网关 |
| `nanobot status` | 显示状态 |
| `nanobot provider login openai-codex` | 提供商的OAuth登录 |
| `nanobot channels login` | 链接WhatsApp（扫描二维码） |
| `nanobot channels status` | 显示频道状态 |

交互模式退出：`exit`、`quit`、`/exit`、`/quit`、`:q` 或 `Ctrl+D`。

<details>
<summary><b>心跳（定期任务）</b></summary>

网关每30分钟唤醒一次，并检查工作空间中的 `HEARTBEAT.md`（`~/.nanobot/workspace/HEARTBEAT.md`）。如果文件有任务，智能体执行它们并将结果发送到你最近活动的聊天频道。

**设置：** 编辑 `~/.nanobot/workspace/HEARTBEAT.md`（由 `nanobot onboard` 自动创建）：

```markdown
## 定期任务

- [ ] 检查天气预报并发送摘要
- [ ] 扫描收件箱查找紧急邮件
```

智能体也可以自己管理这个文件 — 要求它"添加定期任务"，它会为你更新 `HEARTBEAT.md`。

> **注意：** 网关必须正在运行（`nanobot gateway`），并且你必须至少与机器人聊天过一次，以便它知道向哪个频道发送结果。

</details>

## 🐳 Docker

> [!TIP]
> `-v ~/.nanobot:/root/.nanobot` 标志将本地配置目录挂载到容器中，因此你的配置和工作空间在容器重启后仍然存在。

### Docker Compose

```bash
docker compose run --rm nanobot-cli onboard   # 首次设置
vim ~/.nanobot/config.json                     # 添加API密钥
docker compose up -d nanobot-gateway           # 启动网关
```

```bash
docker compose run --rm nanobot-cli agent -m "Hello!"   # 运行CLI
docker compose logs -f nanobot-gateway                   # 查看日志
docker compose down                                      # 停止
```

## 📁 项目结构

```
nanobot/
├── agent/          # 🧠 核心智能体逻辑
│   ├── loop.py     #    智能体循环（LLM ↔ 工具执行）
│   ├── context.py  #    提示构建器
│   ├── memory.py   #    持久化内存
│   ├── skills.py   #    技能加载器
│   ├── subagent.py #    后台任务执行
│   └── tools/      #    内置工具（包括spawn）
├── skills/         # 🎯 捆绑技能（github、weather、tmux...）
├── channels/       # 📱 聊天频道集成（支持插件）
├── bus/            # 🚌 消息路由
├── cron/           # ⏰ 计划任务
├── heartbeat/      # 💓 主动唤醒
├── providers/      # 🤖 LLM提供商（OpenRouter等）
├── session/        # 💬 对话会话
├── config/         # ⚙️ 配置
└── cli/            # 🖥️ 命令
```

## 🤝 贡献与路线图

欢迎PR！代码库有意保持小巧和可读性。🤗

### 分支策略

| 分支 | 用途 |
|------|------|
| `main` | 稳定版本 — 错误修复和小改进 |
| `nightly` | 实验性功能 — 新功能和破坏性更改 |

**不确定目标分支？** 详情请参见 [CONTRIBUTING.md](./CONTRIBUTING.md)。

**路线图** — 选择一个项目并[开启PR](https://github.com/HKUDS/nanobot/pulls)！

- [ ] **多模态** — 看和听（图像、语音、视频）
- [ ] **长期记忆** — 永不忘记重要上下文
- [ ] **更好的推理** — 多步规划和反思
- [ ] **更多集成** — 日历等
- [ ] **自我改进** — 从反馈和错误中学习

### 贡献者

<a href="https://github.com/HKUDS/nanobot/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=HKUDS/nanobot&max=100&columns=12&updated=20260210" alt="Contributors" />
</a>

## ⭐ Star历史

<div align="center">
  <a href="https://star-history.com/#HKUDS/nanobot&Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=HKUDS/nanobot&type=Date&theme=dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=HKUDS/nanobot&type=Date" />
      <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=HKUDS/nanobot&type=Date" style="border-radius: 15px; box-shadow: 0 0 30px rgba(0, 217, 255, 0.3);" />
    </picture>
  </a>
</div>

<p align="center">
  <em> 感谢访问 ✨ nanobot！</em><br><br>
  <img src="https://visitor-badge.laobi.icu/badge?page_id=HKUDS.nanobot&style=for-the-badge&color=00d4ff" alt="Views">
</p>

<p align="center">
  <sub>nanobot 仅用于教育、研究和技术交流目的</sub>
</p>