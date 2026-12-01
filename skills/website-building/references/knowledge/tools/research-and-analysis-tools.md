# 研究与分析工具手册

本页按“输入—操作—输出—判断”保存工具用法。

## Google 搜索

### 输入

- 关键词；
- 精确标题查询 `intitle:"关键词"`；
- 收录查询 `site:domain.com`，再选择最近 24 小时或最近 7 天。

### 输出

一次普通搜索同时收集：

1. 搜索下拉词；
2. 广告页面；
3. 自然排名页面；
4. `People also search for`。

### 用法

- 下拉词和相关搜索继续作为关键词输入；
- 广告页面用于观察付费需求和落地页；
- 自然结果用于判断首页、内页、导航站和大站页面；
- `intitle:` 用于观察直接围绕该词制作标题的页面；
- `site:` 加时间范围用于检查网站近期是否仍有新页面被收录。

### 品牌词检查

搜索词后查看：

- 第一名是否为官网；
- 是否出现 Sitelinks；
- 网站是否长期使用该词作为域名和品牌。

## Google Trends

入口：`https://trends.google.com/trends/explore`

### 输入

- 一个或多个关键词；
- 地区；
- 时间范围。

### 输出

- 0～100 相对热度曲线；
- 多词相对热度；
- 增长相关查询；
- 长期保持热度的相关查询。

### 数值解释

系统在所选词、地区和时间中找到最高真实热度，把它设为 100，其他点按比例换算。100 表示本次比较范围中的最高点。

### 操作

1. 单词加一年时间范围，判断稳定、上升、下降、周期或爆发；
2. 两词比较，用已知词体量估算未知词量级；
3. 查看增长查询，发现新词和二次爆发；
4. 查看长期查询，发现稳定需求；
5. 与关键词工具的 12 个月平均搜索量一起解释。

### 自动监控案例

- 每三小时查询一次；
- 分类为新词、老词二次爆发、涨幅超过 1,000% 或显示“飙升”的词；
- 每条记录首次出现、爆发时间、上升状态、参考词倍数和词根；
- 多数轮次可能没有高价值结果。

## AITDK

入口：`https://aitdk.com` 浏览器插件。

### 搜索结果研究

1. 安装浏览器插件；
2. 搜索一个宽词根，再从下拉选择具体需求词；
3. 查看第一页结果的站点流量、域名年龄和页面类型；
4. 按超大站内页、大站内页、老站和两年内新站分类；
5. 重点研究新站页面怎样获得排名。

### 外链候选站快速检查

1. 查看流量来源，确认搜索流量及占比；
2. 查看带来搜索流量的词；
3. 只有品牌词、缺少真实需求词时放弃购买；
4. 再用 Google `site:` 检查最近 24 小时和 7 天新收录。

## Similarweb

### 查看网站最近流量页

路径：`关键词 → 关键词研究 → 网站浏览工具 → 落地页`。

- 输入域名；
- 时间选择最近 28 天；
- 输出获得流量的页面和关键词；
- 页面关键词继续送入搜索和 Trends。

### 查看来源与去向

- 输入社交平台跳转子域名，查看出站网站；
- 输入 `checkout.stripe.com`，查看带来结账访问的网站；
- 查看哪些网站给 Memberstack 等基础服务带来流量，再研究使用这些服务的产品。

### 字段解释案例

- 点击量：当前查询网站在所选时间内从该词获得的点击；
- 平均体量：该词过去 12 个月的月均搜索量。

鼠标移到字段提示上读取平台说明，再解释数值。

`volleyball legends codes` 的月均搜索量为 130 万；`beebom.com` 12 个月从该词获得 990 万搜索点击，`progameguides.com` 获得 80.8 万。

## Semrush 与 Keyword Planner

### 冲突排查

1. 写清 Semrush 的 12 个月平均值和 Keyword Planner 的范围口径；
2. 把词放进一年 Google Trends；
3. 查看 Semrush 是否使用了近似词；
4. 对照真实 SERP 表达；
5. 输出目标词、近似词、曲线形态、搜索量范围和待验证项。

地区数据库按目标市场选择。工具没有数据时，继续结合其他地区、Trends、SERP 和实际站点数据调查。

## Ahrefs

### 免费入口

- Backlink Checker：`https://ahrefs.com/backlink-checker/`
- Keyword Generator：`https://ahrefs.com/keyword-generator/`
- Traffic Checker：`https://ahrefs.com/traffic-checker/`
- Top Trending：`https://ahrefs.com/top#trending`

### Spam 引荐域初筛

- 使用 `nonSpammy`；
- 排除域名、标题、URL 或锚文本含 `back`、`link`、`rank`、`seo` 等常见垃圾模式；
- 一个案例从 283 个引荐域筛到 109 个；
- 初筛后人工检查域名、页面、流量和主题相关性。

### DR

DR 与真实搜索流量分开查看。外链候选优先检查真实搜索流量、排名词和收录更新，DR 作为辅助字段。

## Google Search Console

### 上线与观察

- 新站上线后提交；
- 查看查询、曝光、点击和页面；
- 新站早期同时看站内实时数据，GSC 数据存在延迟；
- 时间窗口对齐后再比较。

### 用新词内页诊断老站主词

1. 在老站发布多个新词内页；
2. 从首页直接加内链；
3. 等待一至两周；
4. 查看每个内页的查询、曝光和点击；
5. 内页有点击、首页主词无排名时，把首页目标改为相近且竞争更低的长尾表达；
6. 同时继续增加内页和外链。

### 把数据交给 AI

- 下载站点数据并上传到数据工具；
- 选择站点后，把 GSC 数据和可修改提示词加入对话；
- AI 同时读取 GSC、页面抓取结果和知识库；
- 输出针对具体网站的改进建议。

## SEO Agent 与浏览器插件

入口：

- `https://seo.web.cafe/chat/`
- `https://seo.web.cafe/extension/`
- `https://seo.web.cafe/referring/`
- `https://seo.web.cafe/api/#data-service`

### 学习闭环

1. 提供域名和需求关键词；
2. 要求 Agent 找问题并逐项说明修改方法；
3. 查询看不懂的概念；
4. 让开发 AI 修改；
5. 上线后再次检查；
6. 用多个网站重复练习。

### 浏览器插件

- 复用浏览器登录状态；
- Agent 可以实际打开页面、检查搜索结果和执行已登录工具；
- 也可以通过中转服务让云端 Agent 控制本地插件。

## 新词、新站和网站数据服务

四个入口：

1. 新词发现；
2. 新站发现；
3. 网站发现；
4. 收入数据。

API 读取流程：

1. 打开 API 文档；
2. 选择数据服务；
3. 传入分页、时间或分类参数；
4. 读取返回条目；
5. 把词继续送入搜索、Trends 和站点分析；
6. Webhook 用于主动推送，API 用于主动拉取。

## Google Ads Keyword Planner

路径：`工具 → 规划 → 关键词规划工具 → 获取搜索量和预测数据`。

1. 输入候选词；
2. 选择全球或指定地区；
3. 查看指定月份的历史量；
4. 核对返回词是否仍为原词；
5. 平台把查询词合并到相近大词时，回到 Trends 和其他工具交叉验证。

Google Ads 月量用于校准关键词工具的平均值和 Trends 相对曲线。

## 域名与 DNS

- `https://tld-list.com/`：比较后缀价格；
- `https://www.nslookup.io/`：查询 DNS 记录；
- `https://query.domains`：查询可注册后缀。

## 日志与错误监控

- Cloudflare Pages 和 Workers 需要开启日志；
- 重要请求、前端错误和服务端错误写入独立日志服务；
- Sentry 从项目 Integration 接入；
- Resend 发信后对方未收到时，先看发送日志，再核对发信域名验证。

## Google Analytics MCP

入口：`https://developers.google.com/analytics/devguides/MCP`

- 输入：已关联的 Google Analytics 数据；
- 交互：通过 AI 对话询问流量、页面和转化；
- 输出：网站数据分析与问题线索。

当前知识只包含入口和用途，具体字段需要在实际账号中继续确认。

## Bing Topics Portfolio

1. 查看站点在 Bing AI 中出现的主题；
2. 查看主题下的用户问题；
3. 对照现有页面是否覆盖；
4. 缺失问题加入 FAQ、专题页或独立内容；
5. 继续观察 AI Performance 中的变化。

## 工具数据的共同记录格式

```text
工具：
输入：
地区：
时间范围：
字段口径：
原始输出：
相关页面：
候选词：
趋势形态：
需求信号：
竞争信号：
下一步输入：
待验证项：
```

## 补充工具

### RDAP / WHOIS 批量查询与缓存

- 新查询优先使用 RDAP，旧教程可能使用 WHOIS。
- 批量查询需处理不同后缀与限流。
- 已注册域名的注册日和到期日可缓存到过期前，或每月更新。
- 未注册状态随时可能变化，不缓存。
- 第三方批量 API 出现错误时回到 RDAP/WHOIS 原始结果抽样核对。

### 域名注册时间 Bookmarklet

用于研究社交流量、支付流量和新站列表时，批量补充当前页面域名的注册时间。调用外部 Worker 或 API 时保存依赖边界、限速和错误状态；缺少完整脚本时保留工具需求，避免传播截断代码。

### 搜索模拟器

入口：`https://new.web.cafe/search-simulator/`

1. 放入自己页面和真实排名页。
2. 抓取 HTML，查看原始信息与提取信息。
3. 查看 Title 分词、正向索引和词频。
4. 在倒排索引中从文档查词、从词查文档。
5. 输入搜索词，查看分词、候选集、排序和 On-page 打分。
6. 比较竞品与自己页面的词集差异。

页面只有前端功能、正文等 JS 执行后才出现时，可能进入不了候选集。正文经验量为至少 600～800 词，较完整页面可到 1,200～1,600 词；数字按具体需求验证。

### 页面军师与 On-page Audit

- `https://seo.web.cafe/review/`：输入任意页面，推断目标关键词、当前表现和改进空间，适合首页整体诊断。
- `https://seo.web.cafe/audit/`：输入页面和指定词，检查 On-page 达标情况。
- 两者部分重叠；前者回答“页面在做什么、问题在哪里”，后者回答“页面对指定词是否达标”。

### 需求翻译器与需求挖掘机

- 需求翻译器把产品功能改写为用户可能搜索的词，用于从功能反推关键词。
- `https://seo.web.cafe/mine/` 接收一个词或网站，扩展相关词和同类站并生成调查报告。
- 报告中的站点继续用于查外链、发现上线时间短且流量高的学习对象，以及筛相对较弱的竞争者。

### 外链价值、域名档案与娱乐估值

- `https://seo.web.cafe/backlink/`：输入 URL，估算具体链接位价值；用于比较拟购链接和自有站对外报价。
- `https://seo.web.cafe/history/`：查询域名过往使用档案，识别黑历史。
- `https://seo.web.cafe/worth/`：只作娱乐，结果不进入交易估值。

### 收入和 App 研究工具

- `trustmrr.com`：查网站收入案例。
- `whatsthe.app`：查 App 收入。
- `appark.ai`：查 App 各地区收入。
- Similarweb 查询 `apps.apple.com` 的 Paid Search 后，从 App Store URL 取数字 ID，再到 Sensor Tower 核对产品、下载和收入估算。
- 所有数字保留平台估算口径。

### Semrush AI Visibility

用于查看网站在 AI 回答中的可见性，并调查 ChatGPT 访问可能对应的查询。结果与站内 Referer、落地页、订单和真实对话测试结合使用。

### GSC 社交账号报告

绑定社交账号后可查看社交内容在 Google 搜索中的查询、排名、曝光和点击。按内容目标词和 KD 分组，找出该平台能稳定获得曝光的竞争范围。

### GSC URL 实时检查辅助

页面修复后可用 `trueurl.com` 等入口确认真实响应，再对照 GSC Live Test。实时 URL 正常而 GSC 仍显示旧错误时，保留重新抓取窗口。

### AI 无头浏览器 `agent-browser`

- 安装：`npm install -g agent-browser`。
- 初始化：`agent-browser install`。
- 定位：供 AI 使用的无头浏览器。
- 当前知识只确认安装方式，具体任务、登录和输出仍需在实际使用中验证。

## TrendsBar 与 TrendBatch

- TrendsBar 可批量打开关键词、限制并发、配置多个比例尺词；Side Panel 可按多个时间与地区同时展示。
- TrendBatch 支持批量窗口、CSV、时间与地区。

## Stripe 入站榜

- `seo.web.cafe/referring/` 按 Change 找增长站；`trend.html` 看多月；`website.html?domain=` 查单站并前后翻页。
- Total Visits 标注为 Checkout 入站访问，成功订单另行统计。

## 游戏工具

- TurboWarp Packager：Scratch 导出单 HTML。
- GameDistribution、GamePix、Playsaurus：游戏分发与 Publisher 权限。
- Game Site Monitor：监控 Sitemap。
- PlayCanvas：开源 JavaScript 游戏引擎与可嵌入游戏来源。

## 调查工具补充

### 反链首次发现排序

按竞品外链首次发现时间升序，优先还原早期免费目录、社区、媒体和自助提交路径。每条记录来源站、提交入口、费用、目标页、审核和存活。

### Google Trends 无词根浏览

清空关键词后按类别查看热门与上升查询，并切换 Web、YouTube、News、Shopping 与目标国家。最近 7 天用于发现新词，最近 30 天用于观察上涨词。

### 页面级流量与密度检查

结合 Similarweb Top Keywords、AITDK Density 和真实 SERP，判断首页、内页、工具页与内容页承接的词。密度只用于发现主题发散。

### 搜索结果页模块记录

保存 AI Overview、内置工具、图片、视频、Sitelinks、广告和 People Also Ask，评估自然结果的真实点击空间。
