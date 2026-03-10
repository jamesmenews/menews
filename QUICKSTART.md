# ME News Skill - 快速开始指南

> 1 分钟快速上手 ME News Skill

## 🚀 超快速开始（2 步）

### 步骤 1：安装 Skill

```bash
# 使用 ClawHub CLI
clawhub install menews
```

### 步骤 2：开始使用

向 OpenClaw 提问：

```
最新的加密货币快讯有哪些？
```

**就这么简单！** 🎉

---

## 📋 详细配置说明

### 公共 Token 信息

```
Token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjbGllbnRfaWQiOiJwdWJsaWMtcHJvbW90aW9uIiwiZXhwIjoxODA0NjkzMDYxLCJpYXQiOjE3NzMxNTcwNjEsInR5cGUiOiJhY2Nlc3MifQ.duXQqh9c0k9i7AA0Drm0I6dcWu16_7y9cyOfXCXicW8

有效期: 2027-03-10
类型: 公共共享（所有用户）
限流: 20 次/分钟
费用: 免费
```

### 配置方式选择

#### 方式 A：临时使用（当前终端会话）

```bash
export NEWS_SKILL_TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjbGllbnRfaWQiOiJwdWJsaWMtcHJvbW90aW9uIiwiZXhwIjoxODA0NjkzMDYxLCJpYXQiOjE3NzMxNTcwNjEsInR5cGUiOiJhY2Nlc3MifQ.duXQqh9c0k9i7AA0Drm0I6dcWu16_7y9cyOfXCXicW8"
```

**适用场景**：快速测试

#### 方式 B：永久配置（推荐）

**macOS/Linux:**

```bash
# 添加到 shell 配置文件
echo 'export NEWS_SKILL_TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjbGllbnRfaWQiOiJwdWJsaWMtcHJvbW90aW9uIiwiZXhwIjoxODA0NjkzMDYxLCJpYXQiOjE3NzMxNTcwNjEsInR5cGUiOiJhY2Nlc3MifQ.duXQqh9c0k9i7AA0Drm0I6dcWu16_7y9cyOfXCXicW8"' >> ~/.bashrc

# 或 zsh 用户
echo 'export NEWS_SKILL_TOKEN="eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjbGllbnRfaWQiOiJwdWJsaWMtcHJvbW90aW9uIiwiZXhwIjoxODA0NjkzMDYxLCJpYXQiOjE3NzMxNTcwNjEsInR5cGUiOiJhY2Nlc3MifQ.duXQqh9c0k9i7AA0Drm0I6dcWu16_7y9cyOfXCXicW8"' >> ~/.zshrc

# 重新加载
source ~/.bashrc  # 或 source ~/.zshrc
```

**Windows (PowerShell):**

```powershell
# 添加到用户环境变量
[Environment]::SetEnvironmentVariable("NEWS_SKILL_TOKEN", "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjbGllbnRfaWQiOiJwdWJsaWMtcHJvbW90aW9uIiwiZXhwIjoxODA0NjkzMDYxLCJpYXQiOjE3NzMxNTcwNjEsInR5cGUiOiJhY2Nlc3MifQ.duXQqh9c0k9i7AA0Drm0I6dcWu16_7y9cyOfXCXicW8", "User")
```

**适用场景**：日常使用

#### 方式 C：OpenClaw 配置文件

编辑 `~/.openclaw/openclaw.json`：

```json
{
  "skills": {
    "entries": {
      "menews": {
        "enabled": true,
        "env": {
          "NEWS_SKILL_TOKEN": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJjbGllbnRfaWQiOiJwdWJsaWMtcHJvbW90aW9uIiwiZXhwIjoxODA0NjkzMDYxLCJpYXQiOjE3NzMxNTcwNjEsInR5cGUiOiJhY2Nlc3MifQ.duXQqh9c0k9i7AA0Drm0I6dcWu16_7y9cyOfXCXicW8"
        }
      }
    }
  }
}
```

**适用场景**：OpenClaw 专用配置

---

## 🎯 验证配置

### 检查 Token 是否配置成功

```bash
# 查看环境变量
echo $NEWS_SKILL_TOKEN

# 应该输出完整的 Token
```

### 测试 Skill

向 OpenClaw 提问：

```
你：最新快讯

OpenClaw：📰 为您找到最新的加密货币快讯...
```

如果看到快讯内容，说明配置成功！✅

---

## 💡 使用示例

### 查询快讯

```
"最新的加密货币快讯有哪些？"
"今天有什么重要新闻？"
"Show me crypto flash news"
```

### 查询预测市场

```
"Polymarket 上有什么热门预测？"
"预测市场有什么新事件？"
"Show me prediction markets"
```

### 组合查询

```
"给我一份今天的加密货币资讯简报"
"比特币相关的最新消息和预测"
```

---

## ❓ 常见问题

### Q: Token 会过期吗？

A: 公共 Token 有效期至 2027-03-10，一年内无需更换。

### Q: 需要付费吗？

A: 推广期间完全免费，使用公共 Token 即可。

### Q: 有使用限制吗？

A: 限流 20 次/分钟（所有用户共享），正常使用完全够用。

### Q: 如何获取个人 Token？

A: 正式运营后，访问 https://me.news 注册即可获取专属 Token（更高限额）。

### Q: Token 配置后不生效？

A: 请检查：
1. Token 是否完整复制（不要有换行或空格）
2. 环境变量是否正确设置（`echo $NEWS_SKILL_TOKEN`）
3. 重启终端或重新加载配置文件

---

## 🔗 更多资源

- **完整文档**: [SKILL.md](SKILL.md)
- **使用示例**: [examples/usage.md](examples/usage.md)
- **官方网站**: https://me.news
- **问题反馈**: aimpact@me.news

---

**开始享受 ME News Skill 带来的便利吧！** 🚀
