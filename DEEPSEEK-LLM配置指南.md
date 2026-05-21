# DeepSeek API 与本地LLM配置指南

## 📋 配置方案对比

| 方案 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| **DeepSeek API** | 速度快、功能全、免费额度 | 需要网络、有使用限制 | 日常使用、生产环境 |
| **Ollama本地** | 完全离线、隐私安全、无限制 | 需要硬件资源、速度较慢 | 隐私敏感、网络受限 |
| **混合模式** | 灵活切换、平衡性能与隐私 | 配置稍复杂 | 多种需求场景 |

## 🔧 DeepSeek API 详细配置

### 1. 获取API密钥

#### 步骤：
1. **访问平台**：[DeepSeek平台](https://platform.deepseek.com)
2. **注册账号**：使用邮箱或手机号注册
3. **实名认证**：部分功能可能需要实名
4. **创建密钥**：在"API密钥"页面点击"创建新密钥"
5. **保存密钥**：**立即复制并保存**，关闭后无法再次查看

#### 注意事项：
- 免费额度：每月有一定免费调用次数
- 速率限制：注意调用频率限制
- 地域限制：确认服务可用地区

### 2. 完整配置示例

#### 基础配置：
```json
{
  "providers": {
    "deepseek": {
      "apiKey": "sk-xxxxxxxxxxxxxxxxxxxxxxxx",
      "apiBase": "https://api.deepseek.com"
    }
  },
  "agents": {
    "defaults": {
      "model": "deepseek-chat",
      "provider": "deepseek",
      "temperature": 0.7,
      "maxTokens": 2000,
      "topP": 0.9,
      "frequencyPenalty": 0.1,
      "presencePenalty": 0.1
    }
  }
}
```

#### 高级配置（支持流式响应）：
```json
{
  "providers": {
    "deepseek": {
      "apiKey": "sk-xxxxxxxxxxxxxxxxxxxxxxxx",
      "apiBase": "https://api.deepseek.com",
      "timeout": 60,
      "maxRetries": 3
    }
  },
  "agents": {
    "defaults": {
      "model": "deepseek-chat",
      "provider": "deepseek",
      "stream": true,  // 启用流式响应
      "temperature": 0.7,
      "maxTokens": 4000
    }
  }
}
```

### 3. 可用模型列表

#### 聊天模型：
- `deepseek-chat`：通用对话模型（推荐）
- `deepseek-chat-32k`：32K上下文版本

#### 代码模型：
- `deepseek-coder`：代码生成和解释
- `deepseek-coder-33b`：33B参数版本（如有）

#### 推理模型：
- `deepseek-reasoner`：复杂推理任务

### 4. 参数调优建议

#### 温度（temperature）：
- `0.1-0.3`：确定性输出，适合代码生成
- `0.5-0.7`：平衡创造性，适合一般对话（推荐）
- `0.8-1.0`：高创造性，适合创意写作

#### 最大token数（maxTokens）：
- `512`：简短回答
- `1024`：标准回答（推荐）
- `2048-4096`：长文生成

#### 其他参数：
- `topP`: 0.9（核采样）
- `frequencyPenalty`: 0.1（减少重复）
- `presencePenalty`: 0.1（鼓励新话题）

## 💻 本地LLM（Ollama）详细配置

### 1. Ollama安装指南

#### Windows系统：
1. **下载安装包**：[Ollama Windows版](https://ollama.com/download/windows)
2. **运行安装程序**：双击安装，默认安装到 `C:\Users\用户名\AppData\Local\Programs\Ollama`
3. **验证安装**：
   ```bash
   ollama --version
   ```

#### Linux系统：
```bash
# 一键安装
curl -fsSL https://ollama.com/install.sh | sh

# 或手动安装
sudo apt update
sudo apt install ollama
sudo systemctl enable ollama
sudo systemctl start ollama
```

#### macOS系统：
```bash
# Homebrew安装
brew install ollama

# 或下载DMG安装包
```

### 2. 模型下载与管理

#### 下载DeepSeek模型：
```bash
# DeepSeek Coder 7B（推荐，4GB）
ollama pull deepseek-coder:7b

# DeepSeek Coder 6.7B（较小）
ollama pull deepseek-coder:6.7b

# Llama 3.2 7B（通用）
ollama pull llama3.2:7b

# Qwen 2.5 7B（中文优化）
ollama pull qwen2.5:7b
```

#### 查看已下载模型：
```bash
ollama list

# 输出示例：
# NAME                    ID              SIZE      MODIFIED
# deepseek-coder:7b       xxxx            4.2 GB    2 hours ago
# llama3.2:7b             xxxx            4.5 GB    1 day ago
```

#### 删除模型：
```bash
ollama rm deepseek-coder:7b
```

#### 运行测试：
```bash
# 交互式测试
ollama run deepseek-coder:7b

# 单次查询
ollama run deepseek-coder:7b "用Python写一个快速排序算法"
```

### 3. nanobot集成配置

#### 基础配置：
```json
{
  "providers": {
    "ollama": {
      "apiBase": "http://localhost:11434",
      "timeout": 120  // 本地模型可能需要更长时间
    }
  },
  "agents": {
    "defaults": {
      "provider": "ollama",
      "model": "deepseek-coder:7b",
      "temperature": 0.5,
      "maxTokens": 1000,
      "stream": false  // 本地模型建议关闭流式
    }
  }
}
```

#### 多模型配置：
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
      "model": "deepseek-coder:7b"
    },
    "coding": {
      "provider": "ollama",
      "model": "deepseek-coder:7b",
      "temperature": 0.3,
      "maxTokens": 2000
    },
    "chat": {
      "provider": "ollama", 
      "model": "llama3.2:7b",
      "temperature": 0.7,
      "maxTokens": 1000
    }
  }
}
```

### 4. 性能优化指南

#### 硬件要求：
| 模型大小 | 最小RAM | 推荐RAM | VRAM需求 |
|----------|---------|---------|----------|
| 7B 4-bit | 8GB | 16GB | 4GB+ |
| 13B 4-bit | 12GB | 24GB | 8GB+ |
| 34B 4-bit | 20GB | 32GB+ | 12GB+ |

#### Ollama参数优化：
```bash
# 设置运行参数
ollama run deepseek-coder:7b --num-predict 1000 --temperature 0.5

# 或创建自定义模型文件
cat > Modelfile << EOF
FROM deepseek-coder:7b
PARAMETER temperature 0.5
PARAMETER num_predict 1000
PARAMETER num_thread 8
EOF

ollama create deepseek-coder-custom -f ./Modelfile
```

#### nanobot性能配置：
```json
{
  "providers": {
    "ollama": {
      "apiBase": "http://localhost:11434",
      "timeout": 180,  // 长文本需要更长时间
      "maxRetries": 2
    }
  },
  "agents": {
    "defaults": {
      "provider": "ollama",
      "model": "deepseek-coder:7b",
      "temperature": 0.5,
      "maxTokens": 800,  // 本地模型建议较小值
      "topK": 40,
      "repeatPenalty": 1.1
    }
  }
}
```

## 🔄 混合配置方案

### 1. 智能回退配置

```json
{
  "providers": {
    "deepseek": {
      "apiKey": "sk-xxxxxxxxxxxxxxxxxxxxxxxx",
      "priority": 1
    },
    "ollama": {
      "apiBase": "http://localhost:11434",
      "priority": 2
    }
  },
  "agents": {
    "defaults": {
      "model": "deepseek-chat",
      "provider": "auto",  // 自动选择
      "fallbackSequence": ["deepseek", "ollama"]
    }
  }
}
```

### 2. 按任务类型配置

```json
{
  "agents": {
    "defaults": {
      "provider": "deepseek",
      "model": "deepseek-chat"
    },
    "coding": {
      "provider": "ollama",
      "model": "deepseek-coder:7b",
      "temperature": 0.3
    },
    "research": {
      "provider": "deepseek",
      "model": "deepseek-chat",
      "temperature": 0.7,
      "maxTokens": 4000
    },
    "quick": {
      "provider": "ollama",
      "model": "phi3.5:3.8b",
      "temperature": 0.5,
      "maxTokens": 500
    }
  }
}
```

### 3. 环境变量控制

```bash
# 设置环境变量选择提供商
export NANOBOT_PROVIDER="deepseek"  # 或 "ollama"

# 启动时指定
nanobot agent --provider deepseek
```

## 🧪 测试与验证

### 1. 连接测试脚本

创建测试文件 `test_providers.py`：

```python
#!/usr/bin/env python3
import requests
import json
import sys

def test_deepseek(api_key):
    """测试DeepSeek API连接"""
    url = "https://api.deepseek.com/v1/chat/completions"
    headers = {
        "Authorization": f"Bearer {api_key}",
        "Content-Type": "application/json"
    }
    data = {
        "model": "deepseek-chat",
        "messages": [{"role": "user", "content": "Hello"}],
        "max_tokens": 10
    }
    
    try:
        response = requests.post(url, headers=headers, json=data, timeout=10)
        if response.status_code == 200:
            print("✅ DeepSeek API 连接正常")
            return True
        else:
            print(f"❌ DeepSeek API 错误: {response.status_code}")
            return False
    except Exception as e:
        print(f"❌ DeepSeek API 异常: {e}")
        return False

def test_ollama():
    """测试Ollama连接"""
    url = "http://localhost:11434/api/generate"
    data = {
        "model": "deepseek-coder:7b",
        "prompt": "Hello",
        "stream": False
    }
    
    try:
        response = requests.post(url, json=data, timeout=30)
        if response.status_code == 200:
            print("✅ Ollama 连接正常")
            return True
        else:
            print(f"❌ Ollama 错误: {response.status_code}")
            return False
    except Exception as e:
        print(f"❌ Ollama 异常: {e}")
        return False

def test_nanobot_config():
    """测试nanobot配置"""
    import os
    config_path = os.path.expanduser("~/.nanobot/config.json")
    
    if not os.path.exists(config_path):
        print("❌ 配置文件不存在")
        return False
    
    try:
        with open(config_path, 'r', encoding='utf-8') as f:
            config = json.load(f)
        
        print("✅ 配置文件语法正确")
        
        # 检查必要字段
        if "providers" in config and "agents" in config:
            print("✅ 配置结构完整")
            return True
        else:
            print("❌ 配置缺少必要字段")
            return False
            
    except json.JSONDecodeError as e:
        print(f"❌ 配置文件JSON错误: {e}")
        return False
    except Exception as e:
        print(f"❌ 配置文件读取错误: {e}")
        return False

if __name__ == "__main__":
    print("=== nanobot 配置测试 ===\n")
    
    # 读取DeepSeek API密钥
    api_key = None
    try:
        with open(os.path.expanduser("~/.nanobot/config.json"), 'r') as f:
            config = json.load(f)
            api_key = config.get("providers", {}).get("deepseek", {}).get("apiKey")
    except:
        pass
    
    results = []
    
    # 测试配置
    results.append(("配置文件", test_nanobot_config()))
    
    # 测试DeepSeek
    if api_key:
        results.append(("DeepSeek API", test_deepseek(api_key)))
    else:
        print("⚠️  DeepSeek API密钥未配置")
        results.append(("DeepSeek API", False))
    
    # 测试Ollama
    results.append(("Ollama", test_ollama()))
    
    print("\n=== 测试结果 ===")
    for name, success in results:
        status = "✅" if success else "❌"
        print(f"{status} {name}")
    
    # 总结
    success_count = sum(1 for _, s in results if s)
    total_count = len(results)
    
    print(f"\n通过率: {success_count}/{total_count}")
    
    if success_count == total_count:
        print("🎉 所有测试通过！")
        sys.exit(0)
    else:
        print("⚠️  部分测试失败，请检查配置")
        sys.exit(1)
```

### 2. 性能基准测试

```bash
# 测试DeepSeek API响应时间
time nanobot agent -m "写一个简单的Python函数" --provider deepseek

# 测试Ollama响应时间  
time nanobot agent -m "写一个简单的Python函数" --provider ollama

# 测试不同模型的性能
for model in "deepseek-coder:7b" "llama3.2:7b" "qwen2.5:7b"; do
  echo "测试模型: $model"
  time ollama run $model "1+1等于几?"
done
```

## 🐛 常见问题解决

### DeepSeek API问题：

#### Q1: API密钥无效
```
错误：Invalid authentication
解决：
1. 确认密钥正确复制（不要有空格）
2. 检查密钥是否过期
3. 确认账户有可用额度
```

#### Q2: 模型不可用
```
错误：Model not found
解决：
1. 确认模型名称正确：deepseek-chat 或 deepseek-coder
2. 检查API端点是否正确
3. 查看DeepSeek平台公告
```

#### Q3: 速率限制
```
错误：Rate limit exceeded
解决：
1. 降低调用频率
2. 使用本地模型作为备用
3. 升级账户套餐
```

### Ollama本地问题：

#### Q1: 模型下载失败
```
错误：Error pulling model
解决：
1. 检查网络连接
2. 尝试更换镜像源
3. 手动下载模型文件
```

#### Q2: 内存不足
```
错误：Out of memory
解决：
1. 关闭其他应用程序
2. 使用更小的模型（如3B版本）
3. 增加虚拟内存
4. 使用CPU-only模式
```

#### Q3: 响应速度慢
```
现象：生成每个token需要1秒以上
解决：
1. 使用量化版本（4-bit, 5-bit）
2. 减少max_tokens参数
3. 升级硬件（GPU加速）
4. 调整num_thread参数
```

### nanobot集成问题：

#### Q1: 无法连接到Ollama
```
错误：Connection refused
解决：
1. 确认Ollama服务正在运行
2. 检查端口11434是否开放
3. 验证apiBase配置：http://localhost:11434
```

#### Q2: 响应超时
```
错误：Timeout
解决：
1. 增加timeout配置（120-180秒）
2. 减少maxTokens参数
3. 检查模型是否正常加载
```

#### Q3: 混合配置冲突
```
现象：无法自动切换提供商
解决：
1. 明确指定provider: "auto"
2. 配置正确的fallbackSequence
3. 检查各提供商连接状态
```

## 📊 配置选择建议

### 根据使用场景：

#### 开发环境：
```json
{
  "providers": {
    "deepseek": { "apiKey": "sk-xxx" },
    "ollama": { "apiBase": "http://localhost:11434" }
  },
  "agents": {
    "defaults": {
      "provider": "auto",
      "model": "deepseek-chat",
      "fallbackSequence": ["deepseek", "ollama"]
    }
  }
}
```

#### 生产环境：
```json
{
  "providers": {
    "deepseek": {
      "apiKey": "sk-xxx",
      "timeout": 30,
      "maxRetries": 3
    }
  },
  "agents": {
    "defaults": {
      "provider": "deepseek",
      "model": "deepseek-chat",
      "temperature": 0.7,
      "maxTokens": 2000
    }
  }
}
```

#### 隐私敏感环境：
```json
{
  "providers": {
    "ollama": {
      "apiBase": "http://localhost:11434",
      "timeout": 120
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

## 🔄 配置备份与迁移

### 备份配置：
```bash
# 备份整个配置目录
cp -r ~/.nanobot ~/.nanobot.backup

# 只备份配置文件
cp ~/.nanobot/config.json ~/.nanobot/config.json.backup.$(date +%Y%m%d)

# 导出配置
nanobot config export > nanobot-config-export.json
```

### 迁移到新机器：
```bash
# 1. 在新机器安装nanobot
pip install nanobot-ai

# 2. 复制配置目录
scp -r user@old-machine:~/.nanobot ~/

# 3. 测试配置
nanobot agent -m "测试迁移"
```

### 版本升级：
```bash
# 升级nanobot
pip install -U nanobot-ai

# 检查配置兼容性
nanobot config validate

# 如有问题，参考升级指南
```

---

## 📝 总结

### 最佳实践：
1. **开发测试**：使用DeepSeek API + Ollama混合模式
2. **生产部署**：优先使用DeepSeek API，配置备用方案
3. **隐私环境**：使用Ollama本地模型，确保数据安全
4. **性能优化**：根据硬件调整模型大小和参数

### 监控建议：
1. 定期检查API使用量
2. 监控本地模型内存使用
3. 记录响应时间和错误率
4. 设置告警机制

### 扩展方向：
1. 添加更多本地模型支持
2. 实现智能路由策略
3. 开发模型性能监控
4. 创建配置管理界面

通过合理配置DeepSeek API和本地LLM，你可以在性能、成本和隐私之间找到最佳平衡点。