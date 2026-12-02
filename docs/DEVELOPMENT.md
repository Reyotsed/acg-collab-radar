# CollabRadar 开发文档

> 本文档用于持续记录架构、数据规则、开发决策、验证结果和变更历史。后续每次相关修改都应追加变更记录，不只在聊天中说明。
>
> 可视化架构图位于 [`architecture.html`](./architecture.html)，可直接用浏览器打开，包含实时 Actions / 最近提交徽章。任何信息源、同步规则、数据结构、API、环境变量或部署流程变化，都必须在同一提交中同步更新该 HTML 对应章节，不得只修改日期。

## 1. 当前产品范围

中国版 ACG 联动情报站 Demo，当前关注**中国大陆及台港澳二次元 IP 与餐饮、食品、饮品及相关门店的联动**。IP 注册表当前有 80 个实体，Wiki 按最长有效别名匹配。

公开页面只保留一条竖向时间线：

- 正在进行的活动排在最前
- 即将开始的活动其次
- 已结束的活动最后
- 各组内部按公告更新时间从新到旧排列
- 只展示 IP、联动对象、联动时间、状态和公告链接
- 暂不展示热度、搜索、分类筛选、地区筛选

`/ingest` 是内部数据解析和官方源同步工作台，不作为公开页面的复杂功能展示。

## 2. 当前技术结构

```text
原神 / 崩铁 / 崩三 / 绝区零 getContentList
明日方舟 /api/news 三分类列表
        ↓
统一为标准公告 ID、标题、内容签名、发布时间和详情 URL
        ↓
发现本地未处理或内容变化的公告
        ↓
标题预筛选：联动 / 联名 / 合作 / 常见餐饮品牌
        ↓
米哈游 getContent 或官方 HTML 获取正文、图片与视频海报
        ↓
长图切块（不单独 OCR）
        ↓
DeepSeek deepseek-flash 多模态解析
        ↓
isCollab 语义复核 + Zod 字段校验 + 日期完整性检查
        ↓
JSON 去重入库，各来源独立保存处理状态
        ↓
国内联动时间线 / IP 时间线
```

ChineseFoodWiki 使用独立的 MediaWiki 修订链路：最新 `revid` → 本地修订比较 → 新版 wikitext → 六列表格行哈希 → IP 别名预筛选 → 初始化全部 Sources / 增量最多两个经 Firecrawl 补全 → 合并正文与图片进入 DeepSeek。首次只建立基线，不导入历史；revid 不变时不调用模型或 Firecrawl。

Firecrawl Search 是每日补漏链路：最近 7 天的三组查询 → URL 规范化与签名去重 → 联动 / 餐饮关键词和 IP 别名预筛选 → 每日最多 5 个页面 → 现有 DeepSeek Schema 与日期规则 → JSON。Search 只负责发现 URL，不直接生成公开记录。

### 技术栈

- Next.js 16 + React 19 + TypeScript
- DeepSeek `deepseek-flash` 原生多模态
- Firecrawl 作为普通网页的可选抓取 Provider
- Sharp 用于长图切块和 base64 图片输入
- Zod 用于模型输出校验
- JSON 文件作为 Demo 持久化；生产后续可换 PostgreSQL
- Docker / Docker Compose 用于服务器部署

## 3. 关键文件

```text
src/
  app/
    page.tsx                       国内单时间线首页
    ip/[id]/page.tsx               单 IP 时间线
    ingest/page.tsx                数据解析工作台
    api/ingest/route.ts            单 URL 解析
    api/ingest/confirm/route.ts    人工确认入库
    api/sources/sync/route.ts      全部官方源手动同步
    api/sources/genshin/sync/route.ts 原神兼容同步入口
  components/
    collab-timeline.tsx            共享竖向时间线
    domestic-timeline.tsx          国内首页
    simple-ip-detail.tsx           简洁 IP 详情
    ingest-workbench.tsx           URL 解析工作台
    source-sync-card.tsx           多来源同步卡片
  lib/
    data.ts                        静态演示快照与 IP 别名
    collabs.ts                     状态、日期、热度等查询逻辑
    imported-store.ts              确认记录持久化与 URL 去重
    ingest/                        抓取、图片处理、DeepSeek 解析
    sources/registry.ts            五个官方来源注册表
    sources/mihoyo.ts              米哈游内容接口连接器
    sources/arknights.ts           明日方舟官网连接器
    sources/sync.ts                共享增量扫描、筛选与入库
    sources/state.ts               各来源独立处理状态
    sources/web-discovery.ts       Firecrawl Search 发现、限额与消耗账本
data/                              联动记录与各来源处理状态
scripts/                           独立同步与 Pages 构建命令
tests/                             数据规则和来源筛选测试
docs/                              架构、部署与变更记录
Dockerfile / docker-compose.yml    IP:3000 部署配置
```

## 4. 环境配置

真实密钥只放 `.env`，不要写入 `.env.example` 或提交到 Git。

```bash
FIRECRAWL_API_KEY=
DEEPSEEK_API_KEY=
DEEPSEEK_BASE_URL=https://api.deepseek.com
DEEPSEEK_MODEL=deepseek-flash
INGEST_ADMIN_TOKEN=
```

- 五个游戏官方源和 Wiki 修订元数据不消耗 Firecrawl；Wiki 变更行通过 IP 预筛选后，最多两个 Sources 会经 Firecrawl 补全，revid 不变时消耗为 0。
- 本地工作台解析未接入的普通网页时也优先 Firecrawl，失败后回退普通 HTTP；`firecrawlAttempted` 会记录成功或失败后回退前是否实际发起过请求。
- 生产环境必须配置 `INGEST_ADMIN_TOKEN`，否则解析和同步写入接口会禁用。
- `DATA_FILE` 可覆盖联动记录位置，`SOURCE_STATE_DIR` 可覆盖各来源状态目录。
- `GENSHIN_STATE_FILE` 仅用于兼容读取旧原神状态；新状态统一写入 `data/sources/{source}.json`。
- `WIKI_STATE_FILE` 可单独覆盖 Wiki 修订与行哈希状态位置，默认是 `data/sources/chinesefoodwiki.json`。
- `WEB_DISCOVERY_STATE_FILE` 可覆盖 Search 去重与消耗账本，默认是 `data/sources/web-discovery.json`；未配置 Firecrawl Key 时该来源显示 `disabled`，不调用搜索。

## 5. 信息源同步规则

### 已验证来源

| 来源 | 公开数据入口 | 频道或修订 | 详情方式 |
|---|---|---|---|
| 原神 | `content_v2_user/app/16471662a82d418a` | `iChanId=719` | `getContent` |
| 崩铁 | `content_v2_user/app/1963de8dc19e461c` | `iChanId=255` | `getContent` |
| 崩三 | `content_v2_user/app/b9d5f96cd69047eb` | `iChanId=693` | `getContent` |
| 绝区零 | `content_v2_user/app/706fd13a87294881` | `iChanId=273` | `getContent` |
| 明日方舟 | `ak.hypergryph.com/api/news` | `ANNOUNCEMENT / ACTIVITY / NEWS` | 官方 HTML |
| ChineseFoodWiki | `www.chinesefoodwiki.org/api.php` | `Drink_IP_Collab_Timeline` 的 `revid` | MediaWiki wikitext 六列表格 |
| Firecrawl Search | `api.firecrawl.dev/v2/search` | 三组最近 7 天查询，20 小时频率限制 | 仅发现 URL，筛选后复用现有抓取与解析 |

五个游戏参数来自 2026-11-05 对官网新闻页真实网络请求和直接 API 响应的验证。旧米游社 `getNewsList` 当前返回 404，不作为来源。Wiki 于 2026-11-06 验证 `pageid=852`、`revid=3147`，34 行均可稳定拆成 Date / Brand / IP / Circle / Notes / Sources 六列。

### 新公告判定

各连接器统一输出公告 ID、标题、内容签名、发布时间和详情 URL。接口中出现、但本地没有处理过的 ID 才算新公告；已存在但内容哈希变化的公告按更新处理。不要仅通过 ID 大小判断新旧，因为列表可能包含置顶或重排。

### 分页与停止

- 每个来源最多扫描 20 页，公告发布时间超过 365 天时立即停止，不再解析或入库更早记录
- 已处理公告跳过重复解析；发现内容未变化的 `done` 联动时仍完整检查当前页，再停止扫描，避免同页重排的新公告被漏掉，更早候选不回填
- 标题命中“联动、联名、合作、KFC 或常见餐饮品牌”后才获取详情和调用模型
- 非候选公告标记 `ignored`；非餐饮联动统一转换为拒绝记录并继续
- 日期范围无效或活动开始时间超过 365 天时跳过；开始日期未知的近期真实公告以 `announced` 状态入库
- 每个来源找到最近一条可自动入库的真实餐饮联动后停止；公告修订写回原 ID 并合并来源，较旧候选不能删除同 IP 的更新记录
- 单个来源失败写入 `report.error`，其他来源继续执行；成功数据先构建部署，来源错误仅以 `::warning` 写入日志和每次运行摘要，不将 Workflow 标红、不触发失败邮件；测试、构建或 Pages 失败仍立即失败

### 幂等与失败

- 处理成功后才将 ID 标为 `done`，失败公告可在下一轮重试
- 各来源状态分别保存在 `data/sources/{source}.json`
- 同一公告 URL 不会重复创建联动记录
- 米哈游正文同时提取 `<img>` 与 `<video poster>`，支持只有 PV 封面的公告

### ChineseFoodWiki 修订增量

- 首次读取当前修订和 wikitext，保存 `revisionId / revisionTimestamp / rows[key]=hash`，不导入历史、不调用模型
- 后续先只读修订元数据；revid 不变且 `pendingRows` 为空时直接结束，不读取 wikitext，不调用 DeepSeek 或 Firecrawl
- revid 变化时解析六列表格，以“日期 + 品牌 + IP”生成稳定行键，以整行内容生成哈希，仅处理新增或修改行
- 先按现有 IP 名称和别名预筛选，未收录 IP 在 Sources 抓取和模型调用前直接跳过；所有候选中取最长有效别名，确保“明日方舟：终末地”优先于“明日方舟”，过短别名不单独作为依据以避免“观园吉 → 东方 Project”
- 手动初始化默认 `limit=all + sourceLimit=all`，处理全部行并抓取全部 Sources；自动增量默认每轮最新 5 行、每行最多两个 Sources，也可用 `--limit=N --source-limit=N` 覆盖；超出上限的行留到下轮且不推进游标
- 普通网页由 Firecrawl 获取 markdown/html，已接入官网仍走官方连接器，失败可回退普通 HTTP；跨域重定向会移除 `Authorization`，避免密钥转发给其他源站
- 合并 Wiki 行、来源正文和来源图片后交给 DeepSeek；Firecrawl 只负责抓取，不替代统一 Schema 和业务校验；每个来源正文最多 12000 字符、合计最多 45000 字符，降低空响应概率
- 模型 `tags` 最多保留 8 个、`evidenceQuotes` 最多保留 10 个，避免非关键数组超长导致整行失败
- 完整多模态输入失败时，使用同一来源正文但不含图片、最多 20000 字符的纯文本输入再降级重试；仍失败才进入 pendingRows
- 有完整 Wiki 日期时，先在 Sources 抓取前跳过不晚于当前 IP 最新记录的行，避免旧活动浪费 Firecrawl 和模型请求
- 所有 Sources 都失败时降级使用 Wiki 行；报告记录 `enrichedRows` 和实际是否发起 Firecrawl 请求
- 手动模式 `npm run sync:sources -- --source=chinesefoodwiki --manual` 可在 revid 不变时初始化全部行；必须先有基线，也可追加 `--limit=14 --source-limit=2` 限量补跑
- 表格结束符不参与单元格哈希，避免同一行移动位置造成伪变更
- Wiki 原始 URL 使用修订 permalink 和行锚点，存储则以 `chinesefoodwiki:{rowKey}` 生成稳定活动 ID；同一行修订会更新原记录并合并证据
- 明确海外地区、未收录 IP、非餐饮、缺少开始日期、日期无效或不晚于当前最新记录的行会跳过并记录原因；Wiki 的 Region: Taiwan/Hong Kong/Macau 分别映射为中国台湾/香港/澳门
- 多行按活动日期从新到旧处理，只有严格更新的 Wiki 活动才能替换该 IP 当前记录；同一稳定行 ID 的修订除外
- 某行解析失败时保留旧 revision 游标和该行旧哈希，并加入 `pendingRows`；即使 revid 和行哈希未变也会重试，成功或明确跳过后才移除，已删除的 Wiki 行不阻塞推进
- 报告包含 `baseline / manual / enrichedRows / previousRevisionId / revisionId / stateAdvanced / changedRows / imported / skipped / errors / firecrawlUsed`；基线和无变化时 `firecrawlUsed=false`，来源补全可能为 true

### Firecrawl Search 全网补漏

- 复用现有早晚同步 Workflow，但距上次搜索不足 20 小时时返回 `not-due`，保证每天最多实际运行一次；`npm run sync:sources -- --source=web-discovery` 可手动强制执行
- 必须在仓库 `Settings → Secrets and variables → Actions` 配置 `FIRECRAWL_API_KEY`；未配置时返回 `disabled`、账本保持 0，并在 Actions 页面摘要提示
- 三组查询分别覆盖泛餐饮、快餐品牌和高产出媒体域名；只请求 `web` 结果，`limit=10`、`tbs=sbd:1,qdr:w`，不附带 `scrapeOptions`，搜索阶段不抓正文
- URL 移除锚点与常见跟踪参数后去重，同时保存标题和摘要签名；签名未变化的 URL 不重复抓取，签名变化允许重新解析
- 抓取前要求标题或摘要同时命中联动词、餐饮词和已收录 IP 别名；每天最多处理 5 个页面，超额与失败页保存在 `pending` 后续处理
- 页面继续经过发布日期与最近一年检查、图片处理、DeepSeek Schema、活动日期和最新记录保护，不因为 Search 或 Agent 输出直接发布
- 每次查询按 2 额度、每个非官方页面按 1 额度估算，每日上限约 11 额度；失败请求也计入预估值，因此它是用于观察消耗的上限口径，不替代 Firecrawl 实际账单
- `data/sources/web-discovery.json` 保存 `seen / pending / history / totalEstimatedCredits`，保留最近 30 轮；工作台和 CLI 展示本轮及累计预估值，查询和解析错误纳入现有健康检查
- 本轮只使用模拟响应验证，不启用 Firecrawl Agent，也不新增第三方依赖

### 已验证样例

- 原神 `124755`：肯德基联动，五张原图切成 12 张图片切片
- 原神 `165750`：美团 / 大众点评，此前已验证首次与第二次幂等同步
- 崩铁 `165338`：Fate 联动 PV，官方正文和一张视频海报可读取，模型应拒绝非餐饮联动
- 崩三 `126678`：星穹铁道联动版本，正文与十张图片可读取，模型应拒绝非餐饮联动
- 绝区零 `165191`：KFC 联动，官方正文与图片可读取
- 明日方舟 `7352`：官方 HTML 正文与图片可读取；列表时间用于补充公告日期

## 6. 时间与展示规则

- `announcedAt` 是公告发布时间，不是活动开始时间
- 未公布结束日期必须保存 `null`，页面显示“结束时间未官宣”
- 未公布开始日期也必须保存 `null`，状态为 `announced`，页面显示“日期待定 / 活动时间未官宣”
- 官方明确“售完、发完、领完、赠完即止”时保存 `endRule=while_supplies_last`；只要存在开始日期且没有固定结束日期，无论是否有 endRule，都从开始日期起默认一个月后截止，页面标注“默认截止”，到期进入历史联动
- 静态演示记录带“演示快照”标签；真实入库记录显示官方或媒体来源，二者不得混同
- 官网内容展示有效期不能当作活动结束日期
- 公开时间线按状态分组，再按 `updatedAt`、`startDate` 倒序
- 首页展示 `region !== "日本"` 的记录，覆盖中国大陆、中国台湾、中国香港和中国澳门；模型、草稿和人工工作台使用同一地区枚举
- 测试通过 `COLLAB_REFERENCE_NOW=2026-11-04T12:00:00+08:00` 固定参考时间；正常开发和 Pages 构建使用当前时间

## 7. API

- `GET /api/ips/recent-collabs`：早期 IP 热度查询 API，保留作后续参考，公开首页已不使用
- `GET /api/ips/{id}/collabs?timeline=current|history|all`：指定 IP 联动
- `POST /api/ingest`：解析一个公告 URL
- `POST /api/ingest/confirm`：确认解析结果并入库
- `POST /api/sources/sync`：手动同步全部官方来源，逐来源返回报告
- `POST /api/sources/genshin/sync`：原神兼容同步入口

## 8. 运行与验证

```bash
npm install
cp .env.example .env
npm run dev
npm test
npm run build
npm run build:pages
npm run sync:sources
npm run sync:sources -- --source=zzz
npm audit
```

当前验证结果：

- 55 项测试通过，覆盖公告修订、同页重排、新旧记录保护、Wiki 限额、跨域密钥保护及 Search 频率、去重、限额和消耗账本
- Next.js standalone 生产构建与 Pages 静态导出通过，生成 80 个 IP 详情
- 五个游戏官方源均执行过真实同步；Wiki 已真实建立 revid 3147 基线并验证第二次 changedRows=0，两次均 firecrawlUsed=false
- Search 本轮仅运行模拟响应，零真实搜索消耗；初始账本为 0，待部署后的定时任务产生首轮数据
- 当前真实入库共 26 条、覆盖 26 个不同 IP，其中 23 条为 Wiki 详细记录；最近一周自动同步已新增世界之外和火影忍者活动
- 扩充 IP 后完整初始化检查 34 行、补全 24 行；三角洲（中国台湾）、无畏契约、终末地均已实际入库，最终 pendingRows 为空
- 模型 tags 超过 8 个时安全截断；完整输入失败时用纯文本 20000 字以内降级重试，终末地和天官赐福均通过该路径完成
- 所有有开始日期但无结束日期的记录统一默认一个月截止，不再长期占用“正在进行”
- 绝区零 KFC 已用肯德基官方套餐规则修正为 2026-07-24 上市和售完即止，不再只展示 PV 标题
- 崩铁茶百道与绝区零 KFC 分别默认于 2026-05-25、2026-08-24 截止，页面标注“默认截止”并自动进入历史联动
- 崩铁真实记录保留官方微博原帖和新浪镜像证据，旧静态重复对象已删除
- 静态断言验证 26 条真实记录及首页正常生成；本轮轻量修复只运行本地 fixture，未额外调用付费同步
- 依赖安全扫描为 0 漏洞，本轮未新增第三方依赖

服务器部署：

```bash
docker compose up --build -d
```

访问 `http://服务器IP:3000`，无需域名。当前开发机没有 Docker，因此 Dockerfile 尚未实际构建验证。

### GitHub Pages 模式

- 默认站点：`https://reyotsed.github.io/acg-collab-radar/`
- `GITHUB_PAGES=true` 时使用 `output: export`、`/acg-collab-radar` base path 和尾部斜杠
- `scripts/build-pages.mjs` 构建期间暂时移出 `src/app/api`、`src/app/ingest`，结束后恢复
- Next.js 16 将本次静态导出直接写入 `NEXT_DIST_DIR`，默认产物目录为 `out`
- 活动状态按构建时间计算，每天两次重建可刷新状态
- Actions 定时或手动触发时先同步，再构建，构建成功后提交 JSON 到 `main` 并部署；Search 在同一任务内按 20 小时状态间隔限频，不新增 Workflow
- 普通代码推送只构建部署，不执行模型同步
- Pages 上传与部署分别使用 `actions/upload-pages-artifact@v5`、`actions/deploy-pages@v5`，artifact 名称显式固定为 `github-pages`，上传保留隐藏文件
- 同步和部署保留在同一 Workflow，但拆为 `sync-build` 与 `deploy` 两个顺序 Job；使用 `GITHUB_TOKEN` 推送的数据提交不会再触发另一个 push 工作流
- 后续迁移服务器时复用同一同步核心和 JSON 数据，静态产物可直接交给 Nginx

## 9. 后续开发事项

优先级从高到低：

1. 将“找到第一条即停止”的测试模式改为处理本轮全部新联动，或循环至无新联动
2. 增加单实例定时调度、任务锁、执行日志和连续失败告警
3. 每周额外回填扫描前几页，降低列表重排造成的漏抓风险
4. 用更多真实公告建立解析标准答案集，评估日期与品牌准确率
5. 接入更多国内 IP 官方源和品牌官方源，复用 `SourceConnector` 思路
6. 数据量增长后，将 JSON 持久化迁移到 PostgreSQL

## 10. 变更记录

### 2026-11-04：初始交互 Demo

- 建立 Next.js 项目、IP 热度榜、搜索筛选和 IP 详情页
- 添加静态演示快照与公开来源链接
- 通过 8 项初始测试和生产构建

### 2026-11-05：真实公告解析链路

- 找到原神官网公开内容 API，避免动态页面“数据加载中”问题
- 接入 Firecrawl 通用 Provider、DeepSeek 多模态和长图切块
- 实现原神 × 肯德基公告解析、人工编辑、确认入库和 IP 历史展示
- 增加生产管理令牌、SSRF 防护、图片大小限制和 JSON 去重

### 2026-11-05：原神官方源增量同步

- 实现 `getContentList` 新 ID 检测、分页扫描、关键词预筛选和语义复核
- 首次同步入库原神 × 美团 / 大众点评
- 第二次同步验证不重复调用模型、不重复入库
- 新增 `genshin-source.json` 和 6 项关键词测试，总测试数达到 14

### 2026-11-05：公开页面精简

- 首页改为国内联动单时间线，不再展示日本记录
- 移除热度、搜索、分类筛选和地区筛选
- IP 详情同步改为单时间线并只保留中国大陆记录，移除侧栏、订阅、分享及复杂筛选
- 当前优先、即将开始其次、已结束最后，各组按消息时间倒序
- 新增共享 `CollabTimeline` 组件，保留解析工作台作为后台工具
- 新建本文档，后续修改需继续追加记录

### 2026-11-05：GitHub Pages 与 Actions 自动发布

- 增加 Pages 静态导出、仓库子路径和 17 个 IP 详情的预生成
- 公开构建排除本地工作台和 API，本地完整 standalone 模式继续保留
- 抽取 `npm run sync:genshin` 独立同步命令，供本地与 Actions 复用
- 新增每天两次及手动触发的同步、主分支数据提交和 Pages 部署工作流
- 活动状态改为按正常构建时间计算，测试继续使用固定参考时间
- 验证 Pages 静态构建、完整 standalone 构建、静态产物、TypeScript 和 14 项测试
- 真实 Actions 联网同步尚待仓库 Secret 配置后验证；GitHub 调度不保证精确时间

### 2026-11-05：用户向 README 与自定义域名确认

- README 顶部增加实际可访问的网站、原神档案、问题反馈和部署状态入口
- 按用户视角重组功能、数据来源、路线图、参与方式和本地运行说明，技术细节保留在本文档
- 根据 GitHub 官方文档确认：Actions 发布模式不要求 `CNAME` 文件， apex 域名需要仓库设置与 DNS A/ALIAS/ANAME 记录
- `acg-collab-radar.com` 当前未查到 DNS A、NS 或 www CNAME 记录，但这不能证明域名可注册
- 域名所有权和 DNS 尚未确认，因此不切换 base path，不影响现有 Pages 站点

### 2026-11-05：工作区整理与公开页面重设计

- 将 `app`、`components`、`lib` 统一迁移到 `src`，开发文档迁移到 `docs`，同步修正别名、测试和构建脚本
- 删除确认无引用的 `ip-poster.tsx` 以及旧榜单、搜索、筛选和海报样式，保留两个公开 IP 查询 API 与完整采集工作台
- 清理约 780MB 可再生 Next/Pages 构建产物和 TypeScript 缓存，不删除数据 JSON、环境配置或依赖目录
- 首页改为雷达概览与 editorial 风格时间线，卡片增加日期轨道、摘要和更明确的状态层级
- IP 详情改为使用 IP 色彩的档案头图，导航和页脚增加开源仓库及信息纠错入口
- 修正取消活动状态文案和 IP 详情页时间线链接，完成 390px 移动端检查，无横向溢出
- 验证完整 standalone 构建、Pages 静态构建、14 项测试、独立同步 CLI、桌面与移动浏览器渲染

### 2026-11-05：五个游戏官方来源

- 根据用户要求移除首页 `SIGNAL ARCHIVE` 面板及全部关联样式，保留单列首屏
- 通过真实浏览器网络请求确认崩铁、崩三、绝区零与原神共用米哈游 `content_v2_user` 体系，记录已验证 app 和频道参数
- 验证明日方舟 `/api/news` 三分类公开接口；旧米游社 `getNewsList` 已返回 404，不予采用
- 新增统一 `OfficialSourceDefinition`、米哈游与明日方舟连接器、注册表和按来源独立状态目录
- 同步核心支持品牌候选词、单源失败隔离、日期不足跳过、视频海报提取和统一官方 HTML 解析
- 新增崩三、绝区零、明日方舟 IP 档案，全部来源同步 API/CLI 与工作台报告
- Actions 改为 `npm run sync:sources`，数据提交覆盖 `data/`；原神旧 API 和 CLI 保留兼容
- 新增 11 项来源与 HTML 测试，总计 25 项；完整构建、Pages 构建和五个真实列表/详情样例通过

### 2026-11-05：五来源真实同步验证与日期待定

- 用户指出 API 可读不等于链路可靠，核查发现五来源任务当时尚未执行，远程真实数据只有原神
- 实际执行逐来源同步，修复官方日期与门店空值兜底、非餐饮结果统一拒绝、模型无效 JSON 与空响应重试
- 移除不安全的整页提前停止，确保失败候选所在页可在下一轮重试；旧“缺少开始日期”忽略项会自动重试
- 新增 `announced` 状态和可空 `startDate`，真实但无活动日期的官方公告不再被丢弃或猜测日期
- 静态演示记录明确显示“演示快照”；卡片最多展示两条官方/镜像证据
- 新增真实入库：绝区零 × KFC、明日方舟 × 肯德基、崩三 × 肯德基宅急送、崩铁 × 茶百道
- 崩铁使用官方微博原帖与新浪镜像证据；崩三使用米哈游崩坏3项目组在小米游戏中心的原文
- 删除旧崩铁茶百道静态重复对象；26 项测试、完整构建、Pages 构建和五 IP 静态断言通过

### 2026-11-06：售完即止与库存状态修正

- 用户指出绝区零解析不准、崩铁茶百道不应长期进行中，核查发现 PV 缺少完整套餐规则且无结束日期不等于 ongoing
- 绝区零改用肯德基官方套餐情报，修正为 2026-07-24 上市、全国及主题门店、限量套餐与售完即止，并补充官方微博、官方公众号和官网 PV 证据
- 崩铁茶百道补充限量周边与领完即止规则，不再使用静态 Demo 结束日期
- 新增 `endRule=while_supplies_last`；售完即止活动没有官方结束日期时，从开始日期起默认一个月截止并标注“默认截止”
- 模型提示增加售完即止识别，明确不能凭限量推断已经售罄；持久化空规则统一为 `undefined`
- 新增默认截止与到期归档回归测试，共 28 项；完整构建、Pages 构建及两条默认截止静态断言通过

### 2026-11-06：最新联动边界与历史回填修正

- 用户指出页面混入多年以前的记录；定位为已处理公告被跳过后继续向历史翻页，且缺少时间下限
- 遇到内容未变化的最新 `done` 联动立即停止，不再越过它导入更早活动
- 公告发布时间或活动开始时间超过 365 天时停止或拒绝，每个 IP 仅保留最新一条官方源导入记录
- 来源 URL 任一匹配即视为重复，避免同一公告在人工修正记录与自动记录之间重复出现
- 删除 2024 原神、2019 明日方舟、2018 崩三记录及旧原神悬空状态，仅保留原神、崩铁、绝区零三条 2026 年真实记录；同时删除两条 2023 年静态演示卡片
- 新增 5 项同步与保留规则测试，共 33 项；验证完整构建、Pages 构建和静态数据边界

### 2026-11-06：可视化架构与流程文档

- 新增 `docs/architecture.html`，以 11 个章节展示系统总览、两种运行形态、五源连接、同步边界、模型解析、数据状态、Actions 发布、本地 API、测试、演进边界和更新协议
- 文档为无构建依赖的自包含 HTML，支持桌面、移动端、内部导航与打印；Actions 和 main 最近提交徽章通过外部图片实时刷新
- 架构内容不宣称自动实时生成，要求信息源、同步、数据、API 或部署变化时与代码同提交更新对应章节
- README 增加可视化文档入口，本文档顶部增加持续维护约束
- 验证 HTML 解析、11 个章节、内部锚点、桌面与 390px 移动端无横向溢出及导航跳转

### 2026-11-06：Wiki 修订增量与流程图简化

- 用户反馈原架构 HTML 过于正式，改为网页访问、静态发布、官方源、Wiki 增量、Firecrawl 边界和数据存储六张流程图；官方源图下提供五个游戏的官网入口、真实列表 API、已验证详情示例，Wiki 图提供原页面与修订 API 链接
- 验证 ChineseFoodWiki 是 MediaWiki，`Drink_IP_Collab_Timeline` 当前 `pageid=852`、`revid=3147`，可直接读取 wikitext，不需要 Firecrawl
- 新增 Wiki 修订与行哈希同步、首次基线不导入、变更行 DeepSeek 解析、稳定行 ID 更新、原始来源保留和失败游标重试
- Wiki 仅作饮品补充源；非大陆、未收录 IP、缺日期和不晚于当前记录的行会跳过，不替代五个游戏官方源
- 统一 CLI 和本地 API 调度，工作台展示 Wiki 修订、变更行、入库、跳过与失败结果
- 核清 Firecrawl：五个官方源和 Wiki 均不使用；只有本地工作台解析未接入的普通网页且配置 Key 时才优先调用。代码无法判断账单中历史消耗来自哪个具体项目或请求
- 真实建立 revid 3147、34 行哈希基线，第二次 changedRows=0，两次 firecrawlUsed=false；未改变三条现有活动
- 修复表格结束符导致同一行位置变化时哈希不稳定的问题；新增 7 项测试，共 40 项

### 2026-11-06：Wiki Sources 详情补全与手动更新

- 用户要求实际查看一次 Wiki 更新效果，并建议通过 Sources 原始网页补全简单列表缺少的详情
- Wiki 继续用 revid + 行哈希发现变化；有效候选先按 IP 别名预筛选，再最多抓取两个 Sources，合并正文和图片后交给 DeepSeek，Firecrawl 不直接替代统一结构化解析
- 新增 `--manual --limit=N` 限量补跑，支持 revid 不变时选择最近行；未知 IP 在 Firecrawl 和模型调用前跳过
- `RawAnnouncement.firecrawlAttempted` 记录成功或失败回退前是否实际发起请求，Wiki 报告增加 `manual / enrichedRows / firecrawlUsed`
- 真实手动检查最近 14 行：5 行来源补全，新增吉伊卡哇、王者荣耀、初音未来、天官赐福 4 条，10 行跳过，0 错误，`firecrawlUsed=true`
- 删除与真实王者荣耀瑞幸活动重复的静态演示记录；当前共七条真实导入记录
- 新增手动补跑测试，共 41 项；流程图和 Firecrawl 说明同步改为“无修订变化为 0，变更行 Sources 按需调用”

### 2026-11-06：完整 Wiki 初始化与统一默认截止

- 用户指出首次初始化应尽量补全，改为手动默认全部行、全部 Sources；自动增量仍只处理变更行且最多两个 Sources
- 增加 `limit=all / sourceLimit=all` 与可覆盖参数，全部来源正文分来源限长后合并，避免模型输入过大
- 所有有开始日期但无结束日期的活动统一默认一个月截止，不再只限 while_supplies_last
- 真实完整检查 34 行、补全 9 行；新增大耳朵图图并更新已有 Wiki 记录，删除其静态重复项
- 修复短别名误匹配：删除观园吉 × 东方 Project 错误记录；明确排除明日方舟：终末地独立 IP
- 两个 DeepSeek 空响应行通过 pendingRows 重试，天官赐福补全成功，终末地跳过，最终 pendingRows 为空
- 最终五条 Wiki 详细记录、全站八条真实记录；新增误匹配与重试测试，共 42 项

### 2026-11-06：IP 注册表扩充与最长别名匹配

- 应用户要求新增三角洲行动、无畏契约、明日方舟：终末地，并扩充 Wiki 已出现及国内热门游戏、国创、角色 IP，从 20 个增加到 80 个
- 新增 `popularIp` 注册辅助函数，统一维护中文名、英文名、别名、类型和档案页配色
- Wiki 匹配从“首个命中”改为“全部候选中最长有效别名”，终末地不再被明日方舟抢占；三角洲、瓦罗兰特等简称可识别，过短歧义别名仍不单独匹配
- 地区类型新增中国台湾、中国香港、中国澳门，模型提示、Zod、人工工作台、首页和 IP 详情同步支持；仅明确海外地区跳过
- 参考网上信息选择扩充对象：[无畏契约官网](https://val.qq.com/main.html)、[恋与深空餐饮联名报道](https://news.qq.com/rain/a/20260625A032CW00)、[国产动画商业化盘点](https://view.inews.qq.com/a/20260129A07PY000)、[二次元手游市场参考](https://news.yxrb.net/mobile/index.php?m=mobile&c=index&a=show&catid=6&id=6446)
- 新增三角洲简称与台湾、终末地独立匹配测试，共 43 项；完整构建和 Pages 的 80 个 IP 档案页生成通过
- 本轮只扩注册表和匹配规则，未再次执行全量初始化，避免重复消耗 Firecrawl；后续手动初始化会使用新规则

### 2026-11-06：80 IP 完整初始化与失败降级

- 用户确认重新初始化，使用 80 个 IP、最长别名和台港澳规则完整检查 Wiki 34 行，24 行完成 Sources 补全
- 新增三角洲行动（中国台湾）、无畏契约、终末地、保卫萝卜、蒙奇奇、恋与深空、时光代理人、仙逆等记录；最终 21 条 Wiki 记录、全站 24 条且 IP 不重复
- 三角洲首次因 tags 超 8 被 Schema 拒绝，现统一截断 tags/evidenceQuotes 后成功入库，并保留明确活动结束日期 2026-11-30
- 终末地和天官赐福多次空响应后，使用纯文本 20000 字以内降级重试成功；pendingRows 最终清空
- 旧王者荣耀活动在 Sources 前预跳过，避免重复消耗；每个 IP 仍只保留最新一条
- 43 项测试、TypeScript 与完整构建通过；Pages 生成 80 个 IP 档案和 24 条真实记录

### 2026-11-13：轻量同步可靠性修复

- 用户要求在链路总体稳定的前提下轻量修复，不引入数据库、新监控服务、额外依赖或 Workflow 拆分
- 官方公告内容变化会更新原记录并合并来源；遇到已同步公告仍检查完整当前页，避免同页重排漏抓
- 新候选按活动日期与现有记录比较，较旧官方活动不能删除较新的 Wiki 活动
- Wiki 自动增量恢复默认每轮最新 5 行、每行最多两个 Sources，超出部分进入 pendingRows 下轮继续，游标不提前推进
- CLI 输出统一 healthy 状态；Actions 先发布成功数据，最后将存在官方源或 Wiki 行错误的运行标红
- 跨域重定向移除 Authorization；同源重定向和其他请求头保持不变
- 新增 6 项回归测试，共 49 项；TypeScript、完整构建、Pages 构建和 26 条真实记录静态断言通过，未调用真实付费同步
- 跨页极端重排抽查、DNS 连接固定、standalone 跨进程锁等较重加固暂不纳入本轮

### 2026-11-13：Firecrawl Search 每日补漏试运行

- 用户希望扩充可靠信息源，先低量试用定时 Search 观察数天消耗，不启用 Agent 或新增服务器
- 新增 `web-discovery`：三组最近 7 天查询、20 小时频率限制、URL 规范化与签名去重、联动 / 餐饮 / IP 预筛选和每日 5 页上限
- 新页面复用现有 Firecrawl 抓取、DeepSeek Schema、最近一年和最新记录保护；搜索本身不直接发布内容
- 新增零消耗账本 `data/sources/web-discovery.json`，保存 seen、pending、最近 30 轮和累计预估额度；查询按 2、抓取按 1 额度估算
- 统一 CLI、同步 API、健康检查和本地工作台展示；单源 CLI 可强制搜索，常规任务不满足间隔时返回 not-due
- 新增 6 项模拟回归，共 55 项；TypeScript、完整构建和 Pages 构建通过，未执行真实 Search，26 条真实记录不变

### 2026-11-19：同步失败诊断与 Search 启用状态

- 用户反馈近期出现失败；Actions #35（11 月 17 日）和 #37（11 月 18 日）均在最后的同步健康检查标红，测试、构建、数据提交和 Pages 部署均成功，#38 已恢复
- Wiki 无新增 pendingRows、Search 账本保持 0；失败来自至少一个游戏官方源的临时错误，公开摘要不能确认具体来源，未将其误归为 Pages 或 Search 故障
- Search 自部署后未实际执行；结合零账本和代码路径，定位为 Actions 未提供有效 `FIRECRAWL_API_KEY`，需要仓库所有者配置同名 secret
- 同步 CLI 新增 `GITHUB_STEP_SUMMARY`：逐条列出官方源、Wiki、Search 的具体错误，并展示 Search 消耗或 disabled 原因；最终失败提示直接指向本页摘要
- 55 项测试、TypeScript 和无密钥 CLI 摘要验证通过；未执行真实搜索，26 条真实记录及零消耗账本不变

### 2026-11-25：Pages artifact 连续部署失败

- #48 为官方源同步健康检查失败但部署成功；#49、#50、#51 及 v5 验证运行 #52 均在 deploy-pages 获取 artifact metadata 时失败，且页面同时显示 github-pages 产物已生成
- 连续错误不再仅按偶发抖动重跑；Search 自身无错误，Wiki 无 pendingRows，当前线上 HTTP 200
- 上传与部署已升级到当前官方 v5，显式设置同名 github-pages artifact 并保留隐藏文件；#52 证明单独升级不足以解决
- 改为 `sync-build → deploy` 两个 Job：上传 Job 完整结束后才部署，健康输出通过 needs 传递，部署可单独重试，不引入第三方重试 Action
- 本次拆分仍需推送后的真实 Workflow 验证，不能提前宣称已恢复

### 2026-12-01：同步错误改为日志摘要

- 用户反馈 GitHub 失败邮件难以阅读，且 #57、#59、#60、#61 多为来源错误后由健康检查主动标红，并非 Pages 部署故障
- 信息源错误继续使用 `healthy=false` 传递并写入 `GITHUB_STEP_SUMMARY`，但 deploy 的最后一步改为 `::warning`，不再 `exit 1`
- 每次定时运行仍记录具体来源、错误和 Search 消耗，其他成功数据照常发布；不新增邮件服务或外部监控系统
- 测试、构建、artifact 上传和 Pages 部署失败仍保留真实失败与邮件告警

## 变更记录维护规则

每次修改追加：日期、背景、修改内容、验证结果、遗留问题。涉及数据结构、同步算法、环境变量或部署方式时，必须同步更新对应章节。
