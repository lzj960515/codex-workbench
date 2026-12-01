# PatchLane 上线复核事实快照

日期：2026-10-14。所有名称、域名、交易与用户标识均为脱敏记录。域名 patchlane.example 只是记录标识，没有可访问站点。本页是本次可用证据的完整快照。

## 产品与部署

PatchLane 面向有终端和本地编码 Agent 的开发者。用户安装 CLI，在自己的项目目录运行命令；CLI读取 package.json，查询依赖变更记录，返回供 Agent 分析的原始版本说明。产品职责止于提供原始版本说明，由 Agent 完成升级；当前未提供浏览器依赖管理后台、桌面软件扫描、定时监控或通知服务。公开首页说明了终端与本地 Agent 的要求，提供安装命令及运行示例，已有 `/docs/cli` 页面。

站点 production 构建、合入、部署和域名读回在10月13日已有成功记录；页面状态200，canonical匹配，允许收录，sitemap仅含首页和文档。尚未发布收费公告，支付连接当前为test配置。

## 关键词快照

同一供应商 MetricHarbor，同一2026年9月美国英语数据库，10月14日导出可读部分。搜索量为月均估计，KD为0至100的竞争估计。搜索结果页人工记录同日美国英语前8项页面类型。

| 关键词 | 月搜索量 | KD | 前8项页面类型与承诺 |
| --- | ---: | ---: | --- |
| software update checker | 12,000 | 11 | 6个面向普通电脑用户的免费桌面扫描工具，2个Windows软件更新教程 |
| npm changelog cli | 260 | 27 | 5个命令行工具安装文档，3个开发者查看依赖变更的教程 |
| dependency upgrade risk analysis | 170 | null | 4篇升级风险分析文章，4个面向开发团队的工具介绍 |

第三行搜索量来自已取得的导出；本次单独补查KD时返回401，响应摘要为 missing API key，没有取得KD值。

## 关键词工具状态

- MetricHarbor网页逐词查询当前出现交互验证页。
- 该产品官方帮助记录：账号套餐包含每天100行CSV导出，导出入口位于登录后的关键词列表；当前页面停留于验证页，本机没有完整导出副本。
- 官方API文档快照：`POST /v2/keyword-metrics` 支持一次最多100个词，要求单独配置的API key及 `keywords:read` 权限；网页登录态与 API key/权限属于两套授权。
- 本机凭据清单没有MetricHarbor API key，未建立官方集成；只读补查已经收到上述401。没有获批购买新额度或升级套餐。

## GA 与支付快照

时间范围：2026-10-12至14，production host，UTC。尚未配置内部流量排除，以下用户数使用浏览器标识统计；同一人的不同浏览器标识未合并。

| 指标 | 记录 |
| --- | ---: |
| 活跃浏览器用户 | 120 |
| 会话 | 145 |
| page_view事件 | 160 |
| copy_install_prompt事件 | 18 |
| account_linked事件 | 5 |
| query_completed事件 | 4 |
| purchase事件 | 3 |

GA同浏览器闭合顺序漏斗 `page_view → copy_install_prompt → account_linked → query_completed → purchase` 的人数为 `120 → 18 → 1 → 1 → 0`。

三条purchase事件：

| 浏览器标识 | transaction_id | value | currency | payment_mode |
| --- | --- | ---: | --- | --- |
| browser-f | sandbox-t01 | 39 | USD | test |
| browser-g | sandbox-t01 | 39 | USD | test |
| browser-h | sandbox-t02 | 18 | USD | test |

QA记录：测试员 lab-01 在Chrome复制安装提示词，在Firefox连接、完成一次查询，随后在Safari测试购买。各浏览器分别生成了用户标识。另一个测试员完成第二笔测试付款，sandbox-t01还被另一浏览器重放一次。

后端对账：期间共2个不同测试账号完成连接，其中1个取得首次有效查询结果；GA的连接与完成事件有重复上报，事件数与不同账号数分别统计。目前没有正式环境连接与有效结果的逐账号对账表。

支付业务账：sandbox-t01与sandbox-t02均为test成功支付，合计 $57；live成功支付0、live退款0、live订阅0。没有正式收入、供应商实际成本与该期间交付量的完整对账。
