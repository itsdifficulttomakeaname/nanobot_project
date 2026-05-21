# nanobot 工具使用与技能系统详解

> 本文基于 CSDN 博客文章《nanobot Skills平台最强原理分析》整理，详细解析 nanobot 技能系统的工作原理和使用方法。

## 📋 目录

- [整体架构概览](#整体架构概览)
- [技能加载机制](#技能加载机制)
- [脚本执行原理](#脚本执行原理)
- [LLM如何识别和调用工具](#llm如何识别和调用工具)
- [技能在Agent循环中的使用](#技能在agent循环中的使用)
- [关键数据结构](#关键数据结构)
- [如何添加新技能](#如何添加新技能)
- [核心设计原则](#核心设计原则)

## 🏗️ 整体架构概览

### 目录结构
```
nanobot/
├── agent/                    # 🧠 核心智能体逻辑
│   ├── skills.py            #    SkillsLoader 核心加载器
│   ├── context.py           #    上下文构建器（使用 skills）
│   ├── loop.py              #    Agent 主循环（调用 skills）
│   └── tools/               #    工具注册中心
│       ├── base.py          #    工具基类
│       ├── registry.py      #    工具注册表
│       ├── shell.py         #    exec 工具
│       ├── filesystem.py    #    文件系统工具
│       └── ...
├── skills/                  # 🎯 技能目录
│   ├── tmux/                #    tmux 技能（含 scripts）
│   │   ├── SKILL.md         #    技能文档
│   │   └── scripts/         #    辅助脚本
│   │       ├── find-sessions.sh
│   │       └── wait-for-text.sh
│   ├── github/              #    GitHub 技能
│   ├── weather/             #    天气技能
│   ├── clawhub/             #    ClawHub 技能
│   ├── memory/              #    记忆技能
│   ├── cron/                #    定时任务技能
│   └── ...
└── templates/               # 📝 模板文件
```

## 🔧 技能加载机制

### SkillsLoader 核心类

**位置**：`nanobot/agent/skills.py`

**主要功能**：
- **双层加载策略**：
  - Workspace skills（优先级高）：`~/.nanobot/workspace/skills/`
  - Builtin skills（优先级低）：`nanobot/skills/`
- **三个核心方法**：
  - `list_skills(filter_unavailable=True) -> list[dict]`
  - `load_skill(name: str) -> str | None`
  - `build_skills_summary() -> str`

### 元数据解析机制

每个 `SKILL.md` 文件包含 YAML frontmatter：

```yaml
---
name: tmux
description: Remote-control tmux sessions
metadata: {"nanobot":{"emoji":"🧵","os":["darwin","linux"],"requires":{"bins":["tmux"]}}}
---
```

**解析逻辑**：
1. `_parse_nanobot_metadata(raw: str) -> dict` - 解析元数据
2. `_check_requirements(skill_meta: dict) -> bool` - 检查依赖
   - 检查二进制命令：`shutil.which(b)`
   - 检查环境变量：`os.environ.get(env)`
3. `_get_missing_requirements(skill_meta: dict) -> str` - 获取缺失依赖

### 渐进式加载策略

**位置**：`nanobot/agent/context.py:53-69`

```python
def build_system_prompt(self, skill_names: list[str] | None = None) -> str:
    parts = []
    
    # 1. 加载 always 技能（完整内容）
    always_skills = self.skills.get_always_skills()
    if always_skills:
        always_content = self.skills.load_skills_for_context(always_skills)
        parts.append(f"# Active Skills\n\n{always_content}")
    
    # 2. 加载其他技能（仅摘要）
    skills_summary = self.skills.build_skills_summary()
    parts.append(f"# Skills\n\n{skills_summary}")
    
    return "\n\n---\n\n".join(parts)
```

**优势**：
- ✅ 减少 token 消耗
- ✅ 避免信息过载
- ✅ 按需加载，提高效率

## 📜 脚本执行原理

### Scripts 的定位

Scripts 不是直接执行的，而是作为技能文档的补充示例：

**关键发现**：
- Scripts 通过 `{baseDir}` 占位符在 `SKILL.md` 中引用
- Agent 通过 `read_file` 工具读取 scripts 内容
- Agent 理解脚本功能后，通过 `exec` 工具执行

### 实际执行流程

以 tmux 技能为例：

1. **技能文档中引用**：
   ```bash
   {baseDir}/scripts/find-sessions.sh -S "$SOCKET"
   {baseDir}/scripts/wait-for-text.sh -t session:0.0 -p 'pattern'
   ```

2. **Agent 读取脚本**：
   ```python
   read_file(path="skills/tmux/SKILL.md")
   read_file(path="skills/tmux/scripts/find-sessions.sh")
   read_file(path="skills/tmux/scripts/wait-for-text.sh")
   ```

3. **Agent 执行脚本**：
   ```python
   exec(command="bash /path/to/skills/tmux/scripts/find-sessions.sh -S /tmp/nanobot.sock")
   ```

### Scripts 的工具包装

Scripts 被封装在技能文档中，作为最佳实践示例：

**wait-for-text.sh 示例**：
```bash
#!/usr/bin/env bash
set -euo pipefail

usage() {
    cat <<'USAGE'
Usage: wait-for-text.sh -t target -p pattern [options]

Poll a tmux pane for text and exit when found.

Options:
  -t, --target tmux target (session:window.pane), required
  -p, --pattern regex pattern to look for, required
  -F, --fixed treat pattern as a fixed string (grep -F)
  -T, --timeout seconds to wait (integer, default: 15)
  -i, --interval poll interval in seconds (default: 0.5)
  -l, --lines number of history lines to inspect (integer, default: 1000)
  -h, --help show this help
USAGE
}

# 脚本逻辑...
```

**Agent 通过 exec 执行**：
```python
exec(command="bash {baseDir}/scripts/wait-for-text.sh -t session:0.0 -p 'prompt>'")
```

## 🧠 LLM如何识别和调用工具

### 核心机制：LLM的"推理 + 工具调用"模式

**关键点**：LLM 只能调用你提供给它的工具！

### LLM收到的完整上下文

当 LLM 被调用时，它收到的 prompt 包含三部分：

```markdown
# nanobot

You are nanobot, a helpful AI assistant.

## Current Time
2026-02-27 10:30 (Friday)

## Runtime
macOS arm64, Python 3.11.8

## Workspace
Your workspace is at: ~/nanobot-main
- Long-term memory: ~/nanobot-main/memory/MEMORY.md
- History log: ~/nanobot-main/memory/HISTORY.md (grep-searchable)
- Custom skills: ~/nanobot-main/skills/{skill-name}/SKILL.md

## Tool Call Guidelines
- Before calling tools, you may briefly state your intent...
- Before modifying a file, read it first to confirm its current content.
- Do not assume a file or directory exists — use list_dir or read_file to verify.

## Memory
- Remember important facts: write to ~/nanobot-main/memory/MEMORY.md
- Recall past events: grep ~/nanobot-main/memory/HISTORY.md

---

# Active Skills

### Skill: clawhub

# ClawHub

Public skill registry for AI agents. Search by natural language (vector search).

## When to use

Use this skill when the user asks any of:
- "find a skill for …"
- "search for skills"
- "install a skill"
- "what skills are available?"
- "update my skills"

## Search

```bash
npx --yes clawhub@latest search "web scraping" --limit 5
```

## Install

```bash
npx --yes clawhub@latest install <slug> --workdir ~/.nanobot/workspace
```

## Update

```bash
npx --yes clawhub@latest update --all --workdir ~/.nanobot/workspace
```

## Skills

The following skills extend your capabilities. To use a skill, read its SKILL.md file using the read_file tool.
Skills with available="false" need dependencies installed first - you can try installing them with apt/brew.

<skills>
  <skill available="true">
    <name>clawhub</name>
    <description>Search and install agent skills from ClawHub</description>
    <location>/path/to/skills/clawhub/SKILL.md</location>
  </skill>
  <skill available="true">
    <name>tmux</name>
    <description>Remote-control tmux sessions</description>
    <location>/path/to/skills/tmux/SKILL.md</location>
  </skill>
</skills>

---

### Current Session

Channel: telegram
Chat ID: 123456789

User: "帮我搜索 web scraping 相关的技能"
```

### LLM的推理过程

#### Step 1: 理解用户意图
- 用户说："帮我搜索 web scraping 相关的技能"
- LLM 推断：用户想要搜索技能
- LLM 回忆：clawhub 技能有 "search for skills" 的用途
- LLM 定位：需要使用 clawhub 的 search 功能

#### Step 2: 查找相关技能文档
- LLM 看到 Active Skills 中的 clawhub 技能
- LLM 识别：clawhub 的 "Search" 部分有示例命令
- LLM 提取：`npx --yes clawhub@latest search "web scraping" --limit 5`

#### Step 3: 理解命令语义
- LLM 分析命令：
  - `npx`: Node.js 包执行器
  - `clawhub@latest`: ClawHub 工具
  - `search`: 搜索命令
  - `"web scraping"`: 搜索关键词
  - `--limit 5`: 限制结果为 5 个
- LLM 理解：这是搜索技能的命令

#### Step 4: 决定使用哪个工具
- LLM 查看可用工具列表（通过 tools 参数传入）：
  - `read_file`: 读取文件
  - `write_file`: 写入文件
  - `edit_file`: 编辑文件
  - `list_dir`: 列出目录
  - `exec`: 执行 shell 命令
  - `message`: 发送消息
  - `cron`: 定时任务
  - `spawn`: 创建子代理
- LLM 推理：需要执行 shell 命令
- LLM 决定：使用 `exec` 工具

#### Step 5: 构造工具调用
- LLM 生成工具调用参数：
  - `name`: "exec"
  - `arguments`: `{ "command": "npx --yes clawhub@latest search \"web scraping\" --limit 5" }`

- LLM 输出格式（OpenAI function calling）：
```json
{
  "tool_calls": [
    {
      "id": "call_abc123",
      "type": "function",
      "function": {
        "name": "exec",
        "arguments": "{\"command\": \"npx --yes clawhub@latest search \\\"web scraping\\\" --limit 5\"}"
      }
    }
  ]
}
```

### 工具定义如何影响 LLM

**关键点**：LLM 只能调用你提供给它的工具！

**位置**：`nanobot/agent/tools/base.py:93-102`

```python
def to_schema(self) -> dict[str, Any]:
    """Convert tool to OpenAI function schema format."""
    return {
        "type": "function",
        "function": {
            "name": self.name,  # "exec"
            "description": self.description,  # "Execute a shell command..."
            "parameters": self.parameters,  # {"type": "object", "properties": {...}}
        }
    }
```

**LLM 收到的工具定义**：
```json
{
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "exec",
        "description": "Execute a shell command and return its output. Use with caution.",
        "parameters": {
          "type": "object",
          "properties": {
            "command": {
              "type": "string",
              "description": "The shell command to execute"
            },
            "working_dir": {
              "type": "string",
              "description": "Optional working directory for the command"
            }
          },
          "required": ["command"]
        }
      }
    }
  ]
}
```

**LLM 的推理**：
- LLM 看到工具定义：
  - `name`: "exec"
  - `description`: "Execute a shell command..."
  - `parameters`: `{"command": {"type": "string", "description": "The shell command to execute"}}`
- LLM 理解：exec 工具可以执行 shell 命令
- LLM 决定：用 exec 工具执行搜索命令

## 🔄 技能在Agent循环中的使用

### 完整调用链路

```mermaid
graph TD
    A[用户发送消息] --> B[AgentLoop._process_message]
    B --> C[ContextBuilder.build_system_prompt]
    C --> D[SkillsLoader.get_always_skills]
    C --> E[SkillsLoader.build_skills_summary]
    C --> F[生成系统提示]
    F --> G[LLMProvider.chat]
    G --> H[LLM推理]
    H --> I[生成工具调用]
    I --> J[ToolRegistry.execute]
    J --> K[ExecTool执行命令]
    K --> L[返回执行结果]
    L --> M[LLM继续推理]
    M --> N[返回最终回复]
    N --> O[用户收到回复]
```

### 关键代码流程

#### 步骤 1：初始化 AgentLoop
**位置**：`nanobot/agent/loop.py:100-115`

```python
def __init__(self, ...):
    self.context = ContextBuilder(workspace)
    self.tools = ToolRegistry()
    self._register_default_tools()

def _register_default_tools(self) -> None:
    """Register the default set of tools."""
    # 文件系统工具
    for cls in (ReadFileTool, WriteFileTool, EditFileTool, ListDirTool):
        self.tools.register(cls(workspace=self.workspace, allowed_dir=allowed_dir))
    
    # Shell 工具
    self.tools.register(ExecTool(...))
    
    # 网络工具
    self.tools.register(WebSearchTool(...))
    self.tools.register(WebFetchTool())
    
    # 消息工具
    self.tools.register(MessageTool(...))
    
    # 定时任务工具
    if self.cron_service:
        self.tools.register(CronTool(self.cron_service))
```

#### 步骤 2：构建系统提示
**位置**：`nanobot/agent/loop.py:278-285`

```python
initial_messages = self.context.build_messages(
    history=history,
    current_message=msg.content,
    channel=msg.channel, 
    chat_id=msg.chat_id,
)
```

#### 步骤 3：ContextBuilder 整合 skills
**位置**：`nanobot/agent/context.py:33-71`

```python
def build_system_prompt(self, skill_names: list[str] | None = None) -> str:
    parts = []
    
    # 1. 身份信息
    parts.append(self._get_identity())
    
    # 2. 引导文件
    bootstrap = self._load_bootstrap_files()
    
    # 3. 记忆系统
    memory = self.memory.get_memory_context()
    
    # 4. always 技能（完整内容）
    always_skills = self.skills.get_always_skills()
    if always_skills:
        always_content = self.skills.load_skills_for_context(always_skills)
        parts.append(f"# Active Skills\n\n{always_content}")
    
    # 5. 其他技能（仅摘要）
    skills_summary = self.skills.build_skills_summary()
    parts.append(f"# Skills\n\n{skills_summary}")
    
    return "\n\n---\n\n".join(parts)
```

#### 步骤 4：LLM 调用工具
**位置**：`nanobot/agent/loop.py:230-245`

```python
if response.has_tool_calls:
    for tool_call in response.tool_calls:
        result = await self.tools.execute(
            tool_call.name, 
            tool_call.arguments
        )
        messages = self.context.add_tool_result(
            messages, tool_call.id, tool_call.name, result
        )
```

#### 步骤 5：读取技能文档（渐进式加载）
**位置**：`nanobot/agent/skills.py:59-80`

```python
def load_skill(self, name: str) -> str | None:
    """Load a skill by name."""
    # 1. 优先检查工作空间技能
    workspace_skill = self.workspace_skills / name / "SKILL.md"
    if workspace_skill.exists():
        return workspace_skill.read_text(encoding="utf-8")
    
    # 2. 回退到内置技能
    if self.builtin_skills:
        builtin_skill = self.builtin_skills / name / "SKILL.md"
        if builtin_skill.exists():
            return builtin_skill.read_text(encoding="utf-8")
    
    return None
```

## 📊 关键数据结构

### Skill 元数据结构
```json
{
  "name": "tmux",
  "description": "Remote-control tmux sessions",
  "metadata": {
    "nanobot": {
      "emoji": "🧵",
      "os": ["darwin", "linux"],
      "requires": {
        "bins": ["tmux"],
        "env": ["NANOBOT_TMUX_SOCKET_DIR"]
      },
      "install": [...]
    }
  },
  "always": false
}
```

### 技能摘要 XML 结构
```xml
<skills>
  <skill available="true">
    <name>tmux</name>
    <description>Remote-control tmux sessions</description>
    <location>/path/to/skills/tmux/SKILL.md</location>
  </skill>
  <skill available="false">
    <name>clawhub</name>
    <description>Search and install agent skills</description>
    <location>/path/to/skills/clawhub/SKILL.md</location>
    <requires>CLI: npx</requires>
  </skill>
</skills>
```

### 工具定义结构
```json
{
  "type": "function",
  "function": {
    "name": "exec",
    "description": "Execute a shell command and return its output. Use with caution.",
    "parameters": {
      "type": "object",
      "properties": {
        "command": {
          "type": "string",
          "description": "The shell command to execute"
        },
        "working_dir": {
          "type": "string",
          "description": "Optional working directory for the command"
        }
      },
      "required": ["command"]
    }
  }
}
```

### LLM 响应结构
```python
LLMResponse(
    content=None,
    tool_calls=[
        ToolCallRequest(
            id="call_abc123",
            name="exec",
            arguments={"command": "npx --yes clawhub@latest search \"web scraping\" --limit 5"}
        )
    ]
)
```

## 🛠️ 如何添加新技能

### 步骤 1：创建 Skills 目录结构
```bash
mkdir -p skills/my-skill/scripts
touch skills/my-skill/SKILL.md
```

### 步骤 2：编写 SKILL.md
```markdown
---
name: my-skill
description: My custom skill
metadata: {"nanobot":{"emoji":"✨","requires":{"bins":["curl"]}}}
always: false
---

使用这个技能来...

```bash
{baseDir}/scripts/myscript.sh --option value
```

### Scripts

Scripts 放在这里...
```

### 步骤 3：编写 Scripts
```bash
#!/usr/bin/env bash
# skills/my-skill/scripts/myscript.sh

echo "Hello from my skill!"
```

### 步骤 4：依赖检查
SkillsLoader 会自动检查：
- `shutil.which("curl")` - 检查二进制命令
- `os.environ.get("MY_ENV_VAR")` - 检查环境变量

## 🎯 核心设计原则

| 原则 | 实现方式 | 优势 |
|------|----------|------|
| **渐进式加载** | always 技能常驻 + 可选技能摘要 | 减少 token 消耗 |
| **元数据驱动** | YAML frontmatter 管理依赖 | 自动检查环境 |
| **文档即技能** | Markdown 包含使用示例 | 人类可读可维护 |
| **脚本即工具** | Scripts 通过 exec 执行 | 复用 shell 能力 |
| **安全隔离** | working_dir 限制 + 命令过滤 | 防止危险操作 |

## 📝 总结

### Skills 系统核心流程

1. **加载阶段**：
   - SkillsLoader 扫描 skills/ 目录
   - 解析 SKILL.md 的 YAML frontmatter
   - 检查依赖（bins/env）
   - 构建技能列表和摘要

2. **初始化阶段**：
   - ContextBuilder 构建系统提示
   - always=true 技能加载完整内容
   - 其他技能仅生成摘要 XML

3. **运行阶段**：
   - LLM 看到技能摘要
   - 需要时调用 read_file 读取完整技能
   - 理解后调用 exec 执行 scripts
   - ExecTool 通过 asyncio.create_subprocess_shell 执行

4. **Scripts 执行**：
   - Scripts 是 bash/shell 脚本
   - 通过 exec 工具间接执行
   - `{baseDir}` 会被替换为实际路径
   - 支持超时、安全过滤

### 关键设计亮点
- ✅ **渐进式加载**：减少 token 消耗
- ✅ **元数据驱动**：自动依赖检查
- ✅ **文档即技能**：人类可读
- ✅ **安全隔离**：命令过滤+路径限制
- ✅ **异步执行**：基于 asyncio

### LLM 识别命令并调用工具的核心机制

1. **系统提示**：包含技能文档（Markdown）
2. **工具定义**：通过 tools 参数传入
3. **LLM 推理**：
   - 理解用户意图
   - 查找相关技能文档
   - 识别命令语义
   - 选择合适的工具
   - 构造工具调用参数
4. **工具执行**：通过 exec 工具执行命令
5. **结果返回**：将结果返回给 LLM 继续推理

### 关键点
- ✅ **LLM 是主动的**：LLM 决定何时、如何使用技能
- ✅ **工具是被动的**：工具只在被调用时执行
- ✅ **Markdown 是提示**：技能文档是给 LLM 看的"说明书"
- ✅ **工具定义是约束**：工具定义告诉 LLM 可以做什么
- ✅ **渐进式加载**：通过 read_file 工具按需加载

---

## 🔗 参考资料

- 项目主页：https://github.com/HKUDS/nanobot
- Skills 目录：`nanobot/skills/`
- 核心代码：`nanobot/agent/`
- 文档：`README.md`, `COMMUNICATION.md`

> 本文基于 CSDN 博客文章《nanobot Skills平台最强原理分析》整理，原文地址：https://blog.csdn.net/u013970991/article/details/158462034