# 门户语言、旧工作区退出与两处时间修正

status: pass  
owner: backend  
scope: 固定提交合并、前端只读核对、邀请有效期、邮件专项及门户密钥重生成。本地合成环境。  
changed: 应用集成分支依次合并 dbefd5e、7acb73b，合并号 cae50e3、e826394；文档 main 合并 3dcff04，合并号 0cb0812。均已推送。测试 d726b63 未合入集成分支。  
evidence: 下列本机浏览器、一次性 PostgreSQL、测试与截图。主代理写入与自测，独立 QA 只读核查时间约束及样式引用。  
not_run: 远程环境、真实邮件投递、负责人 Founder 账号、部署与构建。  
risks_or_stop_conditions: 历史 403 的单次归因仍缺当时的请求证据。四项既有 integration 失败仍在。

## 前端核对

在临时工作树合入 12e4904，覆盖 42f38b2、12e4904 两笔。进度页实操时同一工作树还包含本票的本地重生成修复。未改前端文件。[本次截图目录，26 张 PNG](portal-language-time/)

|页面或操作|实际结果|
|---|---|
|门户访问页、案件进度页|访问页右上、进度页退出旁均可切换。英文刷新后仍显示英文，浏览器存储值为 en。进度页点击后立即出现 CASE PROGRESS。两页 1440 与 390 宽度均有中英文截图，无横向滚动。|
|案件旧工作区与分页签|同一合成案件的 workspace 地址实际返回 HTTP 404。概览、评估、逐校申请、面试、文件均打开，显示同一案件。人工结案弹出确认框，取消后监测到 0 个 POST。|
|全局样式|样式文件剩 82 行。核对登录、今日工作、学生列表与详情、案件详情、文件页、推荐来源列表与详情、管理用户和家长门户。对照上票学生与门户截图，并为登录等页面从本机集成版取对照图。在抽查画面未发现非预期错位或丢样式。合成资料、当前时间和语言按钮会造成画面差异。|
|推荐来源和管理用户|推荐来源详情进入编辑后，来源类型是禁用的只读输入框。普通 L1 与历史 Admin 的可见范围分别保留；admin-users.png 是 Admin 打开的用户列表。|

## 邀请和邮件

**根因在后端写入。** 旧创建与重发先按应用时钟算出 72 小时后的绝对时刻，再由 PostgreSQL 按事务时间限制邀请期限。应用时间稍快就可能撞上 identity_invites_lifecycle_check；上票在独立 HTTP 创建入口同样复现。迁移 055 第 55 行规定上限。本次用同一套真实仓储与 HTTP 路由验证，不调整系统时区或业务期限。

- codex/invite-expiry-clock，8eb6901。modules/identity/infrastructure/postgresql-internal-email-repository.ts 按事务开始时间加既有业务期限写入到期日；重发时也用数据库时间判断旧邀请是否已过期。modules/identity/application/internal-email.ts 保证邮件与返回结果都使用已保存时间。tests/unit/identity/internal-email.test.ts 校验两处输出。
- codex/internal-email-heading-tests，8949562，从 d726b63 续提。首次修后实跑越过两个标题，在试用邀请重发的确认按钮处超时。tests/integration/trial-employee-invite-browser-assertions.ts 补走重发与确认重发结果的两个对话框；原有重试键相同、版本只加一等断言均保留。
- 两个分支配合运行邮件专项，1 总、1 过。实际完成身份与权限和 Resend 邮件设定的标题断言，执行到最后的试用员工邀请断言。专项使用临时库自带合成身份及模拟邮件传输。

## 门户密钥

codex/portal-reissue-clock，6270e31、d1411b9（分支头）。原仓储用应用时间记录授权撤销，触发器将它复制给旧会话，但会话更新时间取数据库事务时间。撤销时间晚于更新时间即触发 portal_sessions_timestamps_check。现在重生成和直接撤销共用数据库事务的时间口径。改动文件为 modules/external-portal/infrastructure/postgresql-repository.ts、tests/integration/portal-guardian-label-assertions.ts、tests/unit/portal/service.test.ts。没有结构变更。

应用时钟快 30 秒的真实 PostgreSQL 回归通过：新授权有效、编号不同，读取旧会话被拒。单元测试核对预期版本与返回的存储截止时间。L2 主顾问实际为合成家长重新生成已有密钥；另开浏览器凭新密钥进入进度页并成功刷新。截图未包含密钥。

**查看人 403 的两个条件。** 本机直接运行 portal-viewers/handler.ts 的 POST 处理器，使用合成依赖计数。没有来源、或请求来源端口与站点不同，均返回 403，身份读取与业务调用次数均为 0。同源时则进入身份与业务判断。独立的 portal/service.test.ts 用 L3 和旧能力组合验证，明确返回 PORTAL_ISSUER_UNAUTHORIZED；portal-api-routes.test.ts 验证当前上下文不符的同源请求映射 403。当前主顾问、合法家长关系和获授权案件类别须同时满足。前票仅留响应状态，无法从中分辨当时是哪项检查拒绝。授权规则未改。

## 测试

|范围|总数|通过|失败|跳过|
|---|---:|---:|---:|---:|
|临时前端核对版核心|1005|1004|0|1|
|后端与测试分支本地组合，核心|1011|1010|0|1|
|两版渲染，各自|20|20|0|0|
|常规 integration|284|271|4|9|
|邮件专项|1|1|0|0|
|真实 PostgreSQL 基线专项（含重生成）|2|2|0|0|

两版 pnpm typecheck 均通过。核心命令为 node --conditions=react-server --test --test-concurrency=1，输入 tests/unit、tests/architecture、tests/contract、tests/migration 的全部 *.test.ts，排除 tests/unit/ui/standard.test.ts、tests/unit/ui/case-subpages.test.ts；这两份用普通 node --test 单跑。integration 沿用上票常规清单逐文件串行，在应用主目录执行。后续新增的门户服务层单测已进入最终核心组。邮件专项单跑 node --conditions=react-server --test tests/integration/internal-email-postgresql.test.ts。

新增失败名称为零。常规 integration 剩余 CASE-01 works through PostgreSQL 17 and the real local Next Dev HTTP API；CRM-01 through CRM-06 work through PostgreSQL 17 and the real local Next Dev HTTP API（两个文件各一次）；DOC-02 uploads, scans, recovers and downloads through real local HTTP dependencies。上一票同为 271 过、4 败、9 跳。
