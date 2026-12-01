# 门户授权列表家长标识与 integration 旧失败核查

status: partial
owner: backend
scope: 本地应用后端、工程分工、测试侧；文档分支仅本报告。
changed: 授权列表新增三个家长标识；更新分工；修正过时测试夹具与事务断言。
evidence: 真实一次性 PostgreSQL、本机 HTTP、同组修前修后测试、类型检查、development 构建，见下文。
not_run: Claude 独立核对、前端显示改版、非本地环境；既有主动跳过的测试见第六节。
risks_or_stop_conditions: 全套仍有旧失败，不能作为全部验收通过；产品错误未在第三部分修复。

结论：第一部分分工已改到一致；第二部分后端返回家长姓名、关系类型、关系说明，权限拒绝不变，页面未改。第三部分发现旧测试常常有多层过时内容：修正先前障碍后才走到下一层。已修可确认的测试侧问题，保留权限拒绝断言和产品问题导致的失败，没有删除测试或增加跳过。

## 一、合并与分支

先 fetch，分别核实核对通过的来源最新提交为 `5396c65`、`1bbd98d`、`cba60b9`，使用 `git merge --no-ff --no-edit`，无冲突并推送。

| 目标 | 来源 | 合并提交 |
| --- | --- | --- |
| 应用 rebuild/schools | codex/manual-task-note | f1511ca |
| 文档 main | codex/br-v71-manual-task-note | 8ba694e |
| 文档 main | codex/manual-task-note-report | dd76fd9 |

应用 `codex/portal-guardian-label` 起点 `f1511ca`；文档 `codex/portal-guardian-label-report` 起点 `dd76fd9`。本票新分支不合并、不部署。应用提交：分工 `f0ffbef`、门户标识 `7c145e3`、测试核查 `8d4137d`（分支最新，已推送）；报告自身提交见 Git 历史。

## 二、工程分工

`AGENTS.md:65` 用本次四项决定替换原“主代理全部写入＋只读 QA 子代理”的默认分工：Claude 负责需求与前端、仅推 claude/；Codex 负责后端及页面中的服务端鉴权与读取；不同时改同一文件、前端先提契约、交叉核对。Codex 只读核对 Claude 时须真实本地数据库和三个等级实操截图。第七、九节应用 main 限制同步为仅负责人合并，避免和新决定矛盾。其他条文不改。此次没有冒称 Codex 自测是 Claude 的独立核对，交叉核对仍待安排。

## 三、授权列表的真实关联与返回

| 结论 | 证据 |
| --- | --- |
| 只新增显示姓名、关系类型、关系说明，不返回联系方式 | `app/api/v1/cases/[caseId]/portal-grants/handler.ts:243`；命名与 `guardian-confirmation-options/route.ts:34` 一致 |
| 先做原来的授权，再读姓名 | `modules/external-portal/infrastructure/postgresql-repository.ts:285`；无权测试统计姓名查询次数不增加 |
| 授权 → 查看人 → 家长关系 → 家长，按真实外键关联，不按列表顺序或时间 | 同文件 `listGrants`；查看人连接同时核对组织与案件；`modules/crm/infrastructure/postgresql-portal-read-adapter.ts:7` 同时核对组织、学生、关系 |
| 已结束关系、缺少关系或家长资料返回三个 null；保留授权条目 | CRM 查询只匹配有效关系及可读资料；真实仓储与单元测试 |
| 缺查看人的异常行不令列表失败 | LEFT JOIN 和 null 分支；真实 PostgreSQL 的外键拒绝制造悬空查看人（23503），因此真实库验证约束、单元模拟验证容错，不关闭约束伪造坏行 |
| 跨案件、跨组织不能串出姓名 | 真实仓储分别查两案件并核对计数；用错误学生/组织/关系请求返回 null 或拒绝 |
| 撤销、重新生成、签发、外部门户不改变 | 三个命令仍调用同一授权检查；授权检查新增返回已读取的案件事实，回调只 await 丢弃返回值；现有测试继续执行 |
| 前端不会因新增字段严格解码失败 | `components/portal/access-controller.ts:51` 仅类型断言后读取 grants，没有拒绝额外键；本票不改前端 |

最终响应示例（全部为示意合成值，指纹不是密钥；真实接口沿用原有标识符字段）：

```json
{
  "grants": [{
    "grant_id": "22222222-2222-4222-8222-222222222222",
    "portal_viewer_id": "33333333-3333-4333-8333-333333333333",
    "fingerprint": "aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa",
    "status": "active",
    "record_version": 1,
    "expires_at": "2026-12-09T00:00:00.000Z",
    "display_name": "合成家長甲",
    "relationship_type": "other",
    "relationship_description": "合成親屬"
  }]
}
```

关系结束或资料缺失时，后三项都为 null。无权限仍为 HTTP 403、`{"error":{"code":"PORTAL_ACCESS_DENIED"}}`（统一拒绝），不包含姓名或存在性信息。

实际本机 HTTP 核验：L2 国际分类账号读取其合成案件既有 4 条授权，4 条都有三个新增键且姓名非空，没有 email/phone 字段；L1、L3 对同一案件均为上述 403。三个账号登录和 auth/me 均成功。未新建业务记录，未使用负责人的 Founder 登录；自动测试中的旧角色 Founder 只是一次性数据库的既有合成夹具。

## 四、10 项旧失败逐项核查

依据 BR-015（K12 试用等级与授权）、Y1（L2 可建学生）、Z1（顾问能看到自己建的学生）、BR-025（主要联系人交接）、BR-029（客户资料软删除）及已合并源码。这里的分类不把当前代码自动当成业务规则。

| 序号／原测试 | 已核实根因、处理与剩余范围 | 分类 |
| --- | --- | --- |
| 1 case-create-dev-http：direct_case_create_connect | 手工构造 actor 缺 capability 上下文；补真实 `buildAccessContext`。修相对跳转地址、同角色会话覆盖、旧开案请求/回执及旧入学类型；Founder's 允许建案场景明确为试用 Founder。继续执行在旧 `/api/v1/cases/options` 对显式试用账号得到 500：仓储 `assertCurrentWorkspaceActor(..., false)` 拒绝，错误未转为预期拒绝。保留严格 200 断言，不改产品。 | 过时夹具已修；另发现产品错误，保留失败 |
| 2 crm-05 deletion probe | 登录 Location 为相对路径，测试 `new URL(location)` 无基地址；改为传 baseUrl。有效关系不可删的 409、无回执/审计/消息增量全部保留并通过。 | 测试过时，已修 |
| 3 crm-student-create：STUDENT_CREATE_FORBIDDEN | 直接服务测试缺 access context，不是 L2 被禁建；补上下文后建档已成功。更新现行请求结构、政策版本、回执精确键；保留数据库事实比对。按 BR-025 旧主要联系人仍关联，交接应新建两关系版本、有效关系总数不变。继续遇到旧 Founder 搜索家长期待 403、实际 200，保留拒绝断言不放宽。 | 多层测试过时；权限断言冲突保留失败 |
| 4 crm-guardian-relationship-dev-http | 它导入同一个 CRM 整体用例，因此与上项同一根因、不是第二个产品建档错误；修改共享测试后同样停在旧 Founder 拒绝断言。 | 同上，保留失败 |
| 5 doc-01 baseline_seed | 写死 36 个生成文件，当前为 79；读取固定源常量并继续独立验证基线摘要/安装约束。补当前开案回执、主顾问赋值外键、pending_upload 精确键、区分两位顾问；历史 Data Reviewer 无有效请求身份仍被拒绝（401 而非旧 403）。按 BR-029 改旧 purge 夹具为软删除，保留删除后不可读期待；实际案件文件列表仍为 200，发现产品错误，保留失败。 | 过时夹具已修；产品错误未修 |
| 6 doc-02 runtime_preflight | 本机没有 `localstack/localstack:4.14.0` 与 `clamav/clamav:1.4.5-debian13-slim` 镜像，上传/扫描用例前置不满足。需获准准备对应本地服务镜像、队列/对象存储/扫描器后原命令执行；本票不下载、不改基础设施。 | 外部依赖缺失，保留失败 |
| 7 p2-be-04 candidate_list_create_500 | 旧夹具仍造旧学校 resolved 记录，与已合并的 078 新目录固定引用不符；只改测试为新目录合成学校、实际选项摘要及合法试用分类/建档人上下文。真实 HTTP 候选创建、审核、确认、目标、重放已通过。旧夹具触发23514被直抛500的产品映射问题另见下一节。 | 测试过时已修；另记录产品风险 |
| 8 staging root private RDS | 断言要求 web-runtime 内存在 runtime_to_private_postgresql，实际出站规则在 rds 模块 `application_postgresql`（main.tf:30），仍引用应用安全组。仅静态确认归属变化，未运行 Terraform，也未证明线上配置。按票只判断，测试和 infra 均不改。 | 断言过时，按票保留失败 |
| 9 staging-db tenant settings | 当前共享事务器设置7项上下文并在提交前检查约束、清理上下文；旧只期待组织/操作人。按 `modules/shared/infrastructure/db.ts`、已合并 `7045c82` 更新完整参数和执行顺序，不照抄查询结果。 | 测试过时，已修且通过 |
| 10 staging-db rollback | 当前回滚后显式 RESET；旧断言把 ROLLBACK 当末次调用。仍严格要求回滚、无COMMIT、完整清理和release。 | 测试过时，已修且通过 |

关于学生建档：BR-015 的 v69、v70 已允许 L2 建档和读取本人建档学生。现有 `one-role-baseline-postgresql` 实测输出 `l2_creator: pass`、本人读取/类别限制/L1创建/L3拒绝均通过。本票没有修改建档权限。

权限断言冲突不隐藏：CRM 当前基础 Founder 有 students.read 与 students.guardians.manage（`modules/access/domain/contract.ts:97`）；旧测试对它要求全部403。该测试是旧角色而非显式试用等级，不能只引用试用规则就扩大历史角色，且本票明令不放宽权限断言，因此未把403改200，也未改产品。其后尚未执行的断言不能声称通过。

## 五、产品问题与用户影响（本票不修）

1. **旧案件选项入口误报500**：一次性基线装好并设置显式试用 Founder 后，GET `/api/v1/cases/options` 可重现；测试严格期待200仍失败。`modules/cases/infrastructure/postgresql-workspace-repository.ts:393` 的试用读取开关默认false，`listOptions:121` 未启用；`app/api/v1/cases/route-contract.ts:63` 不映射仓储异常。当前新建界面走 intake-options（`components/crm/f2-contract.ts:219`），没有证据说日常新建界面都受影响；直接调用旧选项入口的合法试用账号会遇到错误。仍未到达的该大用例后续流程为 not_run。
2. **选校资料过期也可能500**：已实际复现旧夹具触发 `cases_candidate_list_items_pin_check`（固定学校引用校验），SQLSTATE23514，HTTP500。当前078迁移的选项校验会比较固定摘要，目录变化后旧选项可能触发同一分支；`modules/cases/infrastructure/postgresql-candidate-list-repository.ts:187–205` 对非领域异常记录后直抛。推断：真实顾问先读选项、学校随后变更、再提交旧摘要可能遇到500；本票未在负责人数据库制造该竞态，不能把这个推断写成真实用户已复现。没有放松固定引用校验。
3. **已软删学生的案件文件仍可列表读取**：一次性库保留合成案件/文件，把学生状态设为已软删除后，GET案件文件列表仍200，严格404断言失败。`modules/documents/infrastructure/postgresql-workspace-repository.ts:69–91,195–233` 的旧角色读取没有学生软删过滤；写入则检查 active。与 BR-029 已删除资料不可业务返回存在冲突。影响至少是旧顾问可读到该案件文件的元资料；并未验证文件字节下载或所有试用等级，不能扩写影响。夹具直接准备软删除状态，用于隔离读取检查，不表示允许在有未结案案件时业务软删除；真实删除流程的拦截不在这里取消。

## 六、修前修后完整验证

比较起点为 `f1511ca` 的独立临时工作树，修后为本报告对应应用提交。所有数据库测试自行建一次性 PostgreSQL，不连接负责人本地库作测试。核心组排除两个 ReactDOM 测试，后者在普通 Node 模式单跑。

| 组 | 起点 总/通过/失败/跳过 | 修后 总/通过/失败/跳过 |
| --- | --- | --- |
| 核心（unit/architecture/contract/migration） | 1008/1007/0/1 | 1010/1009/0/1 |
| 客户端渲染 | 19/19/0/0 | 19/19/0/0 |
| 常规 integration | 284/264/11/9 | 284/269/6/9 |
| typecheck | 通过 | 通过 |
| development 构建 | 通过 | 通过 |

起点这次实跑中的 CASE、CRM、登录等多项先停在临时 PostgreSQL 的版本检查/连接阶段，P2停在就绪超时；不能把本次起点日志伪称为已跑到上票记录的业务错误。后续隔离重跑才逐层核实上述根因。登录测试的偶发失败恢复不计代码修复。没有新增失败的结论限定为同组测试名称对照，不表示全部产品行为正确。

新增两个unit及一个嵌入真实基线用例的断言函数，单独命令4/4通过（含既有基线两个顶层测试）；真实断言覆盖两家长对应、另一案件不串读、结束关系null、无权不查姓名、错组织/错学生/缺关系null。缺查看人真实外键拒绝，另以模拟仓储验证列表null容错。

修后构建第一次漏传 GIT_SHA 被配置拒绝；未改配置，补齐与起点同类的本地构建身份后通过。两个 prebuild 都记录 skipped_non_production，未执行迁移。未改任何构建脚本或部署配置，不作远程部署安全结论。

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
VERCEL_ENV=development GIT_SHA=<被测提交号> NEXT_DEPLOYMENT_ID=local-guardian-label pnpm build
node --conditions=react-server --test --test-concurrency=1 tests/integration/one-role-baseline-postgresql.test.ts tests/unit/portal-guardian-label.test.ts
```

保留的not_run：五项历史结构用例要求显式 TEST_DATABASE_URL（case-schema、crm-schema、document-transfer-migration、identity-access-schema、outbox-audit）；两个P3-08 live要求独立admin/application连接；两个P3-BE-05要求指定隔离库/HTTP地址。保持上一票命令，未注入负责人库或远程地址。核心既有1项跳过为文档结构安装用例（需要 TEST_DATABASE_URL），保持原样。DOC-02由于依赖缺失没有进入上传扫描链路。未执行浏览器截图（本票为后端且报告分支只新增报告），本机HTTP证据不称为浏览器验收；未跑全仓库lint。未进行Claude交叉核对。

## 七、文件与收尾

新增：
- tests/unit/portal-guardian-label.test.ts
- tests/integration/portal-guardian-label-assertions.ts

修改：
- AGENTS.md
- app/api/v1/cases/[caseId]/portal-grants/handler.ts
- app/api/v1/cases/[caseId]/portal-grants/route.ts
- modules/crm/application/portal-read-port.ts
- modules/crm/infrastructure/postgresql-portal-read-adapter.ts
- modules/external-portal/application/repository-port.ts
- modules/external-portal/infrastructure/postgresql-repository.ts
- tests/integration/case-create-dev-http.test.ts
- tests/integration/crm-05-deletion-probe-dev-http.test.ts
- tests/integration/crm-student-create-dev-http.test.ts
- tests/integration/doc-01-case-document-dev-http.test.ts
- tests/integration/one-role-baseline-postgresql.test.ts
- tests/integration/p2-be-04-candidate-list-dev-http.test.ts
- tests/integration/staging-db.test.ts

文档仓库只新增本报告。不修改页面、组件、i18n、权限定义、数据库结构、迁移、依赖、认证或前端解码；未提交 ui-style-c/。没有删除或跳过测试，权限拒绝期待未改为允许。Data Reviewer 的401仍拒绝，软删除后的404期待更严格，均已单列理由。

收尾已核实：独立工作树已删除；容器只余 tianxing-local-postgres-1、卷只余 tianxing-local_tianxing_postgres_data；本票临时目录 /tmp/tx-guardian-label 已清理。开发服务已切回 rebuild/schools 的 f1511ca，本机 L3 登录303、auth/me 200、/today 200。应用仅保留原有未跟踪 ui-style-c/，未提交；没有清空或重装负责人数据库，没有非本地数据库连接、网站访问、爬虫或Founder验收。
