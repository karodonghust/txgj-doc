# 任务前端只读核对与文件、选校后端修复

status: partial
owner: backend
scope: 指定合并、Claude 前端只读核对、文件读取与选校冲突后端、测试及本报告。
changed: 已删除学生的案件文件不可业务读取；过期学校固定引用返回冲突；修正 RDS 静态测试归属。前端未改。
evidence: 真实本机合成账号、一次性 PostgreSQL、同组测试与构建、PNG 截图，详见下文。
not_run: 非本地环境、Founder 浏览器、文件真实上传扫描、Claude 对本次后端的独立核对；其他限制见第六节。
risks_or_stop_conditions: Claude 分支英文自动任务区仍有中文，不建议视作本票前端验收通过；DOC-01 后续故障夹具权限问题仍失败；新分支未合并。

## 一、合并与提交

已 fetch 并核实来源最新提交完全匹配，无冲突，用 `git merge --no-ff --no-edit`，均已推送。

| 仓库目标 | 来源 | 合并提交 |
| --- | --- | --- |
| 应用 rebuild/schools | codex/legacy-school-v72，a0421bb | 8a511b793bf79c54764ccdf41aa44122b41542d7 |
| 文档 main | codex/legacy-school-v72-report，6a94363 | 61c489cce89d8a6902677722ad9ce538b7750258 |

后端分支 `codex/task-tail-backend-fixes` 从 8a511b7 出发，提交 `92eb2d2`；文档 `codex/task-tail-backend-report` 从 61c489c 出发。新分支只推送、不合并。Claude 来源 `a1362e2` 已核对；只在 detached 临时工作树与 8a511b7 合成 `bd4d5ce`，不推送该本地合并，不修改 Claude 文件。

## 二、Claude 前端核对

| 项目 | 实际结果 | 证据 |
| --- | --- | --- |
| 登录卡 | 鼠标、1440 下 gap 24px，高 514.34375px（与514.34一致）；错误提示 padding 16px 20px；390可读 | login、login-error 两组截图；浏览器计算样式 |
| 任务列表、手工任务详情 | 中文/英文标题、类型、状态、空状态、请求失败提示即时切换，不刷新；业务标题与描述本身仍为合成中文，不算翻译缺陷 | tasks、task、tasks-empty、tasks-error；错误态仅拦截本机读取请求模拟网络失败 |
| 案件任务区 | 展开后中英文任务标签、负责人、日期、入口切换正常；案件其余旧中文不是本次任务区改动 | case-tasks 四图；案件其他部分仅抽查 |
| 文件授权与撤销表单 | L2 主顾问可展开，输入与提示使用共用样式；中英文切换正常；没有提交撤销成功写入 | task-forms 四图 |
| 人工完成与冲突 | L3 接受本地学校任务，完成说明空时提交禁用；填写说明后完成。L2 撤销表单发送过期版本，真实后端409，输入保留 | task-empty、task-completed、task-revoke-conflict；冲突只改请求版本，不模拟成功响应 |
| 结束家长关系 | L2 经现有新建家长/授权/解除关系流程完成；授权仍在，姓名及关系返回null，卡显示“家長關係已結束或資料不可用”，正文无姓名 | guardian-active、guardian-ended；没有直接改数据库 |
| L1、L3 访问权拒绝 | L1 无管理权限提示，L3 外壳拒绝，不显示家长姓名；各能打开自己有权读取的任务 | l1/l3-access 与 task 截图 |
| 回归抽查 | 今日工作、案件详情可打开；任务与表单桌面/390未发现页面横向滚动、遮挡或重叠 | today-1440、case-zh-1440 及任务双宽度截图 |

### 发现的问题（不代改）

1. **英文自动任务区仍为中文，阻止本项通过。** `components/tasks/AutomaticTaskTransitionControls.tsx:298–320`（本地合并版与集成版该文件相同）：卡标题“處理自動任務”、说明、操作选项及按钮固定中文；完成记录表单同样有中文。复现：L2 国际账号 → 任务 → Prepare and submit school application → 展开处理自动任务 → 切英文。见 `automatic-task-en-1440.png`、`automatic-task-en-390.png`。这是本次要求“任务详情英文无中文”未覆盖到的现存子组件，不宣称是 Claude 新引入。
2. **任务文件传输子组件仍有固定中文（源码确认，实际上传/下载态 not_run）。** `components/tasks/TaskDocumentTransferControls.tsx:98–105` 的上传、下载、放弃上传及提示未翻译；由 `TaskDocumentLinks.tsx:69` 调用。复现条件为已有授权文件且允许上传/下载；本机当前任务无授权文件，没有为此编造上传成功或下载截图。文件授权表单本身已通过，不能据此推断传输子组件也通过。
3. 仅既有 eslint 错误：`tests/unit/ui/standard.test.ts:146` react/no-children-prop，票据已注明来自4b4c8bb；没有新增 eslint 错误。

起初临时工作树在 /tmp 出现 auth/me 500，移动到普通目录并清除旧构建缓存后200；移动后未清缓存时还出现 Next.js package not found。无源码修改，集成版同库身份读取200。记录为本地运行问题，不作为产品回归；失败截图已被最终真实页面截图替换。一次并行同账号登录使冲突验收先得到401，随后串行重做得到409；不把401写成版本冲突。

## 三、后端实施与现行行为

依据 BR-029（客户资料软删除）“deleted 记录在 Release 1 中完全不可供业务查看”，以及 BR-033（候选学校名单确认）的固定引用保护；不修改审批、权限定义或数据库。

| 修改 | 结果与依据位置 |
| --- | --- |
| 已删学生文件 | `postgresql-workspace-repository.ts:207,264` 的案件与全站列表均过滤已删学生；`trial-document-scope.ts:24` 在试用等级权限计算前拒绝已删学生；`postgresql-transfer-repository.ts:428` 旧角色下载同样过滤；`postgresql-task-link-repository.ts:98` 防止从任务文件元资料绕读 |
| 下载令牌 | 原有下载意图与实际消费都会重新查询上述范围；真实一次性库验证L1、L2、L3列表/详情/任务文件均不返回，下载意图拒绝、旧令牌消费拒绝且实际交付回调未增加；不声称真实文件字节上传/扫描已验证 |
| 过期选校 | `postgresql-candidate-list-repository.ts:205` 只映射 SQLSTATE23514 且约束名 `cases_candidate_list_items_pin_check` 为现有领域冲突；其他数据库错误不冒充冲突。数据库固定引用检查原样保留，事务回滚后返回409 |
| 静态基础设施测试 | `staging-db.test.ts:42` 精确核对 rds 模块 application_postgresql 出站规则：应用安全组→数据库安全组，TCP5432；不照抄实际清单、不改infra、不运行Terraform |

供 Claude 接入的过期选校响应沿用已有合同，不新增字段：

```json
{"api_version":"v1","error":{"code":"CONFLICT","message":"The request conflicts with the current resource state.","request_id":"<本次请求号>","retryable":false,"details":{}}}
```

HTTP409。`route-support.ts:89` 已有映射无需改接口。一次性 PostgreSQL+真实HTTP新增错误摘要场景返回409，名单/条目/目标/审计/outbox计数与请求前相同；原成功路径仍通过。

DOC-01（案件文件元资料）原严格删除后404断言保留且已通过；新增详情404与全站不含该文件的断言通过。但整个用例接下来在 `fault_rollback` 建立测试故障函数时遇到42501（权限不足），因此整项仍失败。本票不改权限、不跳过故障回滚断言；只输出脱敏SQLSTATE定位原因。不得把它算成整项修好。

## 四、两项只查不改

### 旧案件选项接口

`modules/cases/client.ts:194` 仍定义 listCaseWorkspaceOptions，`components/cases/CaseCreateForm.tsx:57` 仍调用；全仓源码引用扫描未找到任何现行页面导入该旧表单。现行 `app/(erp)/cases/new/page.tsx` 使用 CaseIntakeWorkspace，走 intake-options。因此“残留客户端调用代码存在”已核实，“现行用户入口会调用旧options”未找到证据。旧接口及残留组件不改，CASE-01（案件建立HTTP流程）仍失败在此。

### 外部协作人员旧任务页

- `app/(erp)/contractor/tasks/[taskId]/page.tsx:1` 仍渲染 F3TaskWorkspace；`components/layout/workspace-navigation.ts:49` 对该前缀未匹配额外能力，AppFrame仍要求有效内部账号。可通过直达地址尝试打开，导航与现行任务链接指向 `/tasks`，未找到进入旧路径的站内链接。不能把页面外壳可打开等同于有任务资料权限。
- **当前旧页取数入口已断开**：`components/tasks/f3-client.ts:12` 请求 `/api/v1/contractor/tasks/{id}/workspace`，仓库只有不带 `/workspace` 的 `app/api/v1/contractor/tasks/[taskId]/route.ts`。即便改到存在的接口，其返回 task_id/title 等投影，没有旧解码器要求的 id/task_type/allowed_actions。故不能声称当前旧页面已成功保存固定文字；本票未绕过读取人为启用按钮。
- 存在的 Contractor 读取服务在 `modules/tasks/application/contractor-workspace.ts:71` 只允许历史 contractor，仓储还校验当前指派；L1/L2/L3不因此得到该旧接口权限。
- **固定文字的服务端风险成立于源码**：`F3TaskWorkspace.tsx:20` 构造“未提供”“已完成支援”；`f3-client.ts:15–20` 发到 p3-transitions；该路由:70–76只检查完成记录结构；`p3-postgresql-repository.ts:243,253–260,358–361` 检查日期有效及两段非空，然后原样写 completion_record_json。满足已接受、当前受派人、授权和版本等前提时，这两段固定文字能满足该校验。此项为源码推断，未用负责人数据库提交虚假完成记录。
- 现行 `/tasks/[taskId]` 已用 TaskDetailView → AutomaticTaskTransitionControls，后者:233–244、377–390要求填写真实完成时间、面试方式与辅导说明，再走同一完成接口，覆盖同类功能。BR-036（面试辅助 Task）与 BR-037（Task 通用规则）要求真实完成记录；修复旧页还是下线由负责人另票决定。本票前端与完成规则均未改。

## 五、同组测试对照

起点8a511b7，后端92eb2d2，Claude本地组合bd4d5ce。integration两次均在应用主目录执行，数据库用一次性PostgreSQL，不把负责人库当测试库。

| 命令组 | 起点 总/通过/失败/跳过 | Claude组合 | 后端修后 |
| --- | --- | --- | --- |
| 核心 | 1009/1008/0/1 | 1011/1010/0/1 | 1009/1008/0/1 |
| 渲染 | 19/19/0/0 | 20/20/0/0 | 19/19/0/0 |
| integration | 284/269/6/9 | 不要求重复，此项not_run | 284/270/5/9 |
| 类型检查 | 通过 | 通过 | 通过 |
| development构建 | 通过 | not_run | 通过 |
| 改动文件eslint | 未改前端对应文件基线见票据 | 1项已知错误，0新增 | 0错误，2项原有未用参数警告 |

失败名称对照：

| 名称 | 起点→修后 |
| --- | --- |
| staging root wires a private RDS module to the runtime security group | 失败→通过 |
| DOC-01 works through PostgreSQL 17 and the real local Next Dev HTTP API | 删除后读取失败→删除断言通过，后续test_ddl_42501仍失败 |
| CASE-01 works through PostgreSQL 17 and the real local Next Dev HTTP API | 旧cases/options500，仍失败 |
| CRM-01 through CRM-06 work through PostgreSQL 17 and the real local Next Dev HTTP API（两个wrapper） | 旧Founder搜索拒绝断言冲突，2项仍失败，不放宽 |
| DOC-02 uploads, scans, recovers and downloads through real local HTTP dependencies | 缺本地镜像/服务前置runtime_preflight，仍失败，不下载 |
| P2-BE-04（候选名单真实HTTP） | 原通过；新增过期摘要409及零副作用仍通过 |

没有删除、跳过或放宽任何测试。新增断言嵌入既有真实数据库用例，测试总数未增加。核心1跳过、integration9跳过保持原环境条件（未提供显式隔离测试URL/服务）；不连接远程补齐。新增试用等级已删学生断言初次夹具跳过pending_delete造成状态约束拒绝，修为真实允许的active→pending_delete→deleted后通过；未关闭触发器/RLS。

完整命令：
```sh
node --conditions=react-server --test --test-concurrency=1 $(rg --files tests/unit tests/architecture tests/contract tests/migration -g '*.test.ts' | sort | rg -v '^tests/unit/ui/(standard|case-subpages)\.test\.ts$')
node --test tests/unit/ui/standard.test.ts tests/unit/ui/case-subpages.test.ts
node --conditions=react-server --test --test-concurrency=1 \
 tests/integration/assessment-workflow.test.ts \
 tests/integration/case-create-dev-http.test.ts \
 tests/integration/case-creation-workflow.test.ts \
 tests/integration/case-dashboard-projection.test.ts \
 tests/integration/case-reconstruction-workflow.test.ts \
 tests/integration/case-schema.test.ts \
 tests/integration/case-target-outcome-workflow.test.ts \
 tests/integration/case-transition-workflow.test.ts \
 tests/integration/case-workspace-service.test.ts \
 tests/integration/collaborator-scope-workflow.test.ts \
 tests/integration/contractor-task-workspace.test.ts \
 tests/integration/crm-05-deletion-probe-dev-http.test.ts \
 tests/integration/crm-guardian-relationship-dev-http.test.ts \
 tests/integration/crm-schema.test.ts \
 tests/integration/crm-student-create-dev-http.test.ts \
 tests/integration/database-test-login-dev-http.test.ts \
 tests/integration/database-test-login-postgresql.test.ts \
 tests/integration/database-test-provision-postgresql.test.ts \
 tests/integration/doc-01-case-document-dev-http.test.ts \
 tests/integration/doc-02-document-upload-scan-download-dev-http.test.ts \
 tests/integration/document-route-auth-dev-http.test.ts \
 tests/integration/document-scan-workflow.test.ts \
 tests/integration/document-transfer-migration-postgresql.test.ts \
 tests/integration/document-upload-workflow.test.ts \
 tests/integration/document-version-workflow.test.ts \
 tests/integration/duplicate-merge-workflow.test.ts \
 tests/integration/guardian-relationship-workflow.test.ts \
 tests/integration/identity-access-schema.test.ts \
 tests/integration/identity-onboarding.test.ts \
 tests/integration/identity-revoke-workflow.test.ts \
 tests/integration/in-app-notification-delivery.test.ts \
 tests/integration/k12-catalogue.test.ts \
 tests/integration/neon-test-seed-postgresql.test.ts \
 tests/integration/one-role-baseline-postgresql.test.ts \
 tests/integration/outbox-audit.test.ts \
 tests/integration/p1-be-01-postgresql.test.ts \
 tests/integration/p1-be-02-postgresql.test.ts \
 tests/integration/p2-be-04-candidate-list-dev-http.test.ts \
 tests/integration/p3-08-core-postgresql-repositories.test.ts \
 tests/integration/p3-08-postgresql-live.test.ts \
 tests/integration/p3-09-supporting-production-repositories.test.ts \
 tests/integration/p3-be-05-postgresql-http.test.ts \
 tests/integration/platform-billing-overview-route.test.ts \
 tests/integration/platform-billing-persistence.test.ts \
 tests/integration/platform-billing-schema-contract.test.ts \
 tests/integration/portal-api-routes.test.ts \
 tests/integration/portal-billing-module-ownership.test.ts \
 tests/integration/portal-billing-production-runtime.test.ts \
 tests/integration/portal-repository-contract.test.ts \
 tests/integration/portal-schema-contract.test.ts \
 tests/integration/postgresql-case-transition-repository.test.ts \
 tests/integration/postgresql-resolved-school-transaction.test.ts \
 tests/integration/postgresql-school-target-repository.test.ts \
 tests/integration/school-directory-maintenance-postgresql.test.ts \
 tests/integration/school-directory-structure-postgresql.test.ts \
 tests/integration/school-target-workflow.test.ts \
 tests/integration/staging-db.test.ts \
 tests/integration/task-workflow.test.ts \
 tests/integration/today-trial-scope.test.ts \
 tests/integration/school-result-auth-dev-http.test.ts
pnpm typecheck
VERCEL_ENV=development GIT_SHA=8a511b7 NEXT_DEPLOYMENT_ID=local-tail-base pnpm build
VERCEL_ENV=development GIT_SHA=8a511b7 NEXT_DEPLOYMENT_ID=local-tail-fixes pnpm build
```

修后build运行于尚未提交的同一最终产品代码，GIT_SHA为起点标识，不冒称该变量是修后提交。两次prebuild均skipped_non_production，无迁移执行。最后只追加DOC-01诊断输出SQLSTATE，随后重跑该测试、类型检查；产品代码未变。未改构建部署配置，不判断将来应用main的自动部署行为。

## 六、未覆盖与本地资料变更

- Founder浏览器、任何非本地验证、真实网站、爬虫、LLM调用、doc02镜像准备均not_run。
- 文件传输有授权资料时的中英文浏览器状态not_run；源码中文遗漏已记录。
- 人工完成说明空白与填写成功已实操；本次版本冲突实操在撤销指派表单，**人工完成表单本身的版本冲突未重做**，不以撤销表单代替。
- 已创建合成家长“合成語言驗收家長”（synthetic-tail-20261202@local.invalid）、与第一合成学生关系、查看人与授权；随后正常解除关系，授权保留且姓名为空。授权号97f1d213-e04b-47b3-8e53-a8385ea6c5e0。没有保存或提交密钥，截图清除/遮住密钥。
- 既有合成本地学校人工任务尾号432由L3接受并完成，说明“合成驗收：完成雙語任務更新檢查。”；尾号431撤销请求过期409，无成功撤销。未删除任何业务记录、未重装数据库。
- 一个L2本地账号错误密码用于登录错误提示，随后有效登录核验；未使用Founder。
- 本票临时工作树、运行工具与一次性容器收尾删除；只保留原本本地数据库卷，主目录开发服务保持运行。Claude分支未修改，应用ui-style-c原件未提交。

## 七、文件与截图

后端相对8a511b7仅以下文件：
- `modules/cases/infrastructure/postgresql-candidate-list-repository.ts`
- `modules/documents/infrastructure/postgresql-task-link-repository.ts`
- `modules/documents/infrastructure/postgresql-transfer-repository.ts`
- `modules/documents/infrastructure/postgresql-workspace-repository.ts`
- `modules/documents/infrastructure/trial-document-scope.ts`
- `tests/integration/doc-01-case-document-dev-http.test.ts`
- `tests/integration/p2-be-04-candidate-list-dev-http.test.ts`
- `tests/integration/staging-db.test.ts`
- `tests/integration/trial-document-transfer-assertions.ts`

本报告与同名PNG目录为文档分支唯一新增内容；需求、历史报告和设计原件不变。

截图索引（均本机合成资料；双宽度按文件名，full-page截图高度随内容增长）：
- [automatic-task-en-1440.png](task-tail-backend.2026-12-02/automatic-task-en-1440.png)
- [automatic-task-en-390.png](task-tail-backend.2026-12-02/automatic-task-en-390.png)
- [case-en-1440.png](task-tail-backend.2026-12-02/case-en-1440.png)
- [case-en-390.png](task-tail-backend.2026-12-02/case-en-390.png)
- [case-tasks-en-1440.png](task-tail-backend.2026-12-02/case-tasks-en-1440.png)
- [case-tasks-en-390.png](task-tail-backend.2026-12-02/case-tasks-en-390.png)
- [case-tasks-zh-1440.png](task-tail-backend.2026-12-02/case-tasks-zh-1440.png)
- [case-tasks-zh-390.png](task-tail-backend.2026-12-02/case-tasks-zh-390.png)
- [case-zh-1440.png](task-tail-backend.2026-12-02/case-zh-1440.png)
- [case-zh-390.png](task-tail-backend.2026-12-02/case-zh-390.png)
- [guardian-active-1440.png](task-tail-backend.2026-12-02/guardian-active-1440.png)
- [guardian-ended-1440.png](task-tail-backend.2026-12-02/guardian-ended-1440.png)
- [guardian-ended-390.png](task-tail-backend.2026-12-02/guardian-ended-390.png)
- [l1-access-1440.png](task-tail-backend.2026-12-02/l1-access-1440.png)
- [l1-access-390.png](task-tail-backend.2026-12-02/l1-access-390.png)
- [l1-task-1440.png](task-tail-backend.2026-12-02/l1-task-1440.png)
- [l1-task-390.png](task-tail-backend.2026-12-02/l1-task-390.png)
- [l3-access-1440.png](task-tail-backend.2026-12-02/l3-access-1440.png)
- [l3-access-390.png](task-tail-backend.2026-12-02/l3-access-390.png)
- [l3-task-1440.png](task-tail-backend.2026-12-02/l3-task-1440.png)
- [l3-task-390.png](task-tail-backend.2026-12-02/l3-task-390.png)
- [login-1440.png](task-tail-backend.2026-12-02/login-1440.png)
- [login-390.png](task-tail-backend.2026-12-02/login-390.png)
- [login-error-1440.png](task-tail-backend.2026-12-02/login-error-1440.png)
- [login-error-390.png](task-tail-backend.2026-12-02/login-error-390.png)
- [task-completed-1440.png](task-tail-backend.2026-12-02/task-completed-1440.png)
- [task-completed-390.png](task-tail-backend.2026-12-02/task-completed-390.png)
- [task-empty-1440.png](task-tail-backend.2026-12-02/task-empty-1440.png)
- [task-empty-390.png](task-tail-backend.2026-12-02/task-empty-390.png)
- [task-en-1440.png](task-tail-backend.2026-12-02/task-en-1440.png)
- [task-en-390.png](task-tail-backend.2026-12-02/task-en-390.png)
- [task-forms-en-1440.png](task-tail-backend.2026-12-02/task-forms-en-1440.png)
- [task-forms-en-390.png](task-tail-backend.2026-12-02/task-forms-en-390.png)
- [task-forms-zh-1440.png](task-tail-backend.2026-12-02/task-forms-zh-1440.png)
- [task-forms-zh-390.png](task-tail-backend.2026-12-02/task-forms-zh-390.png)
- [task-revoke-conflict-1440.png](task-tail-backend.2026-12-02/task-revoke-conflict-1440.png)
- [task-revoke-conflict-390.png](task-tail-backend.2026-12-02/task-revoke-conflict-390.png)
- [task-zh-1440.png](task-tail-backend.2026-12-02/task-zh-1440.png)
- [task-zh-390.png](task-tail-backend.2026-12-02/task-zh-390.png)
- [tasks-empty-en-1440.png](task-tail-backend.2026-12-02/tasks-empty-en-1440.png)
- [tasks-empty-en-390.png](task-tail-backend.2026-12-02/tasks-empty-en-390.png)
- [tasks-empty-zh-1440.png](task-tail-backend.2026-12-02/tasks-empty-zh-1440.png)
- [tasks-empty-zh-390.png](task-tail-backend.2026-12-02/tasks-empty-zh-390.png)
- [tasks-en-1440.png](task-tail-backend.2026-12-02/tasks-en-1440.png)
- [tasks-en-390.png](task-tail-backend.2026-12-02/tasks-en-390.png)
- [tasks-error-en-1440.png](task-tail-backend.2026-12-02/tasks-error-en-1440.png)
- [tasks-error-en-390.png](task-tail-backend.2026-12-02/tasks-error-en-390.png)
- [tasks-error-zh-1440.png](task-tail-backend.2026-12-02/tasks-error-zh-1440.png)
- [tasks-error-zh-390.png](task-tail-backend.2026-12-02/tasks-error-zh-390.png)
- [tasks-zh-1440.png](task-tail-backend.2026-12-02/tasks-zh-1440.png)
- [tasks-zh-390.png](task-tail-backend.2026-12-02/tasks-zh-390.png)
- [today-1440.png](task-tail-backend.2026-12-02/today-1440.png)
