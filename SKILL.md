---
name: menews
version: 1.0.0
description: ME News - 获取加密货币快讯和 Polymarket 预测事件。提供实时快讯、预测市场数据，帮助用户了解加密货币行业动态。
author: ME News Team
homepage: https://me.news
metadata:
  category: news
  tags:
    - crypto
    - news
    - polymarket
    - prediction
triggers:
  - news
  - 新闻
  - 快讯
  - flash
  - crypto news
  - polymarket
  - prediction
  - 预测市场
---

# ME News Skill

获取加密货币行业快讯和 Polymarket 预测市场数据。

## 功能特性

- **📰 快讯列表** - 获取最新的加密货币行业快讯
- **🎯 预测事件** - 查询 Polymarket 预测市场的活跃事件
- **🔄 实时更新** - 数据实时同步，保持最新
- **🌐 中英双语** - 支持中英文查询

## 快速开始

### 🎉 无需配置，立即使用！

本 Skill 使用**完全公开的 API**，无需任何认证或配置。

安装后直接使用触发词

## 使用示例

### 获取快讯列表

**用户提问**：
- "最近有什么加密货币新闻？"
- "Show me the latest crypto flash news"
- "今天的快讯"

**Skill 行为**：
1. 调用 ME News API 获取快讯列表
2. 解析并格式化数据
3. 返回清晰易读的快讯摘要

**返回示例**：
```
📰 最新加密货币快讯（前 5 条）

1. 【标题】比特币突破 $70,000
   时间：2026-03-10 23:00
   摘要：比特币价格突破 7 万美元关口...
   
2. 【标题】以太坊升级即将到来
   时间：2026-03-10 22:30
   摘要：以太坊将在下周进行重大升级...
   
...
```

### 查询预测事件

**用户提问**：
- "Polymarket 上有什么热门预测？"
- "Show me active prediction markets"
- "预测市场有什么新事件？"

**Skill 行为**：
1. 调用 Polymarket 事件 API
2. 筛选活跃事件
3. 展示事件详情和赔率

**返回示例**：
```
🎯 Polymarket 活跃预测事件

1. 【事件】2024 年美国总统大选
   市场：Politics
   流动性：$5.2M
   活跃度：高
   
2. 【事件】比特币年底价格预测
   市场：Crypto
   流动性：$2.1M
   活跃度：中
   
...
```

## API 端点

**API 基础地址**: `https://agent.me.news`

Skill 使用以下 API 端点（Skill 自动调用，无需手动配置）：

### 快讯列表
```
GET https://agent.me.news/skill/flash/list
```

**参数**：
- `page` (int): 页码，默认 1
- `size` (int): 每页数量，默认 20，最大 50

**示例**：
```bash
curl 'https://agent.me.news/skill/flash/list?page=1&size=20'
```

### 预测事件
```
GET https://agent.me.news/skill/poly/events
```

**参数**：
- `page` (int): 页码，默认 1
- `size` (int): 每页数量，默认 20，最大 50
- `active_only` (bool): 仅显示活跃事件，默认 true

**示例**：
```bash
curl 'https://agent.me.news/skill/poly/events?page=1&size=20&active_only=true'
```

## 配置选项

本 Skill 无需任何配置，API 完全公开。

如需自定义 API 地址（高级用户）：

| 选项 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `NEWS_API_BASE_URL` | string | https://agent.me.news | API 基础地址（可选） |

## 触发词

Skill 会在以下情况下自动激活：

- 用户提到 "新闻"、"快讯"、"news"、"flash"
- 用户询问 "加密货币"、"crypto"、"bitcoin"、"ethereum"
- 用户提到 "Polymarket"、"预测市场"、"prediction"
- 用户询问 "市场动态"、"行业资讯"

## 实现细节

### 数据处理

Skill 会自动：
- 清洗 HTML 标签，提取纯文本
- 格式化时间为易读格式
- 过滤无效或重复数据
- 按时间倒序排列

### 错误处理

常见错误及解决方案：

**Token 无效**
```json
{
  "detail": "无效的 Token"
}
```
**解决**：访问 https://me.news 检查 `NEWS_SKILL_TOKEN` 是否正确配置

**Token 过期**
```json
{
  "detail": "Token 已过期"
}
```
**解决**：访问 https://me.news 重新获取 Token

**API 请求失败**
```json
{
  "detail": "CMS 请求失败"
}
```
**解决**：检查网络连接，稍后重试

## 限流说明

- 默认限流：20 次/分钟
- 推广期间使用公共 Token，所有用户共享限额
- 正式运营后，每个用户独立限额

## 注意事项

1. **Token 安全**
   - 不要在公开场合分享您的 Token
   - Token 泄露后请立即重新生成

2. **推广期间**
   - 当前使用公共 Token，所有用户共享
   - Token 有效期 365 天
   - 正式运营后将启用用户独立 Token

3. **数据时效性**
   - 快讯数据实时更新
   - 预测市场数据每 5 分钟刷新
   - 建议定期查询获取最新信息

## 故障排查

### Skill 未激活

**问题**：OpenClaw 没有调用 ME News Skill

**解决**：
1. 确认 Skill 已安装：`clawhub list`
2. 检查环境变量是否配置
3. 尝试更明确的触发词，如 "使用 ME News 获取快讯"

### 返回数据为空

**问题**：API 返回成功但没有数据

**解决**：
1. 检查查询参数是否正确
2. 尝试调整 `page` 和 `size` 参数
3. 确认数据源是否有新内容

### 响应速度慢

**问题**：查询响应时间较长

**解决**：
1. 减少 `size` 参数值
2. 检查网络连接
3. 避免频繁查询，使用缓存结果

## 更新日志

### v1.0.0 (2026-03-10)
- ✨ 初始版本发布
- ✅ 支持快讯列表查询
- ✅ 支持 Polymarket 预测事件查询
- ✅ JWT Token 认证
- ✅ 中英双语支持

## 支持与反馈

- **问题反馈**：https://github.com/your-org/news-skill-server/issues
- **功能建议**：https://github.com/your-org/news-skill-server/discussions
- **邮件联系**：aimpact@me.news
- **官方网站**：https://me.news

## 许可证

MIT License

---

**提示**：首次使用建议先测试简单查询，熟悉 Skill 功能后再进行复杂操作。
