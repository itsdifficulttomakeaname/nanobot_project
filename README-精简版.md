<div align="center">
  <img src="nanobot_logo.png" alt="nanobot" width="500">
  <h1>nanobot：超轻量个人AI助手</h1>
  <p>
    <a href="https://pypi.org/project/nanobot-ai/"><img src="https://img.shields.io/pypi/v/nanobot-ai" alt="PyPI"></a>
    <img src="https://img.shields.io/badge/python-≥3.11-blue" alt="Python">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="License">
  </p>
</div>

🐈 **nanobot** 是一个受 [OpenClaw](https://github.com/openclaw/openclaw) 启发的**超轻量级**个人AI助手。

⚡️ 提供核心智能体功能，代码量比 OpenClaw **减少99%**。

## 🚀 5分钟快速开始

### 1. 安装
```bash
# 从PyPI安装（稳定版）
pip install nanobot-ai

# 或从源码安装（最新功能）
git clone https://github.com/HKUDS/nanobot.git
cd nanobot
pip install -e .
```

### 2. 初始化配置
```bash
# 基础初始化
nanobot onboard

# 或使用向导模式
nanobot onboard --wizard
```

### 3. 配置API密钥
编辑 `~/.nanobot/config.json`：

```json
{
  "providers": {
    "deepseek": {
      "apiKey": "sk-你的DeepSeek-API密钥"
    }
  },
  "agents": {
    "defaults": {
      "model": "deepseek-chat",
      "provider": "deepseek"
    }
  }
}
```

### 4. 开始聊天
```bash
# CLI交互模式
nanobot agent

# 或单次查询
nanobot agent -m "你好，介绍一下你自己"
```

## ⚙️ 核心配置指南

### 1. DeepSeek API 配置（推荐）

#### 获取API密钥：
1. 访问 [DeepSeek平台](https://platform.deepseek.com)
2. 注册/登录账号
3. 在"API密钥"页面创建新密钥

#### 完整配置示例：
```json
{
  "providers": {
    "deepseek": {
      "apiKey": "sk-xxxxxxxxxxxxxxxxxxxxxxxx",
      "apiBase": "https://api.deepseek.com"  // 可选，默认值
    }
  },
  "agents": {
    "defaults": {
      "model": "deepseek-chat",  // 或 deepseek-coder
      "provider": "deepseek",
      "temperature": 0.7,
      "maxTokens": 2000
    }
  }
}
```

#### 可用模型：
- `deepseek-chat`：通用聊天模型
- `deepseek-coder`：代码专用模型
- `deepseek-reasoner`：推理模型（如有）

### 2. 本地LLM配置（Ollama）

#### 安装Ollama：
```bash
# Windows：下载安装包 https://ollama.com/download/windows
# Linux/macOS：
curl -fsSL https://ollama.com/install.sh | sh
```

#### 下载并运行模型：
```bash
# 下载DeepSeek Coder 7B（约4GB）
ollama pull deepseek-coder:7b

# 运行测试
ollama run deepseek-coder:7b "用Python写一个hello world"
```

#### nanobot配置：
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
      "model": "deepseek-coder:7b",
      "temperature": 0.5,
      "maxTokens": 1000
    }
  }
}
```

#### 其他本地模型选项：
```bash
# Llama系列
ollama pull llama3.2:7b
ollama pull llama3.2:3b

# Qwen系列
ollama pull qwen2.5:7b
ollama pull qwen2.5:3b

# Phi系列（轻量级）
ollama pull phi3.5:3.8b
```

### 3. 聊天平台集成

#### Telegram（推荐）：
```json
{
  "channels": {
    "telegram": {
      "enabled": true,
      "token": "你的机器人令牌",
      "allowFrom": ["你的用户ID"]
    }
  }
}
```
**获取令牌**：在Telegram中搜索 `@BotFather`，发送 `/newbot`

#### 飞书（无需公网IP）：
```json
{
  "channels": {
    "feishu": {
      "enabled": true,
      "appId": "cli_xxx",
      "appSecret": "xxx",
      "allowFrom": ["*"]  // 允许所有用户
    }
  }
}
```

#### Discord：
```json
{
  "channels": {
    "discord": {
      "enabled": true,
      "token": "你的机器人令牌",
      "allowFrom": ["你的用户ID"]
    }
  }
}
```

### 4. 安全配置

#### 基础安全设置：
```json
{
  "tools": {
    "restrictToWorkspace": true,  // 限制文件操作到工作空间
    "exec": {
      "enable": true  // 是否允许执行命令
    }
  },
  "channels": {
    "telegram": {
      "allowFrom": ["123456789"]  // 只允许特定用户
    }
  }
}
```

#### 生产环境建议：
```json
{
  "tools": {
    "restrictToWorkspace": true,
    "exec": {
      "enable": false  // 生产环境禁用命令执行
    }
  },
  "channels": {
    "telegram": {
      "allowFrom": ["管理员用户ID"],
      "groupPolicy": "mention"  // 群组中仅@时响应
    }
  }
}
```

## 🔧 高级功能配置

### 1. 多实例运行

同时运行多个独立实例：

```bash
# 创建Telegram专用实例
nanobot onboard --config ~/.nanobot-telegram/config.json --workspace ~/.nanobot-telegram/workspace

# 创建Discord专用实例  
nanobot onboard --config ~/.nanobot-discord/config.json --workspace ~/.nanobot-discord/workspace

# 分别运行
nanobot gateway --config ~/.nanobot-telegram/config.json
nanobot gateway --config ~/.nanobot-discord/config.json --port 18792
```

### 2. 网络搜索配置

```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "duckduckgo"  // 免费，无需API密钥
      },
      "proxy": "http://127.0.0.1:7890"  // 可选代理
    }
  }
}
```

#### 其他搜索提供商：
- **Brave**：需要API密钥，质量较高
- **Jina**：免费额度1000万tokens
- **SearXNG**：自托管，完全免费

### 3. 心跳任务（定期执行）

编辑 `~/.nanobot/workspace/HEARTBEAT.md`：

```markdown
## 定期任务

- [ ] 每天早上9点发送天气提醒
- [ ] 每小时检查一次邮箱紧急邮件
- [ ] 每天下午6点生成工作日报
```

网关每30分钟检查并执行这些任务。

### 4. 计划任务（Cron）

```bash
# 添加每天9点的提醒
nanobot cron add --message "记得喝水休息" --cron-expr "0 9 * * *"

# 添加每小时的任务
nanobot cron add --message "检查系统状态" --every-seconds 3600

# 查看所有任务
nanobot cron list

# 删除任务
nanobot cron remove --job-id "任务ID"
```

## 💻 CLI命令参考

### 基础命令：
| 命令 | 说明 |
|------|------|
| `nanobot onboard` | 初始化配置 |
| `nanobot agent` | 交互式聊天 |
| `nanobot agent -m "消息"` | 单次查询 |
| `nanobot gateway` | 启动网关服务 |
| `nanobot --version` | 查看版本 |

### 工作空间操作：
```bash
# 指定工作空间聊天
nanobot agent -w ~/my-project

# 查看工作空间文件
ls ~/.nanobot/workspace/

# 重要文件：
# memory/MEMORY.md     - 长期记忆
# memory/HISTORY.md    - 历史记录
# HEARTBEAT.md         - 定期任务
```

### 频道管理：
```bash
# 查看频道状态
nanobot channels status

# WhatsApp扫码登录
nanobot channels login
```

## 🐳 Docker部署

### 使用Docker Compose：
```yaml
# docker-compose.yml
version: '3.8'
services:
  nanobot:
    image: ghcr.io/hkuds/nanobot:latest
    container_name: nanobot
    restart: unless-stopped
    volumes:
      - ~/.nanobot:/root/.nanobot  # 持久化配置
    ports:
      - "18791:18791"  # 网关端口
```

### 运行命令：
```bash
# 首次初始化
docker compose run --rm nanobot nanobot onboard

# 启动服务
docker compose up -d

# 查看日志
docker compose logs -f

# CLI聊天
docker compose run --rm nanobot nanobot agent -m "Hello"
```

## 🛠️ 故障排除

### 常见问题：

#### 1. API密钥错误
```
错误：Invalid API key
解决：检查 ~/.nanobot/config.json 中的 apiKey 是否正确
```

#### 2. 模型不可用
```
错误：Model not found
解决：确认模型名称正确，或更换为可用模型
```

#### 3. 端口冲突
```
错误：Address already in use
解决：更改端口 nanobot gateway --port 18792
```

#### 4. 权限问题
```
错误：Permission denied
解决：确保对 ~/.nanobot 目录有读写权限
```

### 日志查看：
```bash
# 查看详细日志
nanobot gateway --verbose

# 查看错误日志
tail -f ~/.nanobot/logs/nanobot.log

# 调试模式
NANOBOT_DEBUG=1 nanobot agent
```

### 配置文件验证：
```bash
# 检查配置语法
python -m json.tool ~/.nanobot/config.json

# 备份配置
cp ~/.nanobot/config.json ~/.nanobot/config.json.backup
```

## 📚 学习路径建议

### 第一天：基础掌握（3-4小时）
1. **安装与配置**（1小时）
   - 安装nanobot
   - 配置DeepSeek API
   - 测试基础聊天

2. **核心功能**（2小时）
   - 文件操作练习
   - 网络搜索使用
   - 记忆系统了解

3. **平台集成**（1小时）
   - 配置Telegram机器人
   - 测试消息收发

### 第二天：进阶应用（3-4小时）
1. **本地LLM**（2小时）
   - 安装Ollama
   - 配置本地模型
   - 性能测试对比

2. **自动化任务**（1小时）
   - 设置心跳任务
   - 配置计划提醒
   - 测试定时执行

3. **问题排查**（1小时）
   - 学习查看日志
   - 常见错误处理
   - 性能优化建议

---

## ✅ 快速检查清单

### 完成基础配置：
- [X] nanobot 安装成功
- [X] `nanobot onboard` 运行正常
- [X] DeepSeek API 配置正确
- [X] 能够进行基础聊天

### 完成进阶配置：
- [X] 至少一个聊天平台配置成功
- [X] 本地LLM（Ollama）运行正常
- [X] 定期任务功能测试通过
- [X] 能够查看和解析日志

### 问题解决能力：
- [X] 能够排查API密钥错误
- [X] 能够处理端口冲突
- [X] 能够备份和恢复配置
- [X] 能够使用调试模式

---

<p align="center">
  <em>开始你的 nanobot 之旅吧！如有问题，请查看日志或访问社区。</em>
</p>