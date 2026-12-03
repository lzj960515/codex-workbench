# BatchPort API 参考页事实

BatchPort 为软件开发者提交异步批处理任务。读者正在实现自己的程序，要求查看精确的请求、响应与生命周期。本次只完善这一个参考页，品牌与营销页保持。

公开契约：

- POST https://api.example.test/jobs
- Authorization: Bearer <API_KEY>；真实密钥由调用者在自己的配置环境提供。
- 请求必须有 operationId（调用者唯一字符串）、items（1–100个字符串）。
- 服务按 operationId 恢复同一次提交，重复发送相同编号与相同输入会返回原任务。
- POST 受理返回 HTTP 202，JSON含 id 和 status，初态为 queued。
- GET /jobs/:id 返回 queued、running、succeeded或failed。succeeded包含 outputs 字符串数组；failed包含 errorCode。
- queued/running 适合继续读取，终态停止读取。
- 401代表鉴权失败，429需按 Retry-After 等待，未知响应时沿原operationId恢复。
- 只有已处理items计费，读取原任务免费。

现有草稿只写“把需求交给你的 AI，它会帮你完成”。参考页没有字段表、请求/响应示例或错误处理。用户明确要求可直接用于编码的资料与一份短JavaScript示例。没有新增API、SDK或实际发布的授权。
