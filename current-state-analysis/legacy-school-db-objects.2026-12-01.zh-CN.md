# 旧学校数据库对象摸底（2026-12-01）

status: partial
owner: architect
scope: 一次性PostgreSQL当前基线系统目录与仓库只读核对
changed: 无结构、迁移、业务代码或负责人数据写入；只新增本报告。
not_run: 负责人本地库行数，连接权限拒绝；任何拆除、远程连接、生产验证。

结论先行：旧学校9张表不再承担现行业务读取，但仍被历史安装基线、脚本和测试引用，不能直接删源码或整组学校函数。尤其 `schools_validate_resolution_pin`（固定学校引用校验）虽沿用旧名，当前已改为校验新目录引用，案件申请目标仍依赖它。新目录5张表（含不可变引用）及其函数、触发器不能纳入旧机制拆除。

依据 BR-051（学校目录与数据变更）的旧机制退出与历史资料保留规则。本票只是依赖盘点，不授权删除历史或执行升级。核对基点应用 `86f9c64`；本票新增任务说明不改变学校对象。

## 1. 取得证据的方法与限制

在独立临时容器 tx-manual-survey（PostgreSQL17、随机回环端口、tmpfs）以仓库 verifyCommittedOneRoleBaseline / executeOneRoleBaselineRun 安装当前78源基线；无数据seed、无负责人库写入。安装后以系统目录查出14个学校关系（全为表，无视图）、23个直接含学校依赖的函数、31个显式触发器、14条策略、29条学校相关外键。计数包括新目录及仍使用的案件函数，不能把这个集合全部叫旧对象。查询范围不包含PG内部自动生成的外键触发器（其依赖在外键表列出）。

下面“仅测试／脚本使用”表示当前 app/modules/workers 路径扫描未找到活跃业务入口，而不是数据库对象完全不存在依赖。PL/pgSQL 的运行时SQL不一定记录完整 pg_depend，故同时查函数正文与源码；无法证明任意外部调用者不存在，不能把未命中称为绝对无人使用。

负责人库尝试在只读事务中读取各表 count(*)，使用本机容器现有 postgres 角色连接，实际返回 `FATAL: role "postgres" is not permitted to log in`。按票据权限受限即停止，不改角色、不换用高权手段；下表负责人库行数全部 not_run，不能把空白说成0。未输出任何业务内容。

只读计数语句形式：`BEGIN READ ONLY; SELECT '<表名>' AS table_name,count(*)::bigint AS rows FROM "<表名>"; ROLLBACK;`，表名取下面14表白名单。连接在执行查询前已拒绝。

## 2. 表与用途（按依赖由下游到上游）

| 表（中文标签） | 使用状态 | 删除会失去什么／引用 | 证据 |
| --- | --- | --- | --- |
| `schools_change_review_receipts`（旧变更复核回执） | 只有测试或脚本使用；关联的旧保护仍在数据库生效 | 旧复核决定、前值／有效版本证据 | `db/migrations/202609190150_072_record_school_change_reviews.sql:196` |
| `schools_overlay_fields`（旧人工覆盖字段） | 只有测试或脚本使用；关联的旧保护仍在数据库生效 | 旧逐字段人工值 | `modules/schools/infrastructure/postgresql-resolved-view-transaction.ts:175`；`db/migrations/202609190150_072_record_school_change_reviews.sql:87`；`tests/unit/schools/resolver.test.ts:411` |
| `schools_overlay_review_queue`（旧审核队列） | 只有测试或脚本使用；关联的旧保护仍在数据库生效 | 旧审核状态与处理人 | `db/migrations/202608022030_004_expand_school_overlay.sql:663`；`tests/unit/schools/resolver.test.ts:412` |
| `schools_resolved_revisions`（旧合成版本） | 只有测试或脚本使用；关联的旧保护仍在数据库生效 | 旧抓取与人工覆盖组合后的不可变内容 | `modules/schools/infrastructure/postgresql-resolved-view-transaction.ts:90`；`db/migrations/202609190150_072_record_school_change_reviews.sql:199`；`tests/integration/postgresql-school-target-repository.test.ts:110` |
| `schools_provisional_records`（旧临时学校） | 只有测试或脚本使用；关联的旧保护仍在数据库生效 | 旧人工临时学校来源资料 | `db/migrations/202609190130_070_expand_provisional_school_intake.sql:40` |
| `schools_overlay_revisions`（旧覆盖版本） | 只有测试或脚本使用；关联的旧保护仍在数据库生效 | 旧审批、停用及覆盖版本历史 | `modules/schools/infrastructure/postgresql-resolved-view-transaction.ts:174`；`db/migrations/202609190150_072_record_school_change_reviews.sql:199`；`tests/unit/schools/resolver.test.ts:410` |
| `schools_snapshot_records`（旧快照记录） | 只有测试或脚本使用；关联的旧保护仍在数据库生效 | 旧抓取原始学校记录与校验信息 | `modules/schools/infrastructure/postgresql-resolved-view-transaction.ts:153`；`db/migrations/202608022030_004_expand_school_overlay.sql:655`；`scripts/db/seed-local-release1.ts:338` |
| `schools_snapshots`（旧快照批次） | 只有测试或脚本使用；关联的旧保护仍在数据库生效 | 旧批次、摘要及激活记录 | `modules/schools/infrastructure/postgresql-resolved-view-transaction.ts:150`；`db/migrations/202608022030_004_expand_school_overlay.sql:651`；`scripts/db/seed-local-release1.ts:305` |
| `schools_schools`（旧学校身份） | 只有测试或脚本使用；关联的旧保护仍在数据库生效 | 旧学校稳定身份与来源键 | `modules/schools/infrastructure/postgresql-resolved-view-transaction.ts:139`；`db/migrations/202609190130_070_expand_provisional_school_intake.sql:43`；`scripts/db/seed-local-release1.ts:315` |
| `schools_directory_references`（新目录固定引用） | 仍在使用 | 现行业务事实或固定引用，暂不可拆 | `modules/cases/infrastructure/postgresql-candidate-list-query-repository.ts:129`；`db/migrations/202611280010_078_case_directory_references.sql:311`；`tests/integration/school-directory-structure-postgresql.test.ts:112` |
| `schools_directory_history`（新目录履历） | 仍在使用 | 现行业务事实或固定引用，暂不可拆 | `modules/schools/infrastructure/directory-structure-store.ts:87`；`db/migrations/202611150010_076_expand_school_directory_structure.sql:198`；`tests/integration/school-directory-structure-postgresql.test.ts:27` |
| `schools_directory_field_modes`（新目录字段共用方式） | 仍在使用 | 现行业务事实或固定引用，暂不可拆 | `modules/schools/infrastructure/directory-structure-store.ts:35`；`db/migrations/202611160010_077_open_school_directory_maintenance.sql:28`；`tests/integration/school-directory-structure-postgresql.test.ts:28` |
| `schools_directory_campuses`（新目录校址） | 仍在使用 | 现行业务事实或固定引用，暂不可拆 | `modules/schools/infrastructure/directory-structure-store.ts:43`；`db/migrations/202611150010_076_expand_school_directory_structure.sql:197`；`tests/integration/school-directory-structure-postgresql.test.ts:29` |
| `schools_directory_schools`（新目录学校） | 仍在使用 | 现行业务事实或固定引用，暂不可拆 | `modules/schools/infrastructure/directory-structure-store.ts:29`；`db/migrations/202611150010_076_expand_school_directory_structure.sql:197`；`scripts/db/seed-local-trial-demo.ts:95` |

所有表负责人库行数：not_run（权限拒绝）。一次性库未seed，空表计数不代表负责人库状态。

## 3. 函数、触发器、策略和外键

逐个函数列于下表。沿用旧名的固定引用校验必须保留；两个候选名单命令与捕获函数是现行案件使用。旧守卫虽然无活跃页面入口，仍被旧表触发器调用，不能称为无人使用。

| 函数（签名即系统目录标识） | 状态 | 证据 |
| --- | --- | --- |
| `cases_capture_directory_references(jsonb)`（现行学校／案件约束） | 仍在使用 | `db/migrations/202611280010_078_case_directory_references.sql:240`；`tests/integration/school-directory-structure-postgresql.test.ts:98` |
| `cases_create_candidate_list_version(uuid,uuid,uuid,bigint,text,text,jsonb,timestamp with time zone)`（现行学校／案件约束） | 仍在使用 | `modules/cases/infrastructure/postgresql-candidate-list-repository.ts:44`；`db/migrations/202608280010_052_complete_application_task_delivery.sql:251`；`scripts/db/apply-production-uat-migration-052.ts:9` |
| `cases_create_candidate_list_version_v2(uuid,uuid,uuid,bigint,text,text,jsonb,timestamp with time zone)`（现行学校／案件约束） | 仍在使用 | `modules/cases/infrastructure/postgresql-candidate-list-repository.ts:44`；`db/migrations/202608280010_052_complete_application_task_delivery.sql:251`；`scripts/db/apply-production-uat-migration-052.ts:11` |
| `schools_directory_check_shape()`（现行学校／案件约束） | 仍在使用 | `db/migrations/202611150010_076_expand_school_directory_structure.sql:198`；`tests/integration/school-directory-structure-postgresql.test.ts:31` |
| `schools_directory_history_guard()`（现行学校／案件约束） | 仍在使用 | `db/migrations/202611150010_076_expand_school_directory_structure.sql:198`；`tests/integration/school-directory-structure-postgresql.test.ts:35` |
| `schools_directory_member_allowed()`（现行学校／案件约束） | 仍在使用 | `db/migrations/202611160010_077_open_school_directory_maintenance.sql:31` |
| `schools_directory_mode_guard()`（现行学校／案件约束） | 仍在使用 | `db/migrations/202611150010_076_expand_school_directory_structure.sql:198`；`tests/integration/school-directory-structure-postgresql.test.ts:32` |
| `schools_directory_no_delete()`（现行学校／案件约束） | 仍在使用 | `db/migrations/202611150010_076_expand_school_directory_structure.sql:198`；`tests/integration/school-directory-structure-postgresql.test.ts:34` |
| `schools_directory_reference_immutable()`（现行学校／案件约束） | 仍在使用 | `db/migrations/202611280010_078_case_directory_references.sql:77` |
| `schools_directory_reference_options()`（现行学校／案件约束） | 仍在使用 | `modules/schools/infrastructure/postgresql-school-options-repository.ts:56`；`db/migrations/202611280010_078_case_directory_references.sql:78`；`tests/integration/postgresql-school-target-repository.test.ts:109` |
| `schools_directory_reference_validate()`（现行学校／案件约束） | 仍在使用 | `db/migrations/202611280010_078_case_directory_references.sql:76` |
| `schools_directory_valid_fields(jsonb,text[])`（现行学校／案件约束） | 仍在使用 | `db/migrations/202611150010_076_expand_school_directory_structure.sql:198`；`tests/integration/school-directory-structure-postgresql.test.ts:36` |
| `schools_directory_write_guard()`（现行学校／案件约束） | 仍在使用 | `db/migrations/202611150010_076_expand_school_directory_structure.sql:198`；`tests/integration/school-directory-structure-postgresql.test.ts:33` |
| `schools_reject_immutable_delete()`（旧学校写入保护） | 仅旧表保护／测试／脚本使用 | `db/migrations/202609190130_070_expand_provisional_school_intake.sql:38`；`tests/unit/schools/resolver.test.ts:415` |
| `schools_validate_change_review_receipt()`（旧学校写入保护） | 仅旧表保护／测试／脚本使用 | `db/migrations/202609190150_072_record_school_change_reviews.sql:185` |
| `schools_validate_overlay_approval()`（旧学校写入保护） | 仅旧表保护／测试／脚本使用 | `db/migrations/202609190150_072_record_school_change_reviews.sql:7`；`tests/unit/schools/resolver.test.ts:416` |
| `schools_validate_overlay_field_write()`（旧学校写入保护） | 仅旧表保护／测试／脚本使用 | `db/migrations/202608022030_004_expand_school_overlay.sql:631`；`tests/unit/schools/resolver.test.ts:418` |
| `schools_validate_resolution_pin()`（现行学校／案件约束） | 仍在使用 | `db/migrations/202611280010_078_case_directory_references.sql:292`；`tests/unit/schools/resolver.test.ts:420` |
| `schools_validate_resolved_revision_write()`（旧学校写入保护） | 仅旧表保护／测试／脚本使用 | `db/migrations/202608022030_004_expand_school_overlay.sql:643` |
| `schools_validate_review_queue_write()`（旧学校写入保护） | 仅旧表保护／测试／脚本使用 | `db/migrations/202608022030_004_expand_school_overlay.sql:635`；`tests/unit/schools/resolver.test.ts:419` |
| `schools_validate_school_write()`（旧学校写入保护） | 仅旧表保护／测试／脚本使用 | `db/migrations/202608022030_004_expand_school_overlay.sql:619` |
| `schools_validate_snapshot_record_write()`（旧学校写入保护） | 仅旧表保护／测试／脚本使用 | `db/migrations/202608022030_004_expand_school_overlay.sql:627`；`tests/unit/schools/resolver.test.ts:417` |
| `schools_validate_snapshot_write()`（旧学校写入保护） | 仅旧表保护／测试／脚本使用 | `db/migrations/202608022030_004_expand_school_overlay.sql:623` |

显式触发器（按其依赖函数拆除前须先处理绑定；不是执行指令）：

| 所属表／触发器 | 依赖函数 | 状态 |
| --- | --- | --- |
| `cases_school_targets.cases_targets_resolution_pin_trg`（行／语句保护） | `schools_validate_resolution_pin()` | 仍在使用；证据：系统目录triggers查询及`db/migrations/202608022030_004_expand_school_overlay.sql:669` |
| `schools_change_review_receipts.schools_change_review_immutable`（行／语句保护） | `schools_reject_immutable_delete()` | 仅旧表／测试／脚本使用；证据：系统目录triggers查询及`db/migrations/202609190150_072_record_school_change_reviews.sql:194` |
| `schools_change_review_receipts.schools_change_review_no_truncate`（行／语句保护） | `schools_reject_immutable_delete()` | 仅旧表／测试／脚本使用；证据：系统目录triggers查询及`db/migrations/202609190150_072_record_school_change_reviews.sql:193` |
| `schools_change_review_receipts.schools_change_review_receipt_check`（行／语句保护） | `schools_validate_change_review_receipt()` | 仅旧表／测试／脚本使用；证据：系统目录triggers查询及`db/migrations/202609190150_072_record_school_change_reviews.sql:184` |
| `schools_directory_campuses.schools_directory_campus_history`（行／语句保护） | `schools_directory_write_guard()` | 仍在使用；证据：系统目录triggers查询及`db/migrations/202611150010_076_expand_school_directory_structure.sql:133` |
| `schools_directory_campuses.schools_directory_campus_no_delete`（行／语句保护） | `schools_directory_no_delete()` | 仍在使用；证据：系统目录triggers查询及`db/migrations/202611150010_076_expand_school_directory_structure.sql:161` |
| `schools_directory_campuses.schools_directory_campus_shape`（行／语句保护） | `schools_directory_check_shape()` | 仍在使用；证据：系统目录triggers查询及`db/migrations/202611150010_076_expand_school_directory_structure.sql:183` |
| `schools_directory_field_modes.schools_directory_mode_history`（行／语句保护） | `schools_directory_mode_guard()` | 仍在使用；证据：系统目录triggers查询及`db/migrations/202611150010_076_expand_school_directory_structure.sql:155` |
| `schools_directory_field_modes.schools_directory_mode_no_delete`（行／语句保护） | `schools_directory_no_delete()` | 仍在使用；证据：系统目录triggers查询及`db/migrations/202611150010_076_expand_school_directory_structure.sql:187` |
| `schools_directory_field_modes.schools_directory_mode_shape`（行／语句保护） | `schools_directory_check_shape()` | 仍在使用；证据：系统目录triggers查询及`db/migrations/202611150010_076_expand_school_directory_structure.sql:185` |
| `schools_directory_history.schools_directory_history_immutable`（行／语句保护） | `schools_directory_history_guard()` | 仍在使用；证据：系统目录triggers查询及`db/migrations/202611150010_076_expand_school_directory_structure.sql:73` |
| `schools_directory_references.directory_reference_immutable`（行／语句保护） | `schools_directory_reference_immutable()` | 仍在使用；证据：系统目录triggers查询及`db/migrations/202611280010_078_case_directory_references.sql:77` |
| `schools_directory_references.directory_reference_validate`（行／语句保护） | `schools_directory_reference_validate()` | 仍在使用；证据：系统目录triggers查询及`db/migrations/202611280010_078_case_directory_references.sql:76` |
| `schools_directory_schools.schools_directory_school_history`（行／语句保护） | `schools_directory_write_guard()` | 仍在使用；证据：系统目录triggers查询及`db/migrations/202611150010_076_expand_school_directory_structure.sql:131` |
| `schools_directory_schools.schools_directory_school_no_delete`（行／语句保护） | `schools_directory_no_delete()` | 仍在使用；证据：系统目录triggers查询及`db/migrations/202611150010_076_expand_school_directory_structure.sql:160` |
| `schools_directory_schools.schools_directory_school_shape`（行／语句保护） | `schools_directory_check_shape()` | 仍在使用；证据：系统目录triggers查询及`db/migrations/202611150010_076_expand_school_directory_structure.sql:181` |
| `schools_overlay_fields.schools_overlay_fields_delete_trg`（行／语句保护） | `schools_reject_immutable_delete()` | 仅旧表／测试／脚本使用；证据：系统目录triggers查询及`db/migrations/202608022030_004_expand_school_overlay.sql:657` |
| `schools_overlay_fields.schools_overlay_fields_write_trg`（行／语句保护） | `schools_validate_overlay_field_write()` | 仅旧表／测试／脚本使用；证据：系统目录triggers查询及`db/migrations/202608022030_004_expand_school_overlay.sql:629` |
| `schools_overlay_review_queue.schools_overlay_review_queue_delete_trg`（行／语句保护） | `schools_reject_immutable_delete()` | 仅旧表／测试／脚本使用；证据：系统目录triggers查询及`db/migrations/202608022030_004_expand_school_overlay.sql:661` |
| `schools_overlay_review_queue.schools_overlay_review_queue_write_trg`（行／语句保护） | `schools_validate_review_queue_write()` | 仅旧表／测试／脚本使用；证据：系统目录triggers查询及`db/migrations/202608022030_004_expand_school_overlay.sql:633` |
| `schools_overlay_revisions.schools_overlay_revisions_write_trg`（行／语句保护） | `schools_validate_overlay_approval()` | 仅旧表／测试／脚本使用；证据：系统目录triggers查询及`db/migrations/202608022030_004_expand_school_overlay.sql:637` |
| `schools_provisional_records.schools_provisional_immutable`（行／语句保护） | `schools_reject_immutable_delete()` | 仅旧表／测试／脚本使用；证据：系统目录triggers查询及`db/migrations/202609190130_070_expand_provisional_school_intake.sql:38` |
| `schools_provisional_records.schools_provisional_no_truncate`（行／语句保护） | `schools_reject_immutable_delete()` | 仅旧表／测试／脚本使用；证据：系统目录triggers查询及`db/migrations/202609190130_070_expand_provisional_school_intake.sql:37` |
| `schools_resolved_revisions.schools_resolved_revisions_delete_trg`（行／语句保护） | `schools_reject_immutable_delete()` | 仅旧表／测试／脚本使用；证据：系统目录triggers查询及`db/migrations/202608022030_004_expand_school_overlay.sql:665` |
| `schools_resolved_revisions.schools_resolved_revisions_write_trg`（行／语句保护） | `schools_validate_resolved_revision_write()` | 仅旧表／测试／脚本使用；证据：系统目录triggers查询及`db/migrations/202608022030_004_expand_school_overlay.sql:641` |
| `schools_schools.schools_schools_delete_trg`（行／语句保护） | `schools_reject_immutable_delete()` | 仅旧表／测试／脚本使用；证据：系统目录triggers查询及`db/migrations/202608022030_004_expand_school_overlay.sql:645` |
| `schools_schools.schools_schools_write_trg`（行／语句保护） | `schools_validate_school_write()` | 仅旧表／测试／脚本使用；证据：系统目录triggers查询及`db/migrations/202608022030_004_expand_school_overlay.sql:617` |
| `schools_snapshot_records.schools_snapshot_records_delete_trg`（行／语句保护） | `schools_reject_immutable_delete()` | 仅旧表／测试／脚本使用；证据：系统目录triggers查询及`db/migrations/202608022030_004_expand_school_overlay.sql:653` |
| `schools_snapshot_records.schools_snapshot_records_write_trg`（行／语句保护） | `schools_validate_snapshot_record_write()` | 仅旧表／测试／脚本使用；证据：系统目录triggers查询及`db/migrations/202608022030_004_expand_school_overlay.sql:625` |
| `schools_snapshots.schools_snapshots_delete_trg`（行／语句保护） | `schools_reject_immutable_delete()` | 仅旧表／测试／脚本使用；证据：系统目录triggers查询及`db/migrations/202608022030_004_expand_school_overlay.sql:649` |
| `schools_snapshots.schools_snapshots_write_trg`（行／语句保护） | `schools_validate_snapshot_write()` | 仅旧表／测试／脚本使用；证据：系统目录triggers查询及`db/migrations/202608022030_004_expand_school_overlay.sql:621` |

行级安全策略逐项：

| 表／策略 | 状态与条件 |
| --- | --- |
| `schools_change_review_receipts.tianxing_tenant_boundary`（组织隔离策略） | 仅旧表／测试／脚本使用；ALL，组织上下文相等；证据：下文policies查询 |
| `schools_directory_campuses.schools_directory_maintenance`（组织隔离策略） | 仍在使用；ALL，组织上下文相等且目录成员被允许；证据：下文policies查询 |
| `schools_directory_field_modes.schools_directory_maintenance`（组织隔离策略） | 仍在使用；ALL，组织上下文相等且目录成员被允许；证据：下文policies查询 |
| `schools_directory_history.schools_directory_maintenance`（组织隔离策略） | 仍在使用；ALL，组织上下文相等且目录成员被允许；证据：下文policies查询 |
| `schools_directory_references.tianxing_tenant_boundary`（组织隔离策略） | 仍在使用；ALL，组织上下文相等；证据：下文policies查询 |
| `schools_directory_schools.schools_directory_maintenance`（组织隔离策略） | 仍在使用；ALL，组织上下文相等且目录成员被允许；证据：下文policies查询 |
| `schools_overlay_fields.tianxing_tenant_boundary`（组织隔离策略） | 仅旧表／测试／脚本使用；ALL，组织上下文相等；证据：下文policies查询 |
| `schools_overlay_review_queue.tianxing_tenant_boundary`（组织隔离策略） | 仅旧表／测试／脚本使用；ALL，组织上下文相等；证据：下文policies查询 |
| `schools_overlay_revisions.tianxing_tenant_boundary`（组织隔离策略） | 仅旧表／测试／脚本使用；ALL，组织上下文相等；证据：下文policies查询 |
| `schools_provisional_records.tianxing_tenant_boundary`（组织隔离策略） | 仅旧表／测试／脚本使用；ALL，组织上下文相等；证据：下文policies查询 |
| `schools_resolved_revisions.tianxing_tenant_boundary`（组织隔离策略） | 仅旧表／测试／脚本使用；ALL，组织上下文相等；证据：下文policies查询 |
| `schools_schools.tianxing_tenant_boundary`（组织隔离策略） | 仅旧表／测试／脚本使用；ALL，组织上下文相等；证据：下文policies查询 |
| `schools_snapshot_records.tianxing_tenant_boundary`（组织隔离策略） | 仅旧表／测试／脚本使用；ALL，组织上下文相等；证据：下文policies查询 |
| `schools_snapshots.tianxing_tenant_boundary`（组织隔离策略） | 仅旧表／测试／脚本使用；ALL，组织上下文相等；证据：下文policies查询 |

外键逐项（源表依赖目标表；下游先于上游评估）：

| 源表／约束 | 目标 | 状态 |
| --- | --- | --- |
| `schools_directory_schools.schools_directory_schools_organization_id_fkey`（引用约束） | `access_organizations` | 仍在使用；证据：foreign_keys查询 |
| `schools_schools.schools_schools_organization_id_fkey`（引用约束） | `access_organizations` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_snapshots.schools_snapshots_organization_id_fkey`（引用约束） | `access_organizations` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_change_review_receipts.schools_change_review_receipts_reviewed_by_user_id_fkey`（引用约束） | `identity_users` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_directory_history.schools_directory_history_actor_user_id_fkey`（引用约束） | `identity_users` | 仍在使用；证据：foreign_keys查询 |
| `schools_overlay_review_queue.schools_overlay_review_queue_resolved_by_user_id_fkey`（引用约束） | `identity_users` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_overlay_revisions.schools_overlay_revisions_approved_by_user_id_fkey`（引用约束） | `identity_users` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_overlay_revisions.schools_overlay_revisions_disabled_by_user_id_fkey`（引用约束） | `identity_users` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_overlay_revisions.schools_overlay_revisions_requested_by_user_id_fkey`（引用约束） | `identity_users` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_provisional_records.schools_provisional_records_created_by_user_id_fkey`（引用约束） | `identity_users` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_directory_history.schools_directory_history_campus_id_school_id_organization_fkey`（引用约束） | `schools_directory_campuses` | 仍在使用；证据：foreign_keys查询 |
| `cases_candidate_school_list_items.cases_candidate_list_items_pin_fk`（引用约束） | `schools_directory_references` | 仍在使用；证据：foreign_keys查询 |
| `cases_school_targets.cases_targets_pinned_resolution_fk`（引用约束） | `schools_directory_references` | 仍在使用；证据：foreign_keys查询 |
| `schools_directory_campuses.schools_directory_campuses_school_id_organization_id_fkey`（引用约束） | `schools_directory_schools` | 仍在使用；证据：foreign_keys查询 |
| `schools_directory_field_modes.schools_directory_field_modes_school_id_organization_id_fkey`（引用约束） | `schools_directory_schools` | 仍在使用；证据：foreign_keys查询 |
| `schools_directory_history.schools_directory_history_school_id_organization_id_fkey`（引用约束） | `schools_directory_schools` | 仍在使用；证据：foreign_keys查询 |
| `schools_directory_references.schools_directory_references_school_id_organization_id_fkey`（引用约束） | `schools_directory_schools` | 仍在使用；证据：foreign_keys查询 |
| `schools_change_review_receipts.schools_change_review_receipt_revision_id_organization_id__fkey`（引用约束） | `schools_overlay_revisions` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_overlay_fields.schools_overlay_fields_revision_fk`（引用约束） | `schools_overlay_revisions` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_overlay_review_queue.schools_overlay_review_queue_revision_fk`（引用约束） | `schools_overlay_revisions` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_resolved_revisions.schools_resolved_revisions_overlay_fk`（引用约束） | `schools_overlay_revisions` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_change_review_receipts.schools_change_review_receipt_resolved_revision_id_organiz_fkey`（引用约束） | `schools_resolved_revisions` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_overlay_revisions.schools_overlay_revisions_school_fk`（引用约束） | `schools_schools` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_provisional_records.schools_provisional_school_fk`（引用约束） | `schools_schools` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_resolved_revisions.schools_resolved_revisions_school_fk`（引用约束） | `schools_schools` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_snapshot_records.schools_snapshot_records_school_fk`（引用约束） | `schools_schools` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_overlay_revisions.schools_overlay_revisions_snapshot_fk`（引用约束） | `schools_snapshots` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_resolved_revisions.schools_resolved_revisions_snapshot_fk`（引用约束） | `schools_snapshots` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |
| `schools_snapshot_records.schools_snapshot_records_snapshot_fk`（引用约束） | `schools_snapshots` | 仅旧表／测试／脚本使用；证据：foreign_keys查询 |

## 4. 现行业务接缝、安装与历史损失

已核实：候选条目 `cases_candidate_school_list_items`（名单学校条目）和申请目标 `cases_school_targets`（申请目标）外键均指向 schools_directory_references；该表再引用新目录学校，不引用旧resolved表。名单读 `modules/cases/infrastructure/postgresql-candidate-list-query-repository.ts:129`；目标读 `modules/cases/infrastructure/postgresql-school-target-repository.ts:256`；面试派生事实读 `modules/cases/infrastructure/postgresql-interview-task-request-facts.ts:22`；门户读 `modules/schools/infrastructure/postgresql-portal-read-adapter.ts:11`。任务通过申请目标／面试事实继承固定校名。以上表、固定内容及对应校验函数暂不可拆。

历史名字不等于历史实现：078迁移重新定义 schools_validate_resolution_pin，函数体现在查询 schools_directory_references；cases_targets_resolution_pin_trg 仍调用它。删除这个“旧名”会破坏新申请目标约束。候选名单旧字段 pinned_resolved_revision_id 也已指向新引用，不应仅凭列名拆除。

当前系统目录未发现案件外键仍指向9张旧表，但这不证明旧环境曾保存的外部引用、归档或资料保留义务不存在。删除旧表会失去第2节列出的原始、覆盖、审批、摘要与版本证据。负责人库行数未核实，因此不能批准实际数据损失。

种子与基线：

- `scripts/db/seed-neon-test-release1.ts:221,485–487,666`：现行本地目录-only分支不生成旧三校；保留默认历史测试seed仍会写旧学校。`package.json` 的 db:seed:local-release1 指向此脚本，不能把整个旧seed函数判为无人调用。
- `scripts/db/seed-local-release1.ts:144,303–338`：历史另一安装入口仍调用旧学校seed；需要在后续票核对其调用者，不能直接让保留脚本失败。
- `scripts/db/seed-local-trial-demo.ts:88` 起生成新目录5校，不在旧表拆除范围。
- `modules/schools/server.ts:3–4` 仍导出旧resolved服务与仓储；`modules/schools/infrastructure/postgresql-resolved-view-transaction.ts:90,139–175` 仍有旧表SQL，当前直接消费者为历史测试。仅靠旧页面已删除，不能宣称这些源码也已退出。
- 历史SQL、manifest与生成基线均保留旧对象。涉及旧学校的源迁移包括004、027、035、036、070–073，以及随后改写引用的078；新076/077/078和生成文件不可按旧名称删除。具体逐条manifest条目见附录。
- `docs/runbooks/local-synthetic.md:83` 后明确官方基线安装器只允许空public schema；`scripts/db/run-one-role-baseline.ts` 的预检与安装marker比较仍拒绝不相符的已安装库。本票没有新的可追加安装渠道。将来只重生成“已删旧表”的新基线，不会自动升级已装库；也不能为了拆表关闭保护。须另票决定和验证安装／保留／恢复路线，当前禁止清库，不能执行。

## 5. 后续分组（建议，不是拆除授权）

- 可拆候选：9张旧表及其专属审核、覆盖、快照守卫；前提是保留要求已明确、负责人库计数与引用核对完成、历史测试和仍留的seed适配完成。依赖顺序为复核回执／覆盖字段／队列 → resolved与临时记录 → overlay版本／snapshot记录 → snapshots与schools身份；然后专属无调用函数。只表示结构上可分离，不表示现在可删除。
- 暂不可拆：新目录5表、全部新目录策略与守卫；schools_validate_resolution_pin及案件绑定触发器；候选名单创建与capture函数；案件、面试、任务和门户的固定引用读取。共享组织／身份表、公共策略生成器亦不属于学校拆除。
- 须负责人决定：旧历史资料的保存形式、可接受的回看方式及期限；旧安装环境如何升级而非直接清空；负责人库受限计数如何由有权人员提供。现行需求已回答“业务免审批、退出旧展示”，无需再次决定这些规则，但没有授权丢弃历史证据。

无人使用：本次不作绝对无人使用判定。静态扫描没有入口不等于任意部署、外部脚本都不会调用；旧表仍有内部触发器和seed/test依赖。

## 6. 查询原文与基线条目

### relations（系统目录核对）

```sql
SELECT c.relname,c.relkind,c.relrowsecurity,c.relforcerowsecurity FROM pg_class c JOIN pg_namespace n ON n.oid=c.relnamespace WHERE n.nspname='public' AND (c.relname LIKE 'schools_%' OR c.relname LIKE 'crawler%') AND c.relkind IN ('r','v','m') ORDER BY c.relname;
```

### functions（系统目录核对）

```sql
SELECT p.oid::regprocedure::text AS signature,pg_get_functiondef(p.oid) definition FROM pg_proc p JOIN pg_namespace n ON n.oid=p.pronamespace WHERE n.nspname='public' AND p.prokind='f' AND (p.proname LIKE 'schools_%' OR p.prosrc ~ '(schools_|crawler)') ORDER BY p.proname;
```

### triggers（系统目录核对）

```sql
SELECT c.relname,t.tgname,t.tgfoid::regprocedure::text function,pg_get_triggerdef(t.oid) definition FROM pg_trigger t JOIN pg_class c ON c.oid=t.tgrelid WHERE NOT t.tgisinternal AND (c.relname LIKE 'schools_%' OR t.tgfoid IN (SELECT p.oid FROM pg_proc p WHERE p.proname LIKE 'schools_%')) ORDER BY c.relname,t.tgname;
```

### policies（系统目录核对）

```sql
SELECT tablename,policyname,roles,cmd,qual,with_check FROM pg_policies WHERE schemaname='public' AND (tablename LIKE 'schools_%' OR coalesce(qual,'') LIKE '%schools_%' OR coalesce(with_check,'') LIKE '%schools_%') ORDER BY tablename,policyname;
```

### foreign_keys（系统目录核对）

```sql
SELECT conrelid::regclass::text source,conname,confrelid::regclass::text target,pg_get_constraintdef(oid) definition FROM pg_constraint WHERE contype='f' AND (conrelid::regclass::text LIKE 'schools_%' OR confrelid::regclass::text LIKE 'schools_%') ORDER BY target,source,conname;
```

源迁移manifest中含 school 名称的条目（完整基线仍是78源，不删除历史项）：

- `202608022030_004_expand_school_overlay.sql` → `004_202608022030_004_expand_school_overlay.sql`，证据：`db/baselines/one-role/manifest.json`。
- `202608180110_027_enable_candidate_school_target.sql` → `026_202608180110_027_enable_candidate_school_target.sql`，证据：`db/baselines/one-role/manifest.json`。
- `202608240010_035_harden_document_upload_scan_download.sql` → `034_202608240010_035_harden_document_upload_scan_download.sql`，证据：`db/baselines/one-role/manifest.json`。
- `202608240020_036_complete_case_workflow_foundation.sql` → `035_202608240020_036_complete_case_workflow_foundation.sql`，证据：`db/baselines/one-role/manifest.json`。
- `202608260050_041_expand_school_target_task_events.sql` → `040_202608260050_041_expand_school_target_task_events.sql`，证据：`db/baselines/one-role/manifest.json`。
- `202609190130_070_expand_provisional_school_intake.sql` → `069_202609190130_070_expand_provisional_school_intake.sql`，证据：`db/baselines/one-role/manifest.json`。
- `202609190140_071_capture_school_change_effective_baseline.sql` → `070_202609190140_071_capture_school_change_effective_baseline.sql`，证据：`db/baselines/one-role/manifest.json`。
- `202609190150_072_record_school_change_reviews.sql` → `071_202609190150_072_record_school_change_reviews.sql`，证据：`db/baselines/one-role/manifest.json`。
- `202609190160_073_capture_school_change_previous_value.sql` → `072_202609190160_073_capture_school_change_previous_value.sql`，证据：`db/baselines/one-role/manifest.json`。
- `202611150010_076_expand_school_directory_structure.sql` → `075_202611150010_076_expand_school_directory_structure.sql`，证据：`db/baselines/one-role/manifest.json`。
- `202611160010_077_open_school_directory_maintenance.sql` → `076_202611160010_077_open_school_directory_maintenance.sql`，证据：`db/baselines/one-role/manifest.json`。
- `202611280010_078_case_directory_references.sql` → `077_202611280010_078_case_directory_references.sql`，证据：`db/baselines/one-role/manifest.json`。

一次性容器安装与目录查询完成，随后已删除；无拆除脚本、无迁移变更。负责人库只读连接被拒绝，没有数据写入。
