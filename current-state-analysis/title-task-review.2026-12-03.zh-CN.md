# 栏目标题、保存提示与任务返回入口核对

status: partial  
owner: qa  
scope: 固定前端提交 165fd5b，本地临时合并版 57dca79，独立 Chrome、本地合成数据库。  
changed: 文档报告及 11 张截图。前端只读核对。  
evidence: 应用 rebuild/schools 先合并 8aa61a5 得 ba62dc6，再合并 b586e64 得 3eac426。文档 main 合并 bbe1618 得 fedf141。三笔均已推送。独立 QA 复核冲突原文与浏览器结果。  
not_run: R2 后端、扫描队列、AGENTS.md 例外条款及对应测试因本票停止条件未实施。未登录 Founder 或连接 Cloudflare。  
risks_or_stop_conditions: 文档分支的文件对象区域约束仍须统一；一次集成测试出现额外的间歇失败。

## 文档固定提交 2f38c69

共享入口适配器合约、共享业务流程、安全控制模式表和两张生产交付票均已补充例外。但文件模块合约 system-design/10-module-contracts/70-documents.zh-CN.md:229 仍要求「生产对象固定在香港批准区域」，数据模型 system-design/20-domain-data-models/70-documents.zh-CN.md:136 把必填 object_storage_region 固定为 ap-east-1。两条都直接约束文件内容，与安全控制第 10 节允许 R2 亚太区、不能保证位于香港的决定冲突。运维票 P6-OPS-03（Production AWS 环境、恢复与区域证据）第 19 行列出 R2 后，第 20 行仍无条件要求强制 ap-east-1。按第 0 步跳过文档合并，停止第 2 步。

## 浏览器实测

|直接打开的页面|中文标签|切换语言后直接打开并刷新的英文标签|
|---|---|---|
|学生列表|學生與監護人 · 天星教育|Students and guardians · Tianxing Education|
|案件详情|案件 · 天星教育|Cases · Tianxing Education|
|登录|登入工作台 · 天星教育|Sign in to the workspace · Tianxing Education|
|家长门户访问|案件進度 · 天星教育|Case progress · Tianxing Education|

标签取自浏览器 document.title。登录页没有语言按钮，先从同源门户页切换，再直接打开登录地址并刷新。L1 实际修改一位合成学生姓名，保存后提示「學生資料已儲存。」，停在原页切换语言变为「Student saved.」。验收后通过原表单恢复原值。打开不存在的有效格式任务编号，显示「找不到任務」，点击实际按钮「返回任務清單」后到达任务列表。[截图目录](title-task-review/)

## 测试

前端临时合并版核心 1015 项，1014 通过、0 失败、1 跳过。渲染 20 项全部通过，pnpm typecheck 通过。核心使用 node --conditions=react-server --test --test-concurrency=1，从 unit、architecture、contract、migration 的 *.test.ts 排除两个客户端渲染文件，再用普通 node --test 单跑这两个文件。

合并后的应用主目录按上票常规集成清单串行运行。对照上票的 284 项、271 通过、4 失败、9 跳过，本次额外失败 cold and concurrent document routes reject anonymous requests before any database access。八次匿名请求收到非 JSON 的 404，预期为 JSON 的 401，临时开发服务的路由清单当时无上传入口。同一提交立即单跑该文件 1 项通过。未确认首次失败的原因。其余失败为案件建立、两个学生流程测试及文件扫描环境前置。
本次整组 integration 实测 284 项，270 通过、5 失败、9 跳过。单项重跑结果单独记录。
