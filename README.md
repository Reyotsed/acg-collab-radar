# CollabRadar 联动雷达

发现二次元 IP 与茶饮、咖啡、快餐、食品及主题餐厅的联动消息。

## 在线访问

**[https://reyotsed.github.io/acg-collab-radar/](https://reyotsed.github.io/acg-collab-radar/)**

无需注册，打开网站即可浏览。所有访客看到的是同一份最新发布数据。

[查看原神联动档案](https://reyotsed.github.io/acg-collab-radar/ip/genshin/) · [反馈问题](https://github.com/Reyotsed/acg-collab-radar/issues) · [自动部署状态](https://github.com/Reyotsed/acg-collab-radar/actions/workflows/sync-and-deploy.yml)

[![Sync and deploy GitHub Pages](https://github.com/Reyotsed/acg-collab-radar/actions/workflows/sync-and-deploy.yml/badge.svg)](https://github.com/Reyotsed/acg-collab-radar/actions/workflows/sync-and-deploy.yml)

## 现在可以做什么

- **浏览国内联动时间线**：正在进行优先，即将开始其次，历史联动最后。
- **查看活动状态和时间**：明确区分开始日期、结束日期与公告更新时间。
- **进入单个 IP 档案**：集中查看该 IP 的当前与历史餐饮联动。
- **追溯公告来源**：每条记录保留官方或媒体来源链接，不只展示模型摘要。
- **定时发现新消息**：已接入原神、崩铁、崩三、绝区零和明日方舟官方公告源，自动解析、去重并更新网站。

当前是早期 Demo，聚焦**中国大陆的二次元餐饮联动**。它不是全网实时监控，也不保证所有品牌与活动均已收录。

## 数据从哪里来

网站目前包含三类内容：

| 数据 | 用途 |
|---|---|
| 静态演示快照 | 展示产品界面和时间线交互，参考日期为 2026-11-04 |
| 官方源同步记录 | 从原神、崩铁、崩三、绝区零和明日方舟公开公告中提取的真实餐饮联动，保留原始公告链接 |
| Wiki 补充记录 | 监控 ChineseFoodWiki 饮品时间线的页面修订，只解析新增或修改的表格行，并保留 Wiki 列出的原始来源 |
| 全网 Search 补漏 | 每天用 Firecrawl Search 发现最近餐饮联动，URL 去重后复用现有抓取、解析和校验链路 |

自动同步流程：

```text
游戏官方公告 → 公告 ID / 内容哈希检测 → 候选筛选
ChineseFoodWiki → revid 检测 → 行哈希检测 → 仅取变更行
Firecrawl Search → 最近 7 天结果 → URL 去重与 IP 预筛选
→ Wiki 初始化抓全部 Sources / 其他来源限量抓取 → DeepSeek 解析
→ 字段校验与去重 → JSON 数据 → 静态网站
```

当前 IP 注册表包含 **80 个游戏、动画和角色 IP**，支持常用中英文简称并按最长有效别名匹配，例如“三角洲”识别为“三角洲行动”，“终末地”独立于“明日方舟”。未收录 IP 仍会跳过，避免模糊归类。活动地区覆盖中国大陆和台港澳，日本活动单独区分。

每个游戏从最新公告开始向后查找，只保留最近一年内的最新一条有效餐饮联动；发现已同步联动时会检查完整当前页再停止，不建立多年历史存档。

ChineseFoodWiki 首次只建立修订基线，不批量导入历史。后续 revid 不变且没有待重试行时，不抓正文、不调用模型或 Firecrawl；revid 变化时仅处理新增或修改行，自动增量最多抓取两个 Sources。Wiki 是饮品补充源，不能替代快餐、食品等官方来源。

Firecrawl Search 每 20 小时最多运行一次，使用 3 组最近 7 天查询，每天最多抓取 5 个筛选后的新页面。需要在仓库的 Actions secrets 中配置 `FIRECRAWL_API_KEY`，否则显示 `disabled` 且不消耗。`data/sources/web-discovery.json` 保存 URL 去重、待续跑页面、最近 30 轮和累计预估额度；实际账单仍以 Firecrawl 控制台为准。

手动初始化使用 `npm run sync:sources -- --source=chinesefoodwiki --manual`，默认处理全部 Wiki 行并抓取每个已收录 IP 行的全部 Sources。扩充 IP 库后的完整初始化共检查 34 行、补全 24 行，最终形成 21 条 Wiki 详细记录，全站共 24 条真实记录。三角洲行动（台湾）、无畏契约、明日方舟：终末地等均已实际入库，失败行已通过 `pendingRows` 和纯文本降级重试处理完毕。

GitHub Actions 每天定时运行两次，也可以在仓库中手动触发。即使公告没有变化，重新构建也会刷新活动状态。信息源单次错误只写日志和每次运行摘要，不发送失败邮件；测试、构建或 Pages 部署失败仍保留告警。GitHub 调度可能延迟，因此页面不承诺秒级更新。

未官宣的日期保存为 `null`，不会让模型猜测。没有开始日期的公告显示“日期待定”；只要有开始日期但没有结束日期，无论是否“售完即止”，都默认一个月后截止并标注“默认截止”，到期自动进入历史联动，避免长期占用“正在进行”。静态演示记录会明确标记“演示快照”，不与真实入库记录混同。

## 接下来计划做什么

- 接入更多二次元 IP 与餐饮品牌官方信息源
- 增加活动修订、延期、取消和来源健康状态
- 扩展更多地区与联动类型
- 提供关键词订阅、定时摘要和主动推送
- 将 JSON 数据平滑迁移到服务器数据库与查询 API

## 参与建设

你可以通过 [GitHub Issues](https://github.com/Reyotsed/acg-collab-radar/issues) 提交：

- 联动信息纠错：请附官方公告或可靠来源
- 新 IP 或品牌信息源：请说明官网、官方账号或公开 API
- 功能建议与重复记录报告
- 网页解析、别名和来源适配器贡献

开发前请阅读 [DEVELOPMENT.md](./docs/DEVELOPMENT.md)，其中记录了数据规则、同步算法、环境配置、部署方式和变更历史。只想快速看懂网站如何运作，可以直接用浏览器打开 [六张流程图](./docs/architecture.html)：网页访问、静态发布、官方源、Wiki 增量、Firecrawl 调用边界和数据存储。

## 本地运行

访客不需要安装任何依赖。以下命令只用于开发：

```bash
npm ci
cp .env.example .env
npm run dev
```

打开 `http://localhost:3000`。本地公告解析工作台位于 `http://localhost:3000/ingest`。

只浏览页面不需要密钥；执行真实公告解析前，需要在 `.env` 中配置 `DEEPSEEK_API_KEY`。五个游戏官方源和 Wiki 修订元数据不消耗 Firecrawl；Wiki 变更行的 Sources 详情补全、本地工作台解析普通网页会使用已配置的 `FIRECRAWL_API_KEY`，失败时回退普通 HTTP。

```bash
# 运行测试
npm test

# 验证完整网站构建
npm run build

# 验证 GitHub Pages 静态构建
npm run build:pages

# 手动同步全部官方公告和 Wiki
npm run sync:sources

# 只同步一个来源（可选 genshin / hsr / bh3 / zzz / arknights / chinesefoodwiki）
npm run sync:sources -- --source=chinesefoodwiki
```

## 部署方式

当前使用 **GitHub Actions + GitHub Pages**，不需要常驻服务器：

- 推送代码到 `main`：构建并发布当前数据。
- 定时或手动运行工作流：同步公告、提交数据变化并发布。
- 公开站只包含时间线和 IP 详情；本地解析工作台与管理 API 不会部署到 Pages。

自托管所需的 Pages 权限、Secret、工作流和服务器迁移说明见 [DEVELOPMENT.md](./docs/DEVELOPMENT.md)。

## 信息说明

本项目与所收录 IP、游戏公司及餐饮品牌没有隶属或官方合作关系。相关名称与商标归各自权利人所有，活动信息请以原始公告和门店实际规则为准。
