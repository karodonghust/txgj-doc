# 旧学校九表退出与前端只读核对（2026-12-02）

status: partial  
owner: backend  
scope: 已批准合并、Claude 前端分支只读核对、旧学校九表退出及本地重装  
changed: 第二部分已实施并完成本地验证；第一部分发现登录页间距回归，未改前端；按票据允许，本票停在第二部分，第三部分未实施  
evidence: 下文逐项记录真实浏览器、一次性 PostgreSQL、同组测试和本地重装结果  
not_run: Founder 验收、非本地环境、Terraform、第三部分、Claude 对本次后端及 AGENTS.md 的独立核对  
risks_or_stop_conditions: 前端分支不建议直接认定核对通过，需 Claude 修正登录页间距并补核对；本票新分支未合并

## 1. 分支与合并

| 步骤 | 核对的源提交 | 实际结果 |
| --- | --- | --- |
| 应用合入集成分支 | `codex/portal-guardian-label`：`8d4137d` | `rebuild/schools` 合并提交 `dff8250`，已推送 |
| 门户标识报告合入文档主分支 | `codex/portal-guardian-label-report`：`7ec9529` | `main` 合并提交 `c30b515`，已推送 |
| 已确认需求合入文档主分支 | `claude/br-v72-legacy-school-tables`：`17240cf` | `main` 合并提交 `7e16709`，已推送 |

先 fetch 并核对完整提交，三次均使用 `git merge --no-ff --no-edit`，无冲突。
应用新分支 `codex/legacy-school-v72` 起点 `dff8250`，实施提交 `a0421bb`；报告新分支 `codex/legacy-school-v72-report` 起点 `7e16709`。本票不合并这两个分支，不操作应用 main。

## 2. Claude 前端只读核对

核对 `claude/portal-guardian-ui` 的固定提交 `12a2287`。在独立临时工作树与 `dff8250` 本地合并，形成仅本地提交 `e4d0596`，未推送，也未修改 Claude 分支。独立 headless Chrome 读取真实本机数据库；使用 L1、L2、L3 合成账号，没有使用 Founder。桌面 1440×900、手机 390×844；五个列表/工作台另有 1920×1080。截图均为 PNG。

| 核对项 | 已核实结果 / 限制 | 证据 |
| --- | --- | --- |
| 登录页比例 | **有一处回归**：1440 下左右仍各 720px、登录卡宽 440px，但卡内 gap 从 24px 变为 14px，卡高 514.34px→494.34px。390 下卡高与间距相同 | `components/ui/standard.css:750` 的 `.ui-stack` 被桌面媒体规则统一改小；`:794` 起登录页例外未恢复 gap。前后登录截图 |
| 今日工作、案件、学生、任务、学校目录密度 | 无页面横向滚动。1440 学校目录从同屏 3/5 行到 5/5 行。案件、学生、任务各只有 2 行真实合成数据，不足以验证 Claude 模拟数据的 9/10/7 行容量；没有为截图造行数 | before/review 五页三种宽度截图；浏览器 `scrollWidth <= innerWidth` |
| 案件详情 | L1、L2 实际读取合成案件，卡片、分页签、评估与选校区域可显示；L3 仍被拒绝 | 三账号 case-detail 截图 |
| 任务更新区 | L3 接受本人的合成人工任务后，选择完成、说明为空时按钮禁用并显示提示；填写后真实完成。再将一次提交的 expected_record_version 改为真实旧版本 1，后端对实际已接受任务返回 409，输入原文保留 | task-empty、task-conflict、task-complete 两种宽度截图；冲突由真实后端返回；使用旧版本请求制造，不冒称两个操作者同时竞争 |
| 门户家长标识 | L2 主顾问读取到多条授权，卡片分别显示两位合成家长姓名与关系，指纹仅在默认收起的系统资料；L1 同案件显示无权，L3 显示权限拒绝，均未展示家长姓名 | l2-international/l1/l3-access 截图；`app/(erp)/cases/[caseId]/access/page.tsx:50`、`:67` |
| 已结束关系授权 | **not_run**：本轮现有授权未提供已结束关系样本；没有把源码分支当作真实数据库验收 | 前端 `access/page.tsx:56` 有回退分支，仅属源码证据 |
| 1024 触控 | `pointer:coarse=true`、`pointer:fine=false`；新旧卡片 padding 都为 28px，按钮最低高度都是 48px，无横向溢出 | before/review-coarse-1024 |

登录页问题复现：在 1440×900、鼠标指针环境打开 `/login`，比较 `.ui-login .ui-card.ui-stack` 的 computed gap 与高度；原版 24px，Claude 合并版 14px。截图：

![登录页改动前](legacy-school-v72.2026-12-02/before-login-1440.png)
![登录页核对版](legacy-school-v72.2026-12-02/review-login-1440.png)

只读分工：Codex 未代改页面、组件、样式或 i18n。上述问题须由 Claude 修改后再核对；本报告不是前端合并放行。

本轮核对实际改变的合成业务事实：完成种子中的“国际学校申请资料准备”任务并产生正常指派/历史记录；随后已按第二部分授权清库重装，旧核对状态未迁移；重装后再次接受/完成该任务，以真实旧版本请求复核 409 与输入保留。未新建真实人员或真实学校。

## 3. 九表退出与保护边界

唯一业务依据为 BR-051（学校目录与数据变更）v72（旧学校 9 张表退出数据库）的 J1（旧学校 9 张表退出数据库）、J2（表内旧资料不保存）。需求原文位于 `business-requirements/50-schools.zh-CN.md:1188`。

新增 `db/migrations/202612020010_080_retire_legacy_school_tables.sql`。依赖顺序删除：旧变更回执、旧覆盖字段、旧审核队列、旧合成版本、旧临时学校、旧覆盖版本、旧快照记录、旧快照批次、旧学校身份。原迁移与 manifest 既有条目内容不变；仅追加新条目。重新生成基线为 **79 个源迁移、80 个生成文件、80 张 public 表**，未放宽生成器校验。

| 退出表 | 重装前同组织可见行数 | 重装后 |
| --- | --- | --- |
| `schools_schools`（旧学校身份） | 0 | 表不存在 |
| `schools_snapshots`（旧快照批次） | 0 | 表不存在 |
| `schools_snapshot_records`（旧快照记录） | 0 | 表不存在 |
| `schools_overlay_revisions`（旧覆盖版本） | 0 | 表不存在 |
| `schools_overlay_fields`（旧人工覆盖字段） | 0 | 表不存在 |
| `schools_overlay_review_queue`（旧审核队列） | 0 | 表不存在 |
| `schools_resolved_revisions`（旧合成版本） | 0 | 表不存在 |
| `schools_provisional_records`（旧临时学校） | 0 | 表不存在 |
| `schools_change_review_receipts`（旧变更复核回执） | 0 | 表不存在 |

重装前读数使用现有应用账号、合成组织和 L1 操作人上下文，事务 `BEGIN READ ONLY; SELECT count(*) FROM <上述表>; ROLLBACK`，没有提升权限；数值是 RLS 可见范围，不伪称绕过策略后的全库总数。重装后的旧表查询返回 `42P01`（表不存在），不是零行表。

### 3.1 重查依赖

在独立 PostgreSQL 17、tmpfs 数据目录安装起点完整基线后核实：12 条指向旧表的外键全部来自这九表内部；无现行外部表/视图依赖。除九表自身策略、触发器、内部类型与索引外，数据库目录未发现其他依赖。另扫描 `pg_proc.prosrc` 弥补过程体引用不总是记录在 `pg_depend` 的情况，引用旧表的仅三个专属保护函数：覆盖字段写入、覆盖批准、变更回执校验。

查询口径：

```sql
SELECT conname, conrelid::regclass, confrelid::regclass
FROM pg_constraint WHERE contype='f'
AND confrelid=ANY(SELECT oid FROM pg_class WHERE relname=ANY($1));
SELECT pg_describe_object(classid,objid,objsubid),
       pg_describe_object(refclassid,refobjid,refobjsubid),deptype
FROM pg_depend WHERE refclassid='pg_class'::regclass
AND refobjid=ANY(SELECT oid FROM pg_class WHERE relname=ANY($1));
SELECT p.oid::regprocedure,p.prosrc FROM pg_proc p
JOIN pg_namespace n ON n.oid=p.pronamespace
WHERE n.nspname='public' AND p.prokind='f'
AND EXISTS(SELECT 1 FROM unnest($1::text[]) t
           WHERE p.prosrc ~ ('\m'||t||'\M'));
```

`$1` 为上表九个表名。另对每个拟删除函数查询反向依赖及 `pg_trigger` 使用表，均仅服务这九表。
删除的九个专属函数为 `schools_validate_change_review_receipt`、`schools_validate_overlay_field_write`、`schools_validate_overlay_approval`、`schools_validate_resolved_revision_write`、`schools_validate_review_queue_write`、`schools_validate_school_write`、`schools_validate_snapshot_record_write`、`schools_validate_snapshot_write`、`schools_reject_immutable_delete`。没有使用 `DROP … CASCADE`。

新目录五表及其函数/触发器/策略、固定引用校验函数与案件触发器、候选名单命令与固定引用捕获函数均未修改。真实数据库测试比较退出前后这些对象定义严格相等，并继续证明目录修改不改已有申请引用、引用记录拒绝更新、当前结构不能被破坏性回退。

额外建立一个依赖旧表的合成视图时，迁移以 `2BP01` 拒绝，回滚后九表仍在；去掉该测试视图后迁移成功。迁移提交前 `ROLLBACK` 可恢复结构；提交后**没有恢复旧资料的回滚方案**，符合 J2，本票没有导出旧数据，也没有删除现有备份。076 号历史迁移在其历史前缀下的撤回检查仍保留并通过。

### 3.2 代码与种子

- 删除旧 `ResolvedSchoolViewService`（旧覆盖审批服务）的执行实现；没有审批写入入口复活。
- 现有案件所用的同名适配端口改读新目录选项、调用受保护的固定引用捕获函数，不再访问旧表；保留校名展示工具供面试任务使用。没有改案件选校、审核或固定引用函数。
- 两份种子脚本不再写入/查询旧学校表；旧学校模式明确拒绝。新目录的 5 校仍使用已有目录专用种子，不承接 585 校原件。
- 历史纯函数、历史 SQL 证据和只在测试内使用的旧形状夹具仍保留，不能作为运行时学校读取后备；`modules/`、`scripts/` 的 TypeScript 中已无这九个表名的读写 SQL。
- `AGENTS.md:138` 仅改学校退出段，其他条文未动；本次改动等待 Claude 独立核对。

## 4. 本机重装与验收

仅操作 `tianxing-local-postgres-1`。按本票授权**未备份**，没有触碰既存备份文件。

| 顺序 / 命令 | 实际结果 |
| --- | --- |
| `pnpm local:down --volumes` | 成功删除本机开发卷 |
| `pnpm local:up` | PostgreSQL 健康启动 |
| `pnpm db:plan:local` | 成功，79 源 |
| `pnpm db:baseline:local:dry-run` | pass；回滚后空库，无残留标记 |
| `ONE_ROLE_BASELINE_APPLY_CONFIRM=tianxing-one-role-v1 pnpm db:baseline:local` | pass；79 源/80 文件，RLS 与角色边界验证通过 |
| `pnpm db:seed:local-release1` | pass；无旧学校、旧快照、旧记录 |
| `pnpm db:seed:local-trial-demo` | pass；目录 5 校、5 校址、55 项模式、90 条履历，两个种子案件 |
| 本地身份 provision | 九个账号均设定为票据指定的本地密码；未将密码写入提交内容，未登录 Founder |
| L1 / L2 / L3 浏览器 | 三者登录成功，`/today`、`/school-directory` 实际打开；保留现有各等级范围 |
| 带申请目标的案件 | 通过 L2 补评估、提交选校名单，L1 审核，L2 登记家长确认，正常生成一个固定引用与申请目标；L1/L2 申请页可显示学校 |

重装前新目录 5 校、3 条固定引用；重装后重新种植 5 校，验收新生成 1 条固定引用、1 个申请目标。清空重装因此也清除了此前本地合成案件与履历，属于本票明确授权；没有做新旧学校对应或旧数据迁入。
验收使用种子案件 `LOCAL-TRIAL-INTERNATIONAL`，新增名单 `8971bebc-73bb-4c43-9227-258a9f68e09b`、申请目标 `b89793b0-9ffc-4e4f-9a7f-738fd3611bef`，关联“合成目录学校1”，产生既有流程的评估、审核、确认、任务与审计。未绕过权限、RLS 或触发器。

![重装后申请目标](legacy-school-v72.2026-12-02/reset-target-l2.png)

其他环境不会由本票自动升级：现有基线安装器不是已装库的增量升级器，新旧 manifest 摘要不同会被安装/身份配置前置检查拒绝（`scripts/db/run-one-role-baseline.ts:734`）。共享 seed 当前保留目录模式只允许回环地址的保护，远程直接调用会拒绝；没有声称它可直接用于远程重装。线上测试库等要跟上新基线，须另票授权并选择受控安装/升级路径，核对其他业务资料的保留；不能把本票“清空本机合成库”授权扩展为清空远程业务库。本票没有连接它们。
构建 prebuild 仍有既有 production 迁移逻辑；本票未改构建/部署脚本，使用 `VERCEL_ENV=development`，两个 prebuild 均记录 `skipped_non_production`，本次未执行任何非本地迁移。080 不会被这两个历史 prebuild 自动应用。应用 main 与部署均未操作。

## 5. 测试前后对照

数字依次为总数 / 通过 / 失败 / 跳过；失败按名称对照，不用总数掩盖删除。

| 范围 | 起点 dff8250 | Claude 本地合并版 | 实施版 a0421bb 对应树 |
| --- | --- | --- | --- |
| 核心（unit/architecture/contract/migration，渲染除外） | 1010 / 1009 / 0 / 1 | 1011 / 1010 / 0 / 1 | 1009 / 1008 / 0 / 1 |
| 普通 Node 渲染组 | 19 / 19 / 0 / 0 | 19 / 19 / 0 / 0 | 19 / 19 / 0 / 0 |
| 同一 integration 清单 | 284 / 269 / 6 / 9 | 284 / 266 / 9 / 9，见下 | 284 / 269 / 6 / 9 |
| 类型检查 | pass | pass | pass |
| development 构建 | pass（独立起点工作树） | not_run，前端票未要求此项 | pass |
| 触及文件 eslint | 起点与 Claude TS 文件均 0 error | 0 error | 0 error，2 unused 参数 warning |
| 目录结构 PostgreSQL 单跑 | 已包含于起点组 | 不额外重复 | 15 / 15 / 0 / 0 |
| 新目录适配＋案件仓储针对测试 | 已含于组 | 不额外重复 | 9 / 9 / 0 / 0 |
| 种子针对测试 | 已含于组 | 不额外重复 | 14 / 14 / 0 / 0 |

Claude 工作树 integration 多出的三个失败是容器初始化检查：CRM-05 的 PostgreSQL 版本检查、database-test login 的版本检查、选校夹具 readiness timeout。为排除前端归因，在 **dff8250 独立工作树**原样重跑这三个测试，3/3 同样在上述位置失败；应用主工作目录修后这三个通过。因此不把它们归因为 Claude 新产品错误，但工作树这组检查不能报全通过。两次 Claude 工作树完整 integration 结果相同。未修改运行器去掩盖失败。

实施版仍有的六项：

| 测试名称 | 结果 / 原因 |
| --- | --- |
| CASE-01 works through PostgreSQL 17 and the real local Next Dev HTTP API | error: 值与断言不一致 |
| CRM-01 through CRM-06 work through PostgreSQL 17 and the real local Next Dev HTTP API | error: 'CRM-01 Dev HTTP harness failed at crm02_denied_founder_search_status_200.' |
| CRM-01 through CRM-06 work through PostgreSQL 17 and the real local Next Dev HTTP API | error: 'CRM-01 Dev HTTP harness failed at crm02_denied_founder_search_status_200.' |
| DOC-01 works through PostgreSQL 17 and the real local Next Dev HTTP API | error: 'DOC-01 Dev HTTP harness failed at pending_deleted_owner.' |
| DOC-02 uploads, scans, recovers and downloads through real local HTTP dependencies | error: 'DOC-02 HTTP gate failed at runtime_preflight.' |
| staging root wires a private RDS module to the runtime security group | error: 值与断言不一致 |

其中两条同名 CRM 流程分别由 `crm-guardian-relationship-dev-http.test.ts` 与 `crm-student-create-dev-http.test.ts` 收集。案件创建失败是旧 options 500；两条 CRM 为旧无权搜索预期与实际 200 不符；DOC-01 为软删学生的文件检查；DOC-02 缺本地扫描依赖；staging 为静态 RDS 引用断言。此次未引入新失败名称，亦未在第二部分顺带修改它们。

### 5.1 删除/改写测试逐项说明

**未删除任何测试文件，未新增 skip。** 删除的是以下已退役测试用例/分支：

| 文件 / 原测试名 | 处理与理由 |
| --- | --- |
| `tests/integration/school-target-workflow.test.ts`：`disabling an approved revision creates a rollback view without rewriting an existing pin` | 删除整例，测的是已退出的学校人工覆盖批准/撤回服务。J1 退出此机制；现行固定引用不变性在真实目录 PostgreSQL 测试保留 |
| 同文件：`a cross-case Advisor and a non-reviewer are denied without disclosing or changing facts` | 仅移除旧学校审核者操作分支；跨案件顾问拒绝及零目标/零审计断言保留，改名为跨案件顾问拒绝 |
| `tests/unit/runtime/local-release1-seed.test.ts`：`defines exactly three deterministic synthetic schools without crawler input` | 删除旧三校种子用例，本票不得再生成旧学校；当前五校仍由目录 seed 校验 |
| 同文件：`seed verification compares both school and snapshot-record source keys` | 改写为 v72 种子不读写旧三表；不再要求已退役 source-key 拼接 |
| `tests/integration/postgresql-resolved-school-transaction.test.ts` 两例 | 改写为只读新目录和通过受保护函数捕获固定引用，仍验证 token、校名、无旧表访问 |
| `tests/integration/school-directory-structure-postgresql.test.ts` | 当前基线不再要求旧三记录存在；历史 076 原件保护/撤回检查保留；新增 v72 依赖拒绝、事务回滚、九表退出及现行对象定义不变检查 |
| `tests/integration/p2-be-04-candidate-list-dev-http.test.ts` | 删除无用的旧三表夹具写入，沿用该测试已有的新目录夹具；原选校/审核/确认/权限断言保留 |
| `tests/integration/trial-member-browser-assertions.ts` | 旧 resolved 行夹具改为新目录合成学校与 token；拒绝与授权断言未放宽；该独立浏览器辅助全链未执行 |
| `tests/unit/runtime/neon-test-seed.test.ts` | 旧三表数量从 3/1/3 改为 0/0/0，移除旧表条目，仍校验严格种子范围、安全拒绝和证据 |

核心总数减少 1，是旧本地种子两例合为一个退役保护检查；integration 删除旧覆盖撤回一例、新增 v72 一个子例，总数保持 284。`resolver.test.ts` 等纯函数与历史迁移契约保留：它们不访问现行旧表，不授权恢复旧业务读取。没有放宽当前案件权限、版本拒绝或固定引用检查。

### 5.2 完整命令与 not_run

起点与实施版使用相同以下核心、渲染、integration 清单及类型检查；构建只在明确 development 环境执行：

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
VERCEL_ENV=development GIT_SHA=dff8250 NEXT_DEPLOYMENT_ID=local-school-v72-base pnpm build
VERCEL_ENV=development GIT_SHA=a0421bb NEXT_DEPLOYMENT_ID=local-school-v72 pnpm build
```

前票额外单跑的 one-role baseline 与门户标识单元测试已包含在上述完整组，本票未重复单跑。eslint 为对 `git diff --name-only` 中触及的 `.ts/.tsx` 明确文件列表执行 `pnpm exec eslint`，不是全仓库 lint。

integration 原有九个 skip（未改）：

- applies the additive CaseWorkflow schema and enforces case, manifest, answer, target, and outcome invariants # SKIP TEST_DATABASE_URL is required for PostgreSQL evidence
- applies the additive CRM schema and enforces identity/contact history # SKIP TEST_DATABASE_URL is required for PostgreSQL evidence
- migration 035 upgrades populated history and closes concurrent document scan state # SKIP TEST_DATABASE_URL is required for PostgreSQL evidence
- applies the additive identity and access schema to empty PostgreSQL # SKIP TEST_DATABASE_URL is required for PostgreSQL evidence
- applies P0-11 and keeps audit/outbox/notification effects linked and redacted # SKIP TEST_DATABASE_URL is required for PostgreSQL evidence
- P3-08 retired live repository fails closed without a database mutation # SKIP Explicit isolated PostgreSQL admin/application URLs were not supplied.
- P3-08 live PostgreSQL enforces RLS and narrow global predicates # SKIP Explicit isolated PostgreSQL admin/application URLs were not supplied.
- P3-BE-05 reaches the isolated PostgreSQL endpoint when configured # SKIP blocked: P3 isolated PostgreSQL URLs are not configured
- P3-BE-05 exercises the HTTP route when a running app is configured # SKIP blocked: P3 HTTP base URL is not configured

核心唯一 skip 是 `applies the additive document schema and exposes tenant, version, scan, and active-pointer constraints`（未配置其 `TEST_DATABASE_URL`，保留原条件）；未连接远程库填补这些 skip。DOC-02 镜像下载、任何远程验证、Founder 登录、Claude 独立核对本次后端与 AGENTS 均 not_run。两次临时工作树补跑的环境错误保留如实记录，没有以接口结果代替前端浏览器证据。

## 6. 第三部分与剩余事项

按票据“总量过大可停在第二部分”的授权，本票不开始第三部分：软删学生文件过滤、过期选校冲突映射、staging 静态断言修正、旧 cases/options 前端调用调查均 **not_run**。未将任何已有错误标成修复。前端接入所需错误码没有在本票制定。

本票没有提供可合并的前端修正；Claude 登录页间距缺陷与已结束关系的真实样本验收仍未关闭。学校基线实施完成不等于合并或远程升级许可。

## 7. 文件与截图

应用相对 `dff8250` 的最终文件清单：

- `M` — `AGENTS.md`
- `A` — `db/baselines/one-role/generated/079_202612020010_080_retire_legacy_school_tables.sql`
- `M` — `db/baselines/one-role/manifest.json`
- `A` — `db/migrations/202612020010_080_retire_legacy_school_tables.sql`
- `M` — `db/migrations/manifest.json`
- `M` — `modules/schools/application/resolved-view.ts`
- `M` — `modules/schools/infrastructure/postgresql-resolved-view-transaction.ts`
- `M` — `scripts/db/generate-one-role-baseline.ts`
- `M` — `scripts/db/seed-local-release1.ts`
- `M` — `scripts/db/seed-neon-test-release1.ts`
- `M` — `tests/integration/p2-be-04-candidate-list-dev-http.test.ts`
- `M` — `tests/integration/postgresql-resolved-school-transaction.test.ts`
- `M` — `tests/integration/school-directory-structure-postgresql.test.ts`
- `M` — `tests/integration/school-target-workflow.test.ts`
- `M` — `tests/integration/trial-member-browser-assertions.ts`
- `M` — `tests/unit/runtime/local-release1-seed.test.ts`
- `M` — `tests/unit/runtime/neon-test-seed.test.ts`

文档仅新增本报告与同名截图目录，不改需求文档、已有报告及设计原件。应用 `ui-style-c/` 原有未跟踪目录保留，不提交。AGENTS 只改授权段落。

截图索引（文件名中的 before 为起点，review 为 Claude 本地合并版，reset 为重装后实施版）：

- [before-cases-1440.png](legacy-school-v72.2026-12-02/before-cases-1440.png)
- [before-cases-1920.png](legacy-school-v72.2026-12-02/before-cases-1920.png)
- [before-cases-390.png](legacy-school-v72.2026-12-02/before-cases-390.png)
- [before-coarse-1024.png](legacy-school-v72.2026-12-02/before-coarse-1024.png)
- [before-login-1440.png](legacy-school-v72.2026-12-02/before-login-1440.png)
- [before-login-390.png](legacy-school-v72.2026-12-02/before-login-390.png)
- [before-school-directory-1440.png](legacy-school-v72.2026-12-02/before-school-directory-1440.png)
- [before-school-directory-1920.png](legacy-school-v72.2026-12-02/before-school-directory-1920.png)
- [before-school-directory-390.png](legacy-school-v72.2026-12-02/before-school-directory-390.png)
- [before-students-1440.png](legacy-school-v72.2026-12-02/before-students-1440.png)
- [before-students-1920.png](legacy-school-v72.2026-12-02/before-students-1920.png)
- [before-students-390.png](legacy-school-v72.2026-12-02/before-students-390.png)
- [before-tasks-1440.png](legacy-school-v72.2026-12-02/before-tasks-1440.png)
- [before-tasks-1920.png](legacy-school-v72.2026-12-02/before-tasks-1920.png)
- [before-tasks-390.png](legacy-school-v72.2026-12-02/before-tasks-390.png)
- [before-today-1440.png](legacy-school-v72.2026-12-02/before-today-1440.png)
- [before-today-1920.png](legacy-school-v72.2026-12-02/before-today-1920.png)
- [before-today-390.png](legacy-school-v72.2026-12-02/before-today-390.png)
- [l1-access-1440.png](legacy-school-v72.2026-12-02/l1-access-1440.png)
- [l1-access-390.png](legacy-school-v72.2026-12-02/l1-access-390.png)
- [l1-case-detail-1440.png](legacy-school-v72.2026-12-02/l1-case-detail-1440.png)
- [l1-case-detail-390.png](legacy-school-v72.2026-12-02/l1-case-detail-390.png)
- [l2-international-access-1440.png](legacy-school-v72.2026-12-02/l2-international-access-1440.png)
- [l2-international-access-390.png](legacy-school-v72.2026-12-02/l2-international-access-390.png)
- [l2-international-case-detail-1440.png](legacy-school-v72.2026-12-02/l2-international-case-detail-1440.png)
- [l2-international-case-detail-390.png](legacy-school-v72.2026-12-02/l2-international-case-detail-390.png)
- [l3-access-1440.png](legacy-school-v72.2026-12-02/l3-access-1440.png)
- [l3-access-390.png](legacy-school-v72.2026-12-02/l3-access-390.png)
- [l3-case-detail-1440.png](legacy-school-v72.2026-12-02/l3-case-detail-1440.png)
- [l3-case-detail-390.png](legacy-school-v72.2026-12-02/l3-case-detail-390.png)
- [reset-l1-school-directory.png](legacy-school-v72.2026-12-02/reset-l1-school-directory.png)
- [reset-l1-today.png](legacy-school-v72.2026-12-02/reset-l1-today.png)
- [reset-l2-international-school-directory.png](legacy-school-v72.2026-12-02/reset-l2-international-school-directory.png)
- [reset-l2-international-today.png](legacy-school-v72.2026-12-02/reset-l2-international-today.png)
- [reset-l3-school-directory.png](legacy-school-v72.2026-12-02/reset-l3-school-directory.png)
- [reset-l3-today.png](legacy-school-v72.2026-12-02/reset-l3-today.png)
- [reset-target-l1.png](legacy-school-v72.2026-12-02/reset-target-l1.png)
- [reset-target-l2.png](legacy-school-v72.2026-12-02/reset-target-l2.png)
- [review-cases-1440.png](legacy-school-v72.2026-12-02/review-cases-1440.png)
- [review-cases-1920.png](legacy-school-v72.2026-12-02/review-cases-1920.png)
- [review-cases-390.png](legacy-school-v72.2026-12-02/review-cases-390.png)
- [review-coarse-1024.png](legacy-school-v72.2026-12-02/review-coarse-1024.png)
- [review-login-1440.png](legacy-school-v72.2026-12-02/review-login-1440.png)
- [review-login-390.png](legacy-school-v72.2026-12-02/review-login-390.png)
- [review-school-directory-1440.png](legacy-school-v72.2026-12-02/review-school-directory-1440.png)
- [review-school-directory-1920.png](legacy-school-v72.2026-12-02/review-school-directory-1920.png)
- [review-school-directory-390.png](legacy-school-v72.2026-12-02/review-school-directory-390.png)
- [review-students-1440.png](legacy-school-v72.2026-12-02/review-students-1440.png)
- [review-students-1920.png](legacy-school-v72.2026-12-02/review-students-1920.png)
- [review-students-390.png](legacy-school-v72.2026-12-02/review-students-390.png)
- [review-tasks-1440.png](legacy-school-v72.2026-12-02/review-tasks-1440.png)
- [review-tasks-1920.png](legacy-school-v72.2026-12-02/review-tasks-1920.png)
- [review-tasks-390.png](legacy-school-v72.2026-12-02/review-tasks-390.png)
- [review-today-1440.png](legacy-school-v72.2026-12-02/review-today-1440.png)
- [review-today-1920.png](legacy-school-v72.2026-12-02/review-today-1920.png)
- [review-today-390.png](legacy-school-v72.2026-12-02/review-today-390.png)
- [task-complete-1440.png](legacy-school-v72.2026-12-02/task-complete-1440.png)
- [task-complete-390.png](legacy-school-v72.2026-12-02/task-complete-390.png)
- [task-conflict-1440.png](legacy-school-v72.2026-12-02/task-conflict-1440.png)
- [task-conflict-390.png](legacy-school-v72.2026-12-02/task-conflict-390.png)
- [task-empty-1440.png](legacy-school-v72.2026-12-02/task-empty-1440.png)
- [task-empty-390.png](legacy-school-v72.2026-12-02/task-empty-390.png)

## 8. 收尾

一次性 PostgreSQL、临时工作树及本票驱动脚本在交接前清理；最终仅有 `tianxing-local-postgres-1` 与 `tianxing-local_tianxing_postgres_data`，应用只保留主工作区。最后重启后再次实际登录 L2 并打开带申请目标的案件成功；开发服务留在应用实施分支，使用重装后的本机库。未修改 school-tracker，未读取 Neon 环境文件，未连接非本地数据库，未访问真实网站、运行爬虫或调用 LLM。没有新建依赖或前端文件，没有修改新目录数据库保护对象。
