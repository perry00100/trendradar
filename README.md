# TrendRadar · 全网热点实时聚合推送

> *"告别无效刷屏，只看真正关心的新闻资讯"*
> 来源：小红书 @成也2077
> 项目：github.com/sansan0/TrendRadar

---

## 🎯 项目概览

| 项目 | 信息 |
|------|------|
| 官方仓库 | [sansan0/TrendRadar](https://github.com/sansan0/TrendRadar) |
| Stars | 42万+ ⭐ |
| 语言 | Python |
| 定位 | 多平台热点舆情监控 + AI 智能分析 + 实时推送 |
| 部署门槛 | **30秒** 网页部署，无需编程 |

---

## 🔥 核心功能

### 1. 全网热点聚合

默认监控 **11+ 主流平台**，可扩展至 **35个平台**：

| 平台 | 状态 |
|------|------|
| 📱 抖音热榜 | ✅ |
| 💬 知乎热榜 | ✅ |
| 📺 B站热门 | ✅ |
| 📰 微博热搜 | ✅ |
| 🔍 百度热搜 | ✅ |
| 💰 华尔街见闻 | ✅ |
| 📰 财联社热门 | ✅ |
| 📖 贴吧热帖 | ✅ |
| 🌊 澎湃新闻 | ✅ |
| 📡 今日头条 | ✅ |
| 💹 自定义平台 | ➕ 可配置 |

### 2. 三种智能推送策略

| 模式 | 适合人群 |
|------|---------|
| 📊 **当日汇总** | 企业管理者 / 普通用户 |
| 📌 **当前榜单** | 自媒体人 / 内容创作者 |
| 🔔 **增量监控** | 投资者 / 交易员 |

### 3. 精准内容筛选

支持四种关键词语法（`config/frequency_words.txt`）：

```
AI              # 普通词：包含即推送
+比亚迪          # 必须词：必须同时出现
!娱乐圈          # 过滤词：包含则不推送
AI×5             # 数量限制：该词最多推送5条
```

### 4. 热点趋势分析

- 📈 时间轴追踪
- 🔥 热度变化统计
- 🆕 新增检测
- 🔁 持续性分析
- 🌐 跨平台对比

### 5. 多渠道实时推送

| 渠道 | 状态 |
|------|------|
| 企业微信 | ✅ |
| 飞书 | ✅ |
| 钉钉 | ✅ |
| Telegram | ✅ |
| 邮件 | ✅ |
| ntfy | ✅ |
| Bark（iOS） | ✅ v3.3.0+ |
| Slack | ✅ v3.4.0+ |

### 6. AI 智能对话分析（MCP 协议）

基于 MCP 协议，支持 **13 种分析工具**：

- 趋势追踪
- 情感分析
- 相似新闻检索
- 跨平台关联分析
- 自然语言对话式查询

---

## 🚀 快速部署（30秒）

### 方式一：GitHub Pages（推荐）

```bash
# 1. Fork 本项目
# 访问 https://github.com/sansan0/TrendRadar 点击 Fork

# 2. 开启 GitHub Actions
# Settings → Actions → General → Allow all actions

# 3. 访问你的 Pages 地址
# https://你的用户名.github.io/TrendRadar/
```

### 方式二：Docker 部署

```bash
git clone https://github.com/sansan0/TrendRadAr.git
cd TrendRadAr
docker-compose up -d
```

### 方式三：本地 Python 运行

```bash
pip install -r requirements.txt
python main.py
```

---

## ⚙️ 目录结构

```
TrendRadAr/
├── .github/          # GitHub Actions 自动化
├── _image/           # 图片资源
├── config/           # 配置文件（关键词、平台列表）
├── docker/           # Docker 配置
├── mcp_server/       # MCP 协议 AI 分析服务
├── output/news/       # 历史新闻输出
└── trendradar/       # 核心业务逻辑
```

---

## 💡 适用人群

- 📰 **媒体从业者**：快速掌握全网热点
- 📱 **自媒体人**：选题灵感来源
- 📊 **投资者 / 交易员**：增量监控，快人一步
- 🏢 **企业管理者**：当日汇总，高效获取情报
- 👨‍💻 **开发者**：开源学习，二次开发

---

## 📚 学习资源

| 资源 | 链接 |
|------|------|
| 官方仓库 | [sansan0/TrendRadAr](https://github.com/sansan0/TrendRadAr) |
| CSDN 部署教程 | [30秒部署指南](https://blog.csdn.net/qq_57126168/article/details/155493716) |
| 中文详细文档 | README-CN.md（仓库内） |

---

## 🔗 相关项目收藏

| 项目 | 说明 |
|------|------|
| [bitnet](https://github.com/perry00100/bitnet) | 微软 1-bit LLM |
| [ai-trader](https://github.com/perry00100/ai-trader) | 港大智能炒股 |
| [PraisonAI](https://github.com/MervinPraison/PraisonAI) ⭐ | 多智能体框架 |

---

## ⚠️ 重要公告（2025年12月）

> 由于 Fork 数量激增导致 GitHub 服务器压力过大，官方已暂停「一键 Fork 部署」。
> 请关注 **v4.0.0** 版本更新，届时将恢复合规部署方式。

---

*收藏时间：2026-06-27*  
*收藏人：perry00100*
