# 配置技能入口

保留项目实际使用的字段。以下示例提供展示信息，并允许按任务自动选用技能。

```yaml
interface:
  display_name: "会议行动项"
  short_description: "根据会议记录区分已确认的行动项、负责人和仍待确认的问题"
  default_prompt: "请用 $meeting-actions 整理这份会议记录。"
policy:
  allow_implicit_invocation: true
```

- `interface` 中的名称和简介供用户浏览。简介控制在 25 至 64 个字符。默认请求用一句话说明任务，写出实际的 `$技能名`。
- 如需品牌样式，`brand_color` 使用十六进制颜色，`icon_small` 和 `icon_large` 使用技能目录内的相对资源路径。写完核对文件是否随包分发。
- 仅接受显式调用时，将 `policy.allow_implicit_invocation` 设为 `false`。默认允许自动选用。
- 需要 MCP 工具时，在 `dependencies.tools` 中填入实际配置的 `type`、`value`、`description`、`transport` 与 `url`。其中 `type` 取 `"mcp"`，`value` 填工具标识。只在确认需要连接时声明依赖。
- 键名不加引号，字符串值用双引号，布尔值按 YAML 布尔类型填写。
