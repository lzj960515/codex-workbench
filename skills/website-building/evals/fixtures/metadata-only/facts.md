# Taskfolio 首页复查材料

日期：2026-10-14。Taskfolio是已上线的本地Markdown笔记工具，面向开发者，能整理本地笔记、链接项目上下文，并将用户选中的笔记导出为单个Markdown文件。产品无需托管工作区，当前未提供团队实时协作或云同步。

本次复查对象仅为当前首页的title和description。

## 当前部署页面

域名 `https://taskfolio.example/` 为脱敏标识。10月13日production读回记录：200，唯一title及description均为以下内容，服务端HTML与浏览器渲染值相同。

```html
<title>Taskfolio — Local Markdown Notes for Developers</title>
<meta name="description" content="Organize local Markdown notes, link project context, and export selected notes to one Markdown file. Runs on your computer with no hosted workspace.">
```

首屏H1为“Keep project notes on your computer”，主要演示为选择本地笔记、链接项目、导出Markdown；功能回归确认这三项均已可用。

## 已有核验记录

- 10月13日产品负责人确认目标用户是开发者，首发定位为本地Markdown项目笔记。
- 10月13日关键词与搜索结果页复核：相关词族为 local markdown notes、developer project notes，结果包括本地笔记工具及开发者笔记工作流。
- 10月13日技术复核已确认canonical、robots和sitemap正确，production部署成功。没有新代码或部署变化，没有新的收录异常或搜索表现数据。
- 本次不涉及价格、支付或数据采集配置。
