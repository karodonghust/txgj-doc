# 旧学校机制退出前依赖盘点（2026-11-27）

结论：**不能把“删除旧页面”当作整个退出。** 案件选校、申请目标、面试任务上下文和家长门户仍依赖旧学校身份或固定版本；新目录尚未接入这些读取。应先完成新目录到案件的引用契约与验证，再在同一次业务切换中撤下旧入口、审批与旧数据读取，历史迁移及必要留存不能整包删除。当前本地不存在已保存的候选名单、申请目标或任务学校引用，因此本机没有现存案件引用需要搬迁；这不是其他环境没有引用的证明。

```text
status: pass（只读调查已完成，不是退出实施或运行验收通过）
owner: architect
scope: 应用源码、文档与本地合成 PostgreSQL 只读查询；仅新增本报告
changed: 无应用改动；文档仓库新增本报告
not_run: 测试、构建、浏览器、接口调用、迁移、数据库写入、非本地环境检查
risks_or_stop_conditions: 学校取消全部审批待登记 v69；案件新引用契约尚未实现；额外一所临时学校的清理范围需确认
```

## 1. 依据与证据边界

- 应用只读起点 `rebuild/schools`（学校重建集成分支）`5a92e97`；未建应用分支。文档从 `origin/main`（文档主分支）`026f2bc` 新建 `codex/school-exit-survey`（退出调查分支）。最近实施报告为 `current-state-analysis/ui-standard-admin.2026-11-27.zh-CN.md:169` 的 Founder 只读验收；本地旧执行计划仍为八月记录，按票据与报告继续。
- 唯一业务基线仍为 BR-BASELINE-20261115-v68（学校字段归属与校址维护细节收口），见 `business-requirements/README.md:3`。BR-051（学校目录与数据变更）v61（重建范围、旧资料效力与责任归属）见 `50-schools.zh-CN.md:587`，v64 R2（第一类内部 12、19、20、21、22：旧机制随重建一起退出）见同文件 `:782`。五机制业务退出已决定，不再询问要不要退出。
- 项目负责人本票声明“学校模块取消所有审批，将登记 v69”，是最新决定，但当前文件没有这节；本票只记录待正式登记，不修改需求，也不扩大为取消案件候选名单的审核、家长确认或账号审批。BR-033（候选学校名单确认）仍见 `30-cases.zh-CN.md:64`；案件永久保留边界见 `:128`。
- 以下“核实”指静态源码或实际本地 SQL 结果；“推断/建议”不代表运行成功。全部源码位置相对应用仓库；需求、报告位置相对文档仓库。未访问真实网站、未读取非本地配置、未调用爬虫。报告只记录表名、计数和已公开于仓库的合成上下文，不输出业务记录明细。

## 2. 页面、接口与组件

### 2.1 页面清单（核实）

| 页面 | 用途与直接依赖 | 证据 |
| --- | --- | --- |
| `/schools` | 旧学校列表，评分/类型/审核筛选；通过旧目录客户端读数据库固定版本；嵌入临时学校建档面板 | `app/(erp)/schools/page.tsx:6,31,66,96,138`；`components/schools/ProvisionalSchoolsPanel.tsx:5` |
| `/schools/[schoolId]` | 旧合成视图详情、人工修改申请、学校审批和履历 | `app/(erp)/schools/[schoolId]/page.tsx:1`；`components/schools/SchoolDetail.tsx:4,7,28`、`SchoolChangeForm.tsx:3`、`SchoolReviewForm.tsx:3` |
| `/admin/schools` | 提交旧学校修改审核、覆盖版本对账 | `app/(erp)/admin/schools/page.tsx:18,39` |
| `/admin/crawler` | 旧抓取摘要、配置、审核队列、工单和审核决定 | `app/(erp)/admin/crawler/page.tsx:4`；`modules/schools/infrastructure/crawler/client.ts:18` |
| `/selector` | 基于文件快照的多条件筛选、比较、工单，不是案件正式候选名单 | `app/(erp)/selector/page.tsx:5,49,76,246`；`components/crawler/TicketModal.tsx:1` |
| `/dashboard`（含 loading） | 历史案件总览，调用仍被今日工作使用的案件投影接口，不能连接口一起删 | `app/(erp)/dashboard/page.tsx:54`、`loading.tsx:1`；`tests/integration/today-trial-levels-local.test.ts:29` |
| `/school-directory` | 新目录，独立手工维护及四张新表；不是上述旧学校读取的替身 | `app/api/v1/school-directory/route.ts:26,47`；`modules/schools/infrastructure/manual-directory-repository.ts:23,42` |

导航仍有 `/schools`、`/admin/schools`、`/admin/crawler` 定义（`components/layout/navigation-registry.ts:33,40,41`）；实际工作区菜单还有 `workspace-navigation.ts:27,67` 的过滤口径，不能只改旧 Sidebar 文件。`AppFrame.tsx:27` 排除了旧 crawler 内部外壳。新目录路径已有独立能力映射（`workspace-navigation.ts:50`）；**建议**切换导航复用新目录既有授权，不复用旧 `schools.read` 后宣称等级范围一致。角色定义本身不应随旧学校代码删除（`modules/access/domain/contract.ts:68,81,123`，及 R2 边界）。

### 2.2 接口清单（核实）

每行路径即源文件路径（从 `app/` 开始），行号指入口或服务调用。

| 源文件与行号 | 用途 / 数据来源 |
| --- | --- |
| `app/api/crawler/schools/route.ts:2` | GET 读取本地历史文件快照学校 |
| `app/api/crawler/summary/route.ts:2` | GET 文件快照健康、数量、评分摘要 |
| `app/api/crawler/review-queue/route.ts:2` | GET 文件快照审核队列 |
| `app/api/crawler/config/route.ts:2` | 读取/保存旧抓取配置 |
| `app/api/crawler/tickets/route.ts:2` | 工单读取、创建、更新，校验旧 school key（来源学校键） |
| `app/api/crawler/review-decisions/route.ts:2` | 旧审核决定读取/保存 |
| `app/api/cases/route.ts:8`、`app/api/cases/options/route.ts:7` | 历史案件入口已隔离：先认证授权，再返回冲突；当前没有学校查询，不是正式选校链路 |
| `app/api/v1/schools/route.ts:13` | 旧学校目录，包括旧快照合成值 |
| `app/api/v1/schools/options/route.ts:13` | 案件候选学校选项，当前活动快照＋批准覆盖＋固定版本 |
| `app/api/v1/schools/provisionals/route.ts:12,26` | 旧临时学校列表与建档，写旧身份表和临时表 |
| `app/api/v1/schools/[schoolId]/resolved/route.ts:1` | 旧固定视图读取；服务端合成视图 |
| `app/api/v1/schools/[schoolId]/change-requests/route.ts:12,29` | 旧修改历史读取与变更申请 |
| `app/api/v1/schools/[schoolId]/overlays/[overlayRevisionId]/disables/route.ts:22` | 停用旧已批准覆盖 |
| `app/api/v1/admin/schools/change-requests/[changeRequestId]/reviews/route.ts:1` | 审批旧修改申请并留回执 |
| `app/api/v1/admin/schools/[schoolId]/overlays/[overlayRevisionId]/reconciliations/route.ts:15` | 旧覆盖对账 |
| `app/api/v1/test-fixtures/schools/route.ts:15` | 测试用：创建旧已解析学校版本，**会写入**；本票未调用 |
| `app/api/v1/cases/[caseId]/school-targets/route.ts:1`及下属 transitions、outcomes、interview-invitations 的 `route.ts:1` | 正式申请目标、流转、结果、面试，不应作为旧学校入口整体撤销；内部读取需换接 |
| `app/api/v1/cases/[caseId]/candidate-lists/` 下路由 | 正式候选名单版本、审核与家长确认；学校 pin（固定引用）契约需换接，案件行为保留；客户端证据 `components/cases/candidate-list-client.ts:155,204,229,258` |

**两个不同旧来源不可混为一谈**：旧 `/schools` 走 PostgreSQL；`/selector` 与 crawler 摘要走 `data/crawler-source/latest` 文件（`modules/schools/infrastructure/crawler/server.ts:5,101`）。crawler 配置/工单/决定的历史适配器使用 Neon 库及 `DATABASE_URL`，读取前可能执行 `CREATE TABLE IF NOT EXISTS`（`crawler/db.ts:3,15,31,107`）。本票没有调用、没有连接，也未能确认非本地表是否存在或有数据。

### 2.3 模块依赖边界（核实）

| 模块/组件 | 承担内容与退出注意点 | 证据 |
| --- | --- | --- |
| schools/client、server 根入口及 infrastructure 的 directory/resolved/change/provisional/review 客户端与仓储 | 旧列表、合成值、修改申请、审核；不能整目录删除，因为同模块还有新目录与跨模块读取 | `modules/schools/client.ts:1`、`server.ts:1`；`postgresql-directory-repository.ts:31,39`、`postgresql-change-repository.ts:23,90`、`postgresql-review-repository.ts:30,51` |
| schools/application/service、governance-service、resolved-view、domain/resolver | 旧补充、审核、覆盖合成、固定版本；旧角色边界仍在 | `service.ts:177,246`、`governance-service.ts:1`、`resolved-view.ts:75,120`；部分旧 runtime 本身仍抛不可用，不能声称全链路在运行（`resolved-view-runtime.ts:17`） |
| schools/crawler-client、crawler-server；infrastructure/crawler | 文件验证、warning 回执、规范化评分、工单/配置 | `crawler-server.ts:3`；`crawler/snapshot.ts:112,169,243`、`crawler/server.ts:20,64,121`、`crawler/db.ts:31` |
| cases/CandidateListWorkspace、SchoolTargetsPanel、InterviewInvitationsPanel | 正式名单、目标、面试 UI；保留业务，替换学校数据适配 | `components/cases/candidate-list-client.ts:162`、`SchoolTargetsPanel.tsx:30`、`InterviewInvitationsPanel.tsx:27,114` |
| 新目录 manual-directory、directory-structure 及其仓储 | 保留，不使用旧快照来补新目录空值 | `modules/schools/infrastructure/manual-directory-repository.ts:23`、`directory-structure-store.ts:87` |

## 3. 案件及其他模块读取依赖（核实）

| 功能 | 实际学校来源/关联表 | 证据与直接删除的后果（后果为推断） |
| --- | --- | --- |
| 候选学校选择 | `schools_snapshots` 活动版本、`schools_overlay_revisions` 已批准版本、`schools_resolved_revisions`、`schools_schools`、`schools_snapshot_records` | `postgresql-school-options-repository.ts:51`；客户端 `candidate-list-client.ts:162,448` 强制解析版本 ID 和摘要；只换 URL 不换返回契约会解码失败 |
| 候选名单保存/历史 | `cases_candidate_school_list_items` 保存 school_id、pinned_resolved_revision_id、摘要，外键到旧解析版本；名单版本函数校验 | `modules/cases/application/candidate-list-service.ts:174,318`；`postgresql-candidate-list-repository.ts:49`；`postgresql-candidate-list-query-repository.ts:124`；删旧版本会被外键拒绝 |
| SchoolTarget（申请目标）选择、显示、创建 | 旧解析服务＋`cases_school_targets` 固定版本；展示联旧学校身份和版本内容 | `postgresql-school-target-repository.ts:90,139,179,262`；`:284` 缺引用时拒绝；数据库函数也需要换接，不能只改页面 |
| 面试及派生任务 | 面试页从申请目标得到学校名称；面试任务事实直接联旧版本与旧身份 | `InterviewInvitationsPanel.tsx:27,114`；`modules/cases/infrastructure/postgresql-interview-task-request-facts.ts:20`；直接删后任务事实读取失败 |
| 今日工作、旧 dashboard | 计数 `cases_school_targets`，不直接查学校主表；依赖目标能够继续创建/流转 | `modules/operations/infrastructure/postgresql-case-dashboard-repository.ts:187`；只删 `/dashboard` 不等于删共用 `/api/v1/dashboard/cases` |
| 任务列表、详情、完成事件 | `tasks_tasks.school_target_id` → 案件目标；现有列表读任务标题/摘要，不直接读新旧学校主表 | `modules/tasks/infrastructure/postgresql-workspace-repository.ts:281`、`postgresql-p3-read-repository.ts:60`、`postgresql-completion-facts.ts:17`；不能删目标外键来“解除依赖” |
| 案件结果 | `cases_case_outcomes.school_target_id` 外键到目标 | SQL B；目标被删除将影响结果留存 |
| 家长门户 | 案件候选项目/目标＋旧学校主表标签 | `modules/cases/infrastructure/postgresql-portal-read-adapter.ts:22`；`modules/schools/infrastructure/postgresql-portal-read-adapter.ts:10`；需同步换名称读取，否则新学校引用显示缺失 |

新目录四表没有来自案件的外键，见 SQL B。**不迁移旧值、不自动按名称认领身份、不把学校免审批扩大为取消候选名单的家长确认**，均是现行边界，不是待定选择。

## 4. 数据库盘点与只读结果

2026-11-27 本机容器 `tianxing-local-postgres-1`，仅发布 `127.0.0.1:5432`，数据库 `tianxing`。首次用 postgres 被既有 NOLOGIN（禁止登录）规则拒绝；随后用 `tianxing_app` 执行 `BEGIN READ ONLY` / `ROLLBACK`。未更改权限、未禁用行级安全。初次未设置组织时看到的 0 是行级过滤结果，已废弃；以下为设置仓库合成组织、有效 L1（全部业务等级）上下文并确认目录访问函数为 true 后的结果。组织计数为 1。

### 4.1 表及行数（SQL A，含软删除记录）

| 表 | 用途 | 行数 |
| --- | --- | ---: |
| schools_schools | 旧学校身份 | 4 |
| schools_snapshots | 旧导入版本（当前 active 1） | 1 |
| schools_snapshot_records | 旧逐校快照 | 3 |
| schools_overlay_revisions | 旧人工覆盖/审批版本 | 0 |
| schools_overlay_fields | 覆盖字段 | 0 |
| schools_overlay_review_queue | 对账/审核队列 | 0 |
| schools_resolved_revisions | 固定合成版本 | 0 |
| schools_provisional_records | 旧临时建校 | 1 |
| schools_change_review_receipts | 审核回执 | 0 |
| schools_directory_schools | 新学校主体 | 5 |
| schools_directory_campuses | 新校址（含逻辑删除） | 11 |
| schools_directory_field_modes | 共用/分开模式 | 55 |
| schools_directory_history | 新逐字段履历 | 214 |
| cases_candidate_school_list_versions | 案件候选名单版本 | 0 |
| cases_candidate_school_list_items | 案件候选学校条目 | 0 |
| cases_school_targets | 申请目标 | 0 |
| cases_school_target_assignments | 申请目标分工 | 0 |
| cases_school_target_transition_facts | 申请流转事实 | 0 |

`tasks_tasks` 非空学校目标引用为 **0**。临时学校中没有快照对应的为 **1**，故当前是“3 所快照学校＋1 所临时学校”，不是只有历史票据所说的 3 所。没有查看/搬运记录正文。`crawler_tickets`、`crawler_review_decisions`、`crawler_config`、`crawler_runs` 在本地目录中**不存在**，不能写成远程也是 0；它们是历史适配器声明的四表（`crawler/db.ts:36,50,60,69`）。

### 4.2 外键、策略、视图、函数（SQL B/C）

- **跨模块直接引用**只有两条指向旧学校表族：`cases_targets_pinned_resolution_fk`（申请目标固定版本外键）及 `cases_candidate_list_items_pin_fk`（候选名单固定版本外键），均按版本 ID＋组织＋学校引用 `schools_resolved_revisions`。没有案件外键直接指新目录。
- 旧表内部：快照记录→旧学校/快照；覆盖版本→旧学校/快照/用户（申请、批准、停用）；覆盖字段/审核队列→覆盖版本，队列另引处理用户；解析版本→旧学校/快照/覆盖；临时学校→旧学校/创建用户；审核回执→覆盖/解析版本/审核用户。旧学校和快照均引用组织。证据 SQL B 的外键定义及 `db/migrations/202608022030_004_expand_school_overlay.sql:1,20,43,79,166,192,243`。
- 新表内部：校址和字段模式→新学校；履历→新学校/校址/操作用户；新学校→组织。保持原样，见 `db/migrations/202611150010_076_expand_school_directory_structure.sql:1`、SQL B。
- **间接引用链**：目标→名单条目/版本，条目→目标；目标与指派互相约束，流转事实→目标；案件结果与任务→目标。名单版本还自引前版。SQL B 返回 11 条指向案件学校表族的外键，不能依靠删除顺序或 CASCADE（级联删除）跳过业务留存。
- 13 张学校表全部开启并强制 RLS（行级安全）；9 张旧表使用 `tianxing_tenant_boundary`（组织边界策略），4 张新表使用 `schools_directory_maintenance`（目录维护策略），均为 ALL；旧策略校验组织，新策略另检查有效试用成员。移除学校审核不等于移除组织/成员隔离。证据 SQL C。
- `public` schema（公共结构空间）中，没有定义包含 `schools_` 的普通视图，物化视图也无此依赖，见 SQL C；不据此推断没有应用层“视图”或动态查询。
- 旧函数 10 个：`schools_reject_immutable_delete`、`schools_validate_school_write`、`schools_validate_snapshot_write`、`schools_validate_snapshot_record_write`、`schools_validate_overlay_field_write`、`schools_validate_review_queue_write`、`schools_validate_overlay_approval`、`schools_validate_resolution_pin`、`schools_validate_resolved_revision_write`、`schools_validate_change_review_receipt`。它们分别保护删除、身份、快照、字段、审核、批准、固定引用与回执；`cases_school_targets` 自身挂有 resolution_pin 触发器。证据 SQL C，以及上述旧迁移 `:290,302,326,372,387,416,445,569,602`；审核回执迁移 `202609190150_072_record_school_change_reviews.sql:1`。
- 案件跨模块函数 3 个：`cases_create_candidate_list_version`、`cases_create_candidate_list_version_v2`、`cases_create_candidate_school_target`；须评估引用契约更换，不按“学校函数”字符串整批删。新目录函数 7 个：`schools_directory_check_shape`、`schools_directory_history_guard`、`schools_directory_member_allowed`、`schools_directory_mode_guard`、`schools_directory_no_delete`、`schools_directory_valid_fields`、`schools_directory_write_guard`，全部保留。SQL C 共检出 20 个相关函数、29 个非系统触发器；其中 12 个触发器属于新目录。

### 4.3 实际查询口径（可复查，不是执行授权）

通过 `docker exec -i tianxing-local-postgres-1 psql -U tianxing_app -d tianxing -X -v ON_ERROR_STOP=1` 执行。组织值来自 `modules/identity/infrastructure/local-synthetic-principals.ts:3`；只设置事务上下文，不更新表。没有登录任何浏览器账号。

```sql
-- A：上下文与计数；以下仅本地合成组织。
BEGIN READ ONLY;
SET LOCAL app.organization_id='51000000-0000-4000-8000-000000000001';
SELECT set_config('app.actor_user_id',
 (SELECT user_id::text FROM access_trial_members
  WHERE level='l1' AND status='active' LIMIT 1),true) IS NOT NULL;
SELECT schools_directory_member_allowed();
SELECT format('SELECT %L AS table_name,count(*) FROM %I.%I;',
 tablename,schemaname,tablename) FROM pg_tables
 WHERE tablename LIKE 'schools_%' OR tablename LIKE 'cases_%school%'
 OR tablename LIKE 'crawler_%' ORDER BY tablename \gexec
SELECT count(*) FROM tasks_tasks WHERE school_target_id IS NOT NULL;
SELECT status,count(*) FROM schools_snapshots GROUP BY status;
SELECT count(*) FROM schools_provisional_records p WHERE NOT EXISTS
 (SELECT 1 FROM schools_snapshot_records s WHERE s.school_id=p.school_id);
SELECT count(*) FROM access_organizations;
ROLLBACK;
-- B：目录元数据，两组分别执行于只读事务。
SELECT conrelid::regclass AS source,confrelid::regclass AS target,
 conname,pg_get_constraintdef(oid) FROM pg_constraint WHERE contype='f'
 AND (confrelid::regclass::text LIKE 'schools_%'
 OR conrelid::regclass::text LIKE 'schools_%') ORDER BY 1,2;
SELECT conrelid::regclass AS source,confrelid::regclass AS target,
 pg_get_constraintdef(oid) FROM pg_constraint WHERE contype='f'
 AND (confrelid::regclass::text LIKE 'cases_%school%'
 OR conrelid::regclass::text LIKE 'crawler_%');
-- C：同样使用只读事务。
SELECT tablename,rowsecurity FROM pg_tables WHERE tablename LIKE 'schools_%';
SELECT n.nspname,c.relname,c.relrowsecurity,c.relforcerowsecurity FROM pg_class c
 JOIN pg_namespace n ON n.oid=c.relnamespace
 WHERE c.relname LIKE 'schools_%' AND c.relkind='r';
SELECT tablename,policyname,cmd,qual,with_check FROM pg_policies
 WHERE tablename LIKE 'schools_%';
SELECT viewname FROM pg_views WHERE schemaname='public'
 AND definition LIKE '%schools_%';
SELECT schemaname,matviewname FROM pg_matviews WHERE definition LIKE '%schools_%';
SELECT p.proname FROM pg_proc p JOIN pg_namespace n ON n.oid=p.pronamespace
 WHERE n.nspname='public' AND (p.proname LIKE '%school%' OR p.prosrc LIKE '%schools_%');
SELECT c.relname,t.tgname,p.proname FROM pg_trigger t
 JOIN pg_class c ON c.oid=t.tgrelid JOIN pg_proc p ON p.oid=t.tgfoid
 WHERE NOT t.tgisinternal AND (c.relname LIKE 'schools_%'
 OR p.proname LIKE '%school%' OR p.prosrc LIKE '%schools_%');
```

## 5. 直接移除的影响与测试依赖

下表为**源码支持的风险推断**，没有通过删除文件、运行测试或浏览器制造故障。

| 直接删除对象 | 会受影响的功能/页面 | 必须保留或调整的测试证据 |
| --- | --- | --- |
| 旧学校选项接口与 resolved 服务 | 案件详情候选学校、applications 子页、申请目标创建/显示、面试校名及任务上下文 | `tests/unit/cases/candidate-list-client.test.ts:1`、`school-target-client.test.ts:1`；`tests/integration/postgresql-school-target-repository.test.ts:19`、`school-target-workflow.test.ts:1`；`tests/contract/p2-be-04-candidate-list-routes.test.ts:1` |
| 旧学校详情/修改/审批路由及组件 | 旧列表详情、旧学校审核管理；这些预期退出，但测试不能未经分类一删了事 | `tests/integration/trial-school-review-ui-assertions.ts:7,37`、`trial-school-change-form-assertions.ts:1`、`trial-school-review-http-assertions.ts:1`、`school-change-workflow.test.ts:1`、`school-governance-workflow.test.ts:1`；新目录权限/冲突/履历测试替代业务保护，旧审批专属断言退役 |
| 旧临时学校接口 | 旧 `/schools` 内建档面板 | `tests/integration/trial-provisional-school-browser-assertions.ts:5`、`trial-provisional-school-assertions.ts:1`；新目录手工维护另有覆盖，不把旧审批改成新默认 |
| crawler 文件解析、配置/工单服务、TicketModal | selector、admin/crawler；历史文件验证与快照测试导入失效 | `tests/unit/crawler/snapshot-manifest.test.ts:1`；`modules/schools/infrastructure/crawler/client.ts:18`；保留归档证据，不让它继续进入新业务读取 |
| 两个旧 `/api/cases` 兼容路由 | 已禁用入口的稳定拒绝契约从 409 变为路由不存在；不影响已迁移正式 API 的结论仅为源码推断 | `tests/contract/case-flow-route.test.ts:95`、`tests/integration/case-create-dev-http.test.ts:1825`；它们不是学校旧机制，不建议借本票整包删除 |
| `/dashboard` 连同共用 dashboard API | 今日工作及试用等级读取会受损 | `tests/integration/today-trial-levels-local.test.ts:29`、`case-dashboard-projection.test.ts:1`；只退旧页面，保留今日工作接口与投影 |
| 旧学校表/固定引用函数 | 名单/目标外键失败，面试任务上下文读取失败，门户校名缺失 | `tests/migration/school-target-candidate-boundary.test.ts:1`、`p2-be-04-candidate-list-case-flow-boundary.test.ts:1`、`p3-be-05-school-target-task-boundary.test.ts:1`；`tests/integration/portal-repository-contract.test.ts:1`、`portal-api-routes.test.ts:1` |
| 删除共享角色、公共模块入口或路径授权 | 学校之外账号兼容行为、路由拒绝与模块边界 | `modules/access/domain/contract.ts:123`，R2 明确禁止扩大角色删除；需定向访问控制及架构检查，不能把旧学校目录连同公共入口一起删 |

还需在正式票中检查 seed（合成数据初始化）与测试夹具：`scripts/db/seed-local-release1.ts:316,329,339` 仍创建旧三校及快照；`app/api/v1/test-fixtures/schools/route.ts:15` 会补旧解析版本；不更换这些来源，删库重装或测试会再次制造旧链路。历史迁移不能修改；新的纠正迁移、基线生成与本地重装步骤应另行授权。不存在“当前目标表为空，所以可以不改代码约束”的结论。

## 6. 建议拆除步骤与回滚

建议 **5 步**，可拆成实施票，但步骤 2 的准备不作为新旧并读的正式交付；步骤 3 必须在依赖全部接通后作为同一次业务切换，满足 R2“随重建一起退出”。各步均待另票放行，本票不执行。

| 步骤 | 改什么 / 是否需迁移 | 完成后的可用性验证（未来执行） | 回滚与停止点 |
| --- | --- | --- | --- |
| 1. 冻结退出边界及引用契约 | 先登记学校全部免审批决定，明确候选名单审核/家长确认不受影响；定义新目录学校稳定 ID 与案件选择时资料版本的交接。设计新固定引用而不复用旧快照审批门槛；暂不改数据 | 对照未取代规则、案件固定引用要求、学校恢复不改变已有引用；逐条审查新老字段语义 | 文档可撤回修订；不自动认领旧/新学校，不以名称匹配补映射；业务缺口停止，不以设计文档作授权 |
| 2. 接通案件、面试、门户与任务事实 | 新目录选项读取；名单项/目标写入和读取新引用；同步客户端解码、SQL 三个命令函数、外键与校验触发器、门户标签。需要追加迁移，保护组织和固定版本；不删除旧表，不把旧资料填进新表 | 本地合成建校→候选名单→既有审核/家长确认→目标→申请/面试任务→结果/门户；修改或恢复目录后固定引用不变；拒绝/冲突/隔离仍有效 | 未产生新业务写入前可退应用及新增结构；已有新引用后不得简单回旧代码或删新列，应暂停新增、保留新记录并前向修复。没有可逆的数据丢弃承诺 |
| 3. 原子业务切换与入口退出 | 导航「學校資料」指新目录；移除旧学校列表/详情、学校审批管理、crawler、selector、旧 dashboard 页面；关闭其专属旧 API/后台调用，保留今日工作投影及正式案件 API；不触碰共享角色语义 | 四等级打开新目录和已有授权案件；新目录选入候选可用；旧页面不再提供旧资料；今日工作/任务/门户正常；全局源码导入、导航和请求路径扫描无旧业务回落 | 若接缝未跑通不得切换；本地未交付时可撤回切换提交，但不得将旧业务重新上线作为违反已确认规则的常态回滚。若新写入已发生，保持数据并修复新链路 |
| 4. 独立清理获批的本地合成旧学校 | 三所指定合成学校的清除必须独立成步；当前额外临时学校另决。处理旧快照、解析/覆盖等保护及引用前先重跑计数。本地当前没有名单/目标/任务引用，不需重绑；新目录 5 校及履历不在清理范围。必要时追加精确纠正迁移，不修改历史迁移，不级联删除案件 | 清理前后逐表/引用计数；新目录、案件、任务仍可读取；重装脚本不重新生成被退役的旧学校输入；归档原件仍在且不可见 | 不可逆内容应有另票确认及本地备份/恢复演练。出现新引用即停止本清理分支，不能把今日计数当日后保证；不把三校授权扩大到新目录或整库重装 |
| 5. 收紧废弃结构与留存证据 | 退出专属仓储/接口导出/旧测试，更新工程记录与合成初始化；评估旧表是否仅需归档留存和撤销业务写入，而非物理 DROP。追加迁移处理不再使用的授权/函数/触发器，不动其他模块隔离。旧文件、历史迁移及适用的引用证据保留 | 漂移/基线/架构/类型与新链路完整本地测试；归档可核对但不在产品回落；不存在残留调用旧 Neon 适配器的可达业务入口 | 删除结构前必须证明零调用、零外键依赖与留存要求已满足；未证明则保留不可达的留存结构。结构回退需要同版本数据恢复演练，不能声称一次代码回退即可 |

**引用切换说明**：不是把旧学校 ID 改成新学校 ID。选项、名单项、目标的读写、固定版本校验、任务事实和门户标签必须一起换接；新引用保留选定当时的学校事实，不让目录后续修改静默改变申请。固定版本具体用不可变记录还是其他受保护表示是实现设计，须证明其满足既有规则，不应让负责人替技术实现二选一。目前本地名单/目标为 0，真实查询没有待重绑对象；不需要人为复制三所旧学校建立映射。若实施时出现非零历史引用，既有保留/固定引用规则先适用，不能推定清除或自动对应获准。

## 7. 真正需要负责人决定的事项

仅 **1 项业务选择**，不重问已经确认的免审批、五机制退出、三校清除或旧资料不承接。

**额外一所临时学校是否纳入独立的本地合成数据清理？** 核实依据：SQL A 显示旧学校 4、快照记录 3、临时学校 1 且无快照；v61 的精确清除授权只覆盖原三所（`50-schools.zh-CN.md:587,612`）。

- 选项一：先保留该临时记录，只关闭它的旧业务入口，另确认留存/清理范围。
- 选项二：负责人明确把这所额外本地合成临时学校纳入独立清理票；清理前再次核对来源与引用，不扩展到其他数据。
- **推荐选项二**，便于本地彻底结束旧链路，也避免未来测试继续误用它；在得到确认前按选项一保留。推荐不是本票执行授权。本票未读取其正文逐字段确认来源，正式清理还须按负责人指定的合成对象核对。

不是新业务选择的前置：v69 应先正式登记；新引用结构和 SQL 迁移设计须由实施方提供并验证；候选名单确认规则继续适用；第 4 步独立清理仍需执行时放行。以上均不通过本报告自动放行。

## 8. 未能确认与交接

- 未能确认远程环境是否有旧学校/候选/目标引用，未连接，不把本机计数外推。
- 未能确认历史 Neon crawler 四表的实际存在、数量及外部消费者；只确认代码声明，本地没有这些表。未读远程配置、未调用会自动建表的 API。
- 未能确认前端实际可用状态、已列测试会具体失败多少项；本票按要求不运行浏览器、测试和构建。源码中的不可用 runtime 与旧入口拒绝只能证明代码事实。
- 主要读取范围：需求 README、学校与案件规则；最近管理页报告；应用工程路由；全部列出的页面/接口、schools/cases/tasks/operations 仓储、门户适配器、学校迁移、初始化与相关测试引用。旧本地计划作为差异记录，没有更新它。
- 主代理完成全部只读盘点与报告写入；本票属于架构调查，没有跨角色实现写入。未操作应用 Git 分支/暂存/提交，应用仅既有未跟踪 `ui-style-c/`；文档仅新增本报告。没有数据库写入、权限变更、清理、抓取、真实网站访问、合并或部署。
