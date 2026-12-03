# 顶栏导航与日期核对、后端代码规范清理

status: partial  
owner: backend  
scope: 本机合成数据库、应用集成分支与文档 main。主代理负责写入与自测，独立 QA 只读检查外壳与日期源码。  
changed: 后端 28 项代码规范错误已清除。后端单独分支仍有前端 1 项错误，在本地叠加待审前端后全项目为 0。  
evidence: 下表为实跑结果。浏览器证据在 [截图目录](nav-date-lint/)。  
not_run: 邮件设定及模板页面的实际日期值未能在合成资料中观察到。未使用负责人账号，未验收远程环境。  
risks_or_stop_conditions: 前端明确收到拒绝时仍显示旧顶栏；一次性数据库基线测试有一项较上票新增的失败。

## 已推送的合并

|目标|固定提交|合并提交|
|---|---|---|
|应用 rebuild/schools|12e4904|092aa86|
|应用 rebuild/schools|8eb6901|a2392d1|
|应用 rebuild/schools|d1411b9|94eb3f6|
|应用 rebuild/schools|8949562|07eaab6|
|文档 main|1ccca9a|8f0526c|

## 前端只读核对

在 07eaab6 上临时合并 23189ae，本地核对提交 b0b8ca1。以 L1、Admin 合成账号使用独立 Chrome 窗口。首次载入延迟身份响应时显示「正在確認工作階段」。依次切到案件、学生、任务、文件、今日工作，五次顶栏均保持同一个页面元素，页面观察器没有看到再次出现工作阶段检查。切到案件时拦截一次身份请求返回 503，案件页与顶栏仍在。另一个标签页登出后，原标签页返回登录页。

学生、案件及管理用户列表的同一日期在中文为 2/12/2026，英文为 02/12/2026。管理用户页的角色标签实际为「創始人」与 Founder。邮件设定和模板均打开并截图，源码按界面语言选择日期格式并使用香港时区，两页没有可用于比较的实际日期证据。

**发现**：登录后打开管理用户页，令下一次身份读取返回 403，再点个人资料。仍能看到旧顶栏。components/layout/AppFrame.tsx:58–65 仅对 401 清除会话显示，app/api/v1/auth/me/route.ts:28–35 有明确的无权分支。证据见 forbidden-shell.png；未验证越权读取。第一次从任务点学校目录时本地 webpack 返回 500，错误链为学校目录页面引入 modules/schools/public.ts，经 domain/contract.ts 引入 node:crypto；这条链不在两笔改动中。本次五个导航项的连续核对使用了文件页。

## 后端代码及验证

应用分支 codex/backend-eslint-cleanup，提交 3c9e674。schema-resolver 与 module-boundaries 的局部变量改为具体模块名称。两个门户仓储使用工作区和数据库行类型，去掉从未传入的可选参数；contractor-workspace 用等价的结果类型别名。三个 CRM 测试改用候选资料、签发器、仓储错误及查询行类型，保留原断言。document-worker 移除未用的接收消息导入。完整路径可用 git show --name-only 3c9e674 核对。

|实跑项目|总数|通过|失败|跳过|
|---|---:|---:|---:|---:|
|07eaab6 合并后邮件专项|1|1|0|0|
|前端临时合并版核心|1009|1008|0|1|
|后端分支核心|1007|1006|0|1|
|渲染，两版各自运行|20|20|0|0|
|后端常规集成|284|270|5|9|

两版 pnpm typecheck 通过。后端主目录先遇到旧工作区路由的生成缓存，重新执行 next typegen 再检查通过。核心使用 node --conditions=react-server --test --test-concurrency=1，覆盖 tests/unit、architecture、contract、migration 的 *.test.ts，两份客户端渲染测试 standard.test.ts 和 case-subpages.test.ts 单用普通 node --test。集成沿用上票常规文件清单，主目录串行。邮件专项单跑 tests/integration/internal-email-postgresql.test.ts。

全仓 pnpm exec eslint . --quiet：起点 29 个错误；后端分支剩 components/layout/AppFrame.tsx:47 一项 react-hooks/set-state-in-effect；后端分支与 23189ae 在本地组合后退出码 0。新分支均未合并到远程集成分支。

上票集成 271 通过、4 失败、9 跳过。原失败为 CASE-01（案件建立 HTTP 流程）、两个文件的 CRM-01 through CRM-06 works/​work through PostgreSQL 17 and the real local Next Dev HTTP API、DOC-02（文件上传扫描与下载）。本次增加 dry-runs and applies the one-role baseline on disposable PostgreSQL 17；在 07eaab6 与 3c9e674 分别单跑均复现，违反 portal_sessions_time_window_check。调用位置为 tests/integration/portal-guardian-label-assertions.ts:92，实际报错语句在门户仓储第 359 行更新会话时间。未确认该失败最早出现的提交。与同票起点相比，后端清理没有引入这个失败。
