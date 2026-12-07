# 家长门户签发与登录 · 本机生产模式验收

status = pass，owner = backend。Advisor 在本人负责的合成案件中签发成功，家长在独立浏览器会话用密钥登录，进度页显示「背景資料收集」。所有截图均未显示完整密钥。

|目标|固定提交|合并提交|
|---|---|---|
|应用 rebuild/schools|51e8c32|0183bbf|
|文档 main|835bc9b|1b88d66|

应用调查分支 codex/portal-viewer-403 指向 0183bbf。仅调整临时环境的 HTTPS 入口与服务端地址，无产品代码修改。

## 403 对照

空库安装基线后建立单一组织、批准用 Founder 及业务用 Advisor，安装评估表与任务策略。Advisor 在浏览器创建学生、家长与案件。原入口使用 HTTPS 127.0.0.1:3199，代理转给 3198。建立查看人响应 HTTP 403，响应体 error.code 为 PORTAL_ACCESS_DENIED。[原入口拒绝画面](portal-viewer-403.2026-12-07/denied.png)

原因是请求来源检查。portal-viewers/handler.ts 首先调用 requireTrustedMutationOrigin，portal-grants/handler.ts 第 176 行比较浏览器 Origin 和服务端 request.url 的 origin。Next 构造请求地址时使用监听主机及端口；已安装包 next-url.js 还会将回环 IP 规范成 localhost。端口不同或浏览器使用数字回环地址都可能造成不一致。仅设置 APP_BASE_URL 无法改变此处比较的 request.url。

将浏览器入口、应用地址和 Next 接收请求的主机与端口统一为 https://localhost:3201，保持同一数据库、角色、主顾问及家长关系。创建查看人和签发授权分别返回 201。敏感身份读取失败会返回 401，门户策略或上下文拒绝也可能映射到上述 403；本次统一来源后两项后台检查均通过。

上线时配置唯一公开 HTTPS 地址，使浏览器实际 Origin、应用公开地址及 Next 路由收到的 URL 在协议、主机、有效端口三项上相同。反向代理应按受信任站点配置传递公开请求信息，并在部署环境验证路由实际看到的地址。此次仅验证本机配置。

## 浏览器与测试

|操作|结果|截图|
|---|---|---|
|Advisor 为关联家长建立查看人并签发密钥|通过，两次 POST 均为 201|[签发成功，密钥遮盖](portal-viewer-403.2026-12-07/issued.png)|
|家长用密钥登录|通过，独立会话提交后进入 /portal/workspace|[提交前，输入遮盖](portal-viewer-403.2026-12-07/login.png)|
|家长查看案件|通过，显示案件阶段、更新时间及暂无新进度|[家长进度](portal-viewer-403.2026-12-07/progress.png)|

合并版核心 1062 通过 / 0 失败 / 1 跳过；渲染 20 / 0 / 0；pnpm typecheck 通过。门户浏览器实操 3 / 0 / 0。not_run：文件上传、真实云服务与部署。
