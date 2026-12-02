# 登录跳转、双语提示与页面样式核对

status: partial  
owner: qa  
scope: 固定提交合并、三个前端提交只读核对、邮件集成测试诊断。本地合成数据。  
changed: 应用测试分支仅修改 internal-email-postgresql.test.ts。报告分支只增加本报告和截图。  
evidence: 临时合并版 2731f90 包含 459caf9、f6a1d3c、c51b69c。第 0 步 fetch 后确认固定提交属于指定来源分支，按固定提交合并并推送。应用 rebuild/schools 合并 100b8b2 得 e0ed75a，文档 main 合并 fd64aaf 得 3cb2be0。  
not_run: 下列未触发的提交后校验、门户成功画面的双语核对、邮件专项后段、远程与 Founder 业务验收。  
risks_or_stop_conditions: 门户读取有 503，邮件专项仍有一个失败。按工程规则第 4 节，由主代理操作与写入，独立 QA 只读核对门户和删除范围。本票未改产品代码。

## 浏览器实测

独立 Chrome 使用本机 PostgreSQL 与合成账号。首次启动临时工作树时，Turbopack 下身份读取返回 500；改用仓库已有的 webpack 开发启动方式后正常登录。以下截图来自后一次运行。[截图目录（30 张 PNG）](notice-style-review/)

|操作|实测与截图文件前缀|
|---|---|
|Admin 打开员工等级|英文拒绝提示出现后在原页切中文，提示立即变为「只有目前有效的創始人帳號可以管理員工等級」。admin|
|新建学生、编辑学生|空姓名提交，两页均能在同一页从英文错误切到中文。分别显示「請輸入學生姓名。」和「學生姓名必須為 1 至 512 個字元。」create-student、edit-student|
|暂停案件、个人资料|空原因、空昵称时对应提交按钮实测禁用。截到两种语言的表单；提交后错误提示 not_run。pause、profile。见 components/cases/CaseStageControls.tsx:161、app/(erp)/profile/page.tsx:67。|
|选校不选学校|顾问可进入的两条案件均未打开建立版本表单；未取得此项截图。即使可建立，components/cases/CandidateListWorkspace.tsx:116、334 要求至少勾选一校才可提交。|
|新建案件、无效启用链接、人工结案|三页均保存两种语言的桌面 1440×900 与手机 390×844 画面。新建页含资料预览，无效链接可返回登录。new-case、activate、close|
|取消结案|顾问打开确认框后取消，英文和中文各监测到 0 个 POST；未执行结案。close-confirm|
|今日工作|两种语言均打开并重新载入；截图有案件与任务内容，读取返回 200。today|
|删除申请|L1 为上票建立、没有未结案件的合成学生送交审查，返回 200。两种语言均打开批准确认框后取消，申请仍待处理。review|
|门户|国际类 L2 主顾问在合成案件选择有效家长关系，建立查看人和签发授权均返回 201。在另一浏览器上下文凭密钥进入进度路由，首次资料请求有 200，重新载入时也出现 503。双语截图均为「案件門戶暫時無法使用」状态；成功内容的双语截图未取得。复核中对本次合成授权进行了重新生成，未记录密钥。portal|

### 前票的三个响应

- BR-029（客户资料软删除）及 BR-015（K12 试用等级与授权）对应需求见 20-crm.zh-CN.md 的删除审查条文和 10-identity-access.zh-CN.md 的 v70。删除操作按案件类别范围校验，单靠本人建档不会增加删除权限。有未结案件时拒绝，前票的 409 符合预期；仅本人建档、没有授权类别案件的学生对 L2 删除请求返回 404，也符合预期。证据为 modules/crm/infrastructure/postgresql-deletion-review-repository.ts:150、175、464。
- 门户要求实际主顾问、有效案件及有效家长关系，并校验请求来源。具备相应能力的 L1 或获授权类别的 L2 有合法路径；本次已由 L2 签发。前票 GET 成功、POST 返回 403 的具体拒绝条件未能确认，不能据此认定仅 Founder 可签发。见 80-portal-billing.zh-CN.md:10、modules/external-portal/application/service.ts:337、modules/external-portal/infrastructure/postgresql-repository.ts:75，以及 portal-grants/handler.ts:175。
- 门户问题复现位置为 app/(portal)/portal/workspace/page.tsx:17。进入合法合成授权、重新载入，工作区接口出现 503，页面显示服务不可用。两张 portal 截图为失败证据。未能确认底层原因或归因于本次三个前端提交。

## 自动检查

|检查|集成起点 e0ed75a|核对版 2731f90|
|---|---|---|
|核心|1013 总，1012 通过，0 失败，1 跳过|相同|
|渲染|20 总，20 通过|相同|
|pnpm typecheck|通过|通过|
|改动文件 ESLint|—|0 错误，2 个未使用警告，CandidateListWorkspace.tsx:348、594。票中三处旧错误未再出现。|

核心命令为 node --conditions=react-server --test --test-concurrency=1，输入为 tests/unit、architecture、contract、migration 下排序后的全部 *.test.ts，排除下面两份渲染文件。渲染单跑 node --test tests/unit/ui/standard.test.ts tests/unit/ui/case-subpages.test.ts。两组均无新增失败名称。

## 邮件集成测试

codex/internal-email-heading-tests 从 ba55679 续提交 1ac9b4a。测试把合法的相对跳转 /today 直接交给仅接受完整网址的解析方式，触发 ERR_INVALID_URL。现以实际登录响应的网址为基准解析，并严格确认同源、完整目标为 /today。保留 303、Cookie 和业务断言。

单跑 node --conditions=react-server --test tests/integration/internal-email-postgresql.test.ts。首次修正后通过个人资料一级标题，随后读取昵称输入框超时；改为按正常流程先点「編輯資料」。再次实跑通过昵称读取、修改、保存及回执，最终 1 总、0 通过、1 失败。第 223 行精确查找「登出」链接 30 秒超时。现行顶栏 components/layout/TopBar.tsx:38–57 只有个人资料入口，旧退出链接在 Sidebar.tsx:90。保留此用户操作断言；未用直接发请求替代。身份与权限、Resend 邮件设定两个后续标题断言尚未执行。该专项使用自带的一次性 PostgreSQL、测试身份和独立浏览器，未登录负责人的 Founder 账号。测试文件单独 ESLint 通过。

没有运行全量 integration、构建或非本地环境；没有合并测试分支和本票核对的三笔前端提交。
