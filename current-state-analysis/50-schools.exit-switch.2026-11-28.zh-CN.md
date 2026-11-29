# 旧学校机制退出切换与本地合成数据重装

执行日期：2026-11-29（Asia/Singapore）。报告路径沿用票据指定的 2026-11-28。

## 1. 结论与边界

status: pass（本票切换、备份验证及本地重装已完成；不表示全仓测试全绿）  
owner: backend（主代理负责全部写入、自测及浏览器；独立 QA 子代理只读核查源码与证据，不操作 Git、数据库或环境）  
scope: 应用 `codex/school-exit-switch`；文档 `codex/school-exit-switch-report`；仅本机 PostgreSQL 与合成数据。

导航「學校資料」已使用新目录原有授权，三个试用等级均能打开新目录。六类旧页面返回正常 404；旧爬虫运行入口及会自行建表的适配器已移除。案件选校仍读新目录，今日工作保留。旧数据库结构、函数、历史迁移及两个旧案件兼容路由均未删除。

依据 BR-051（学校目录与数据变更）v64 R2（旧机制随重建一起退出）、v69 Y3（旧学校本地合成数据清理范围扩大为 4 所）及 v70，按本票明确授权执行整卷备份、临时恢复验证、清空重装。重新核对发现原第四所临时学校已经不存在：实际旧学校为三所，未为凑四所而新增或扩大范围。三所旧学校没有案件、任务或新目录引用。重装后九张旧学校相关表均为零，新目录五所；九个账号登录均成功。

整卷重装不是仅删四行：运行库回到新种子状态，先前额外的本地合成案件、学生、面试等操作资料也随卷重装退出运行库，原始完整状态保存在已验证的备份中。原有五所新目录及其 91 条履历在备份中保留；重装后的五所是确定性合成种子，90 条初始履历，不能宣称原履历仍在当前库。

没有新增测试失败。票据所称九项既有失败均仍在；扩大到架构与 PostgreSQL 测试后，另有五项既有失败，均在起点提交实际复现，不隐瞒为通过。类型检查、构建、新种子与完整基线 PostgreSQL 检查通过。

## 2. 第 0 步合并及分支

| 仓库与目标 | 核对通过的来源 | 合并提交 | 结果 |
| --- | --- | --- | --- |
| 应用 rebuild/schools | codex/case-flow-fixes，e60cea1 | 8fca2c14da4bfac7ea8ff68339f7a06e1d4a9e7f | fetch 后头一致，无冲突，已推送 |
| 应用 rebuild/schools | codex/agents-md-merge-rule，1f8e7b0 | 5f6b365af5ff6f7909f37217aaaa527342d6e1fe | 顺序第二，无冲突，已推送 |
| 文档 main | codex/case-flow-fixes-report，bf7fa47 | 8b6bd54444a3740b691b82ef1cc55563c738f633 | 无冲突，已推送 |

全部采用 `git merge --no-ff --no-edit`。实施分支分别从上述最新远端目标新建，未合并、未部署。本票应用第一笔提交 `cff036c` 为退出切换；第二笔提交 `b3f21fe` 为本地种子改动。

## 3. 退出范围与保留边界

| 内容 | 处理与依据 |
| --- | --- |
| 导航 | `components/layout/navigation-registry.ts` 与 `workspace-navigation.ts` 均改到 `/school-directory`，使用 `school_directory.manage`（新目录维护能力），不复用 `schools.read`（旧学校读取能力）；移除旧学校管理入口。共享角色定义不变。 |
| 旧页面 | 删除学校列表、详情、学校管理、爬虫管理、选校器、旧仪表盘页面及其专属 loading；AppFrame 不再把已删除的爬虫页当例外。 |
| 接口 | 删除旧 crawler、旧目录、resolved、change-requests、overlays disables、provisionals、admin/schools 和旧学校测试夹具接口；保留 `/api/v1/schools/options` 与 `/api/v1/dashboard/cases`。 |
| 专属代码 | 删除旧页面组件、审批服务、旧目录仓储、旧爬虫适配器及导出；完整文件清单见末节。 |
| 兼容保留 | 学校旧领域契约、解析器及 `postgresql-resolved-view-transaction.ts` 仍由历史测试使用，未笼统删除整个模块。当前运行时不再实例化该适配器。案件目标仓储的历史直接创建入口在未注入旧适配器时于事务前拒绝；当前应用仅组合读取目标接口。不是“全部旧 SQL 已删除”。 |
| 数据库与规则 | 无迁移、无旧表/函数删除，无触发器、RLS（行级安全）或权限放宽；候选名单、申请、门户规则未改。 |
| 工程约定 | 更新 AGENTS.md 第 5 节 contracts/data 两行及实际位于第 7 节的学校重建段落（票据称第 8 节），明确旧审核回执不再是新目录前提，历史资料只留追溯。 |

扫描包括 `rg` 查找页面链接、请求路径、模块导入、旧运行时构造；结合类型检查及生产构建确认没有对已删除文件的活跃导入。剩余旧表读取位于明确保留的历史适配器、历史迁移及测试，不作为新目录回退。两个 `/api/cases` 兼容路由未动。

## 4. 测试逐文件分类

下列文件退役仅因服务于本次已删除的页面、接口、旧审核或 resolved 夹具。保留当前新目录、案件引用、门户、权限与数据库历史边界测试。

| 文件 | 分类 | 理由 |
| --- | --- | --- |
| `tests/integration/school-change-workflow.test.ts` | 退役 | 旧学校专属链路；测试辅助文件随其唯一使用方退出。 |
| `tests/integration/school-governance-workflow.test.ts` | 退役 | 旧学校专属链路；测试辅助文件随其唯一使用方退出。 |
| `tests/fakes/school-change.ts` | 退役 | 旧学校专属链路；测试辅助文件随其唯一使用方退出。 |
| `tests/unit/crawler/snapshot-manifest.test.ts` | 退役 | 旧学校专属链路；测试辅助文件随其唯一使用方退出。 |
| `tests/unit/schools/change-command-client.test.ts` | 退役 | 旧学校专属链路；测试辅助文件随其唯一使用方退出。 |
| `tests/unit/schools/change-history-client.test.ts` | 退役 | 旧学校专属链路；测试辅助文件随其唯一使用方退出。 |
| `tests/unit/schools/database-test-resolved-fixture.test.ts` | 退役 | 旧学校专属链路；测试辅助文件随其唯一使用方退出。 |
| `tests/unit/schools/provisional-client.test.ts` | 退役 | 旧学校专属链路；测试辅助文件随其唯一使用方退出。 |
| `tests/unit/schools/review-command-client.test.ts` | 退役 | 旧学校专属链路；测试辅助文件随其唯一使用方退出。 |
| `tests/integration/trial-provisional-school-assertions.ts` | 退役 | 旧学校专属链路；测试辅助文件随其唯一使用方退出。 |
| `tests/integration/trial-provisional-school-browser-assertions.ts` | 退役 | 旧学校专属链路；测试辅助文件随其唯一使用方退出。 |
| `tests/integration/trial-school-change-assertions.ts` | 退役 | 旧学校专属链路；测试辅助文件随其唯一使用方退出。 |
| `tests/integration/trial-school-change-form-assertions.ts` | 退役 | 旧学校专属链路；测试辅助文件随其唯一使用方退出。 |
| `tests/integration/trial-school-review-assertions.ts` | 退役 | 旧学校专属链路；测试辅助文件随其唯一使用方退出。 |
| `tests/integration/trial-school-review-http-assertions.ts` | 退役 | 旧学校专属链路；测试辅助文件随其唯一使用方退出。 |
| `tests/integration/trial-school-review-ui-assertions.ts` | 退役 | 旧学校专属链路；测试辅助文件随其唯一使用方退出。 |
| `tests/unit/schools/resolved-client.test.ts` | 退役 | 旧学校专属链路；测试辅助文件随其唯一使用方退出。 |
| `tests/integration/trial-automatic-task-assertions.ts` | 改写 | 去除不再需要的旧学校运行时注入，任务断言保留。 |
| `tests/integration/trial-case-read-assertions.ts` | 改写 | 混合验收只移除旧学校页面断言，其余案件、学生等断言保留。 |
| `tests/integration/trial-member-browser-assertions.ts` | 改写 | 改测旧学校地址 404、新目录可打开；其余成员流程保留。 |
| `tests/unit/runtime/neon-test-seed.test.ts` | 改写 | 新增远程禁止目录专用种子和本地零旧学校证据两项，不删除既有九项。 |
| `tests/unit/schools/directory-client-boundary.test.ts` | 改写 | 改测两处导航的新路径与现有能力、旧路由退役及应保留接口。 |
| `tests/unit/schools/manual-directory.test.ts` | 改写 | 学校导航现已开放；同时把已过时的 L3 今日工作读取能力断言对齐已合入实现。 |
| `tests/unit/schools/school-options.test.ts` | 改写 | 改测新目录固定引用函数及其返回字段，保留排序/限制/权限要求；不排除停办学校。 |
| `tests/unit/schools/resolver.test.ts` | 保留 | 仍使用的领域解析约束。 |
| `tests/unit/cases/*`、`tests/unit/portal/*`、候选名单路由契约与迁移边界 | 保留 | 案件、选校及门户仍在使用。 |
| `tests/integration/one-role-baseline-postgresql.test.ts`、`school-directory-structure-postgresql.test.ts`、`postgresql-school-target-repository.test.ts`、`portal-repository-contract.test.ts` | 保留 | 完整基线、历史引用与现行门户边界，不为已有失败删断言。 |
| 历史迁移、结构漂移及其他模块测试 | 保留 | 数据库退出不在本票，其他功能不因学校退役而删测试。 |

## 5. 引用重查、备份与重装

重新核对使用 `BEGIN READ ONLY`、既有组织与 L1 操作人上下文，并确认新目录读取授权；从旧学校与候选条目、申请目标、任务学校事实、新目录固定引用及目录学校做关联计数。所有旧引用均为零。源记录为三所合成快照学校；临时学校表为零。现有一个案件学校引用对应新目录，未误算成旧引用。

| 表或事实 | 重装前 | 重装后（浏览器操作前） |
| --- | ---: | ---: |
| schools_schools（旧学校） | 3 | 0 |
| schools_snapshots（旧快照） | 1 | 0 |
| schools_snapshot_records（旧快照记录） | 3 | 0 |
| schools_provisional_records（旧临时学校） | 0 | 0 |
| schools_resolved_revisions、schools_overlay_fields、schools_overlay_revisions、schools_overlay_review_queue、schools_change_review_receipts（旧解析/覆盖/审核） | 各 0 | 各 0 |
| 旧学校在案件、候选名单、任务、新目录引用、新目录学校中的引用 | 各 0 | 各 0 |
| schools_directory_schools（新目录学校） | 5 | 5 |
| schools_directory_campuses（新目录校址） | 5 | 5 |
| schools_directory_field_modes（字段维护模式） | 55 | 55 |
| schools_directory_history（逐字段履历） | 91 | 90 |
| schools_directory_references（固定学校引用） | 1 | 0 |
| cases_candidate_school_list_items / cases_school_targets（候选条目/申请目标） | 各 1 | 各 0 |
| cases_service_cases / tasks_tasks（案件/任务） | 3 / 4 | 2 / 2 |
| crm_students / crm_guardians（学生/监护人） | 各 4 | 各 2 |
| identity_users（账号） | 9 | 9 |

备份路径：`/Users/karo/Backups/tianxing/2026-11-29-school-exit/tianxing-volume.tar.gz`。大小 **11,815,279 字节**。SHA-256（文件校验值）：`7e8bd0cbdc4212d581966152c26747e2aea64e2e4c478ba685e8b35fd7fc8f1d`。目录权限 700、文件 600；包含本地身份数据，不入 Git。

先停开发服务与原数据库，使用本地已有 PostgreSQL 17 镜像、无网络临时容器对整卷 tar；恢复至独立临时卷，启动 PostgreSQL，再用相同合法读取上下文核对全部 public 表可见行数，前后完全一致；备份旁保存计数及 SHA256SUMS。该证据证明备份可启动且所核对范围一致，不声称绕过 RLS 逐条核对了所有隐藏记录。临时恢复容器和卷已删除后才清空原卷。

| 步骤 | 实际结果 |
| --- | --- |
| `pnpm local:down --volumes`（实际按 Compose 运行手册等价命令执行） | 原本地卷移除，已验证备份保留 |
| `pnpm local:up` | PostgreSQL 健康 |
| `pnpm db:plan:local` | 78 源基线计划可读 |
| `pnpm db:baseline:local:dry-run` | 通过 |
| `ONE_ROLE_BASELINE_APPLY_CONFIRM=tianxing-one-role-v1 pnpm db:baseline:local` | 78 源、79 个生成文件安装完成 |
| `pnpm db:seed:local-release1` | 基础合成身份、学生等照常生成；本地旧学校数量为 0 |
| `pnpm db:seed:local-trial-demo` | 五所新目录合成学校，各一个人工校址；不读取旧学校填入新目录 |
| 再跑 trial-demo seed | 无重复学校；只证明固定编号幂等，不声称逐字段自动纠正已有内容 |
| 既有本地账号配置命令 | 九个账号均重新设置本地测试密码；密码未写入提交 |
| 九个账号逐个登录、读取当前身份、退出 | 均为登录 303、身份读取 200、退出 303 |

`seed-neon-test-release1.ts` 是既有本地命令复用的脚本名称，并非本次使用了远程库。本次新增的跳过旧学校选项在建立连接前强制要求关闭 SSL 且目标为回环地址；默认历史测试/远程种子行为不变。只修改本地初始化路径，没有删除数据的迁移。新目录通过既有存储接口、原事务和操作人上下文生成，不关闭触发器、RLS 或修改权限。

Founder（负责人账号）仅 HTTP 登录、核验身份并退出，使用时段：**2026-11-29 18:23:37 至 18:23:37（Asia/Singapore）**；未浏览业务、未执行业务写入。

### 只读重查语句

执行时先设置本地既有组织上下文，再执行以下语句；结束使用 ROLLBACK，不写入业务数据。最终浏览器后再次执行，旧表仍为零、新目录仍为五所。

```sql
BEGIN READ ONLY;
-- 使用本地既有组织上下文；不在报告复述组织标识符。
SELECT set_config('app.actor_user_id',(SELECT user_id::text FROM access_trial_members WHERE level='l1' AND status='active' LIMIT 1),true) IS NOT NULL AS actor_set;
SELECT schools_directory_member_allowed() AS directory_allowed;
SELECT format('SELECT %L AS table_name,count(*) FROM %I.%I;',tablename,schemaname,tablename)
FROM pg_tables WHERE schemaname='public' AND (tablename LIKE 'schools_%' OR tablename IN ('cases_candidate_school_list_items','cases_school_targets','crm_students','crm_guardians','cases_service_cases','tasks_tasks','identity_users')) ORDER BY tablename \gexec
SELECT 'old_snapshot_schools' AS fact,count(DISTINCT school_id) FROM schools_snapshot_records;
SELECT 'old_temporary_schools' AS fact,count(*) FROM schools_provisional_records;
SELECT 'old_schools_in_cases' AS fact,count(*) FROM cases_school_targets t JOIN schools_schools s ON t.school_id=s.id;
SELECT 'old_schools_in_candidates' AS fact,count(*) FROM cases_candidate_school_list_items t JOIN schools_schools s ON t.school_id=s.id;
SELECT 'old_schools_in_tasks' AS fact,count(*) FROM tasks_tasks t JOIN cases_school_targets st ON st.id=t.school_target_id JOIN schools_schools s ON s.id=st.school_id;
SELECT 'old_schools_in_directory_references' AS fact,count(*) FROM schools_directory_references t JOIN schools_schools s ON t.school_id=s.id;
SELECT 'old_schools_in_directory' AS fact,count(*) FROM schools_directory_schools t JOIN schools_schools s ON t.id=s.id;
SELECT 'old_school_source_class' AS fact, CASE WHEN source_school_key LIKE '%synthetic%' OR source_school_key LIKE '%provisional%' THEN 'synthetic_or_provisional_key' ELSE 'needs_verification' END AS source_class,count(*) FROM schools_schools GROUP BY 2;
ROLLBACK;
```

## 6. 浏览器与截图

本聊天内置浏览器不可用，按工程规则使用仓库已有 playwright-core（浏览器验收工具）及本机 Chrome，不下载依赖；只允许 localhost/127.0.0.1 请求。截图仅合成数据，PNG 格式。重装前后均检查三等级，以下为实际表现：

| 账号 | 导航、新目录、今日工作 | 案件与选校 | 旧地址 |
| --- | --- | --- | --- |
| L1（一级账号） | 学校入口到新目录，五所；今日工作全量合成案件/任务 | 案件可打开；学校选项 200，五所 | 六类各 404 |
| L2（国际类别顾问） | 学校入口到新目录，五所；今日工作只显示已授权国际案件 | 案件可打开；选项五所；重装后实际完成背景必填资料、完成背景收集，打开新候选版本并勾选一所新目录学校，未提交候选版本 | 六类各 404 |
| L3（三级账号） | 学校入口到新目录，五所；今日工作只显示指派任务 | 案件、选校接口维持 403，不为验收放宽 | 六类各 404 |

旧地址为 `/schools`、`/schools/<合成占位编号>`、`/admin/schools`、`/admin/crawler`、`/selector`、`/dashboard`。第一次背景资料自动填写尝试误将尚未填写的可选资料标成已提供，页面拒绝保存；未修改应用去绕过校验。随后仅填写必填项，实际走通至选校。新增的合成背景资料留在本地供核对。

### 重装前

- l1：[今日工作](50-schools.exit-switch.2026-11-28/before-l1-today.png)、[新目录](50-schools.exit-switch.2026-11-28/before-l1-directory.png)、[案件](50-schools.exit-switch.2026-11-28/before-l1-case.png)、[旧地址404](50-schools.exit-switch.2026-11-28/before-l1-404.png)。
- l2-international：[今日工作](50-schools.exit-switch.2026-11-28/before-l2-international-today.png)、[新目录](50-schools.exit-switch.2026-11-28/before-l2-international-directory.png)、[案件](50-schools.exit-switch.2026-11-28/before-l2-international-case.png)、[旧地址404](50-schools.exit-switch.2026-11-28/before-l2-international-404.png)。
- l3：[今日工作](50-schools.exit-switch.2026-11-28/before-l3-today.png)、[新目录](50-schools.exit-switch.2026-11-28/before-l3-directory.png)、[旧地址404](50-schools.exit-switch.2026-11-28/before-l3-404.png)。
### 重装后

- l1：[今日工作](50-schools.exit-switch.2026-11-28/after-l1-today.png)、[新目录](50-schools.exit-switch.2026-11-28/after-l1-directory.png)、[案件](50-schools.exit-switch.2026-11-28/after-l1-case.png)、[旧地址404](50-schools.exit-switch.2026-11-28/after-l1-404.png)。
- l2-international：[今日工作](50-schools.exit-switch.2026-11-28/after-l2-international-today.png)、[新目录](50-schools.exit-switch.2026-11-28/after-l2-international-directory.png)、[案件](50-schools.exit-switch.2026-11-28/after-l2-international-case.png)、[旧地址404](50-schools.exit-switch.2026-11-28/after-l2-international-404.png)。
- l3：[今日工作](50-schools.exit-switch.2026-11-28/after-l3-today.png)、[新目录](50-schools.exit-switch.2026-11-28/after-l3-directory.png)、[旧地址404](50-schools.exit-switch.2026-11-28/after-l3-404.png)。

[重装后顾问实际勾选新目录学校](50-schools.exit-switch.2026-11-28/after-l2-school-selection.png)。

## 7. 自动检查与前后对比

起点为 `5f6b365`，在独立临时工作树实际执行相同命令；未用记忆或上次报告代替对照。以下均使用仓库指定 Node 22，测试含 `--conditions=react-server`。

| 范围 | 起点 | 本票 | 结论 |
| --- | --- | --- | --- |
| CRM、案件、文件、任务、通知单测 | 427：417 通过、9 失败、1 跳过 | 同左 | 既有九项无变化 |
| 学校、导航、架构、案件、门户、候选名单契约/迁移边界 | 191：186 通过、5 失败 | 176：173 通过、3 失败 | 退役旧测试 15 个案例；两处过时断言修正，三项既有失败保留 |
| 完整基线 PostgreSQL、新目录结构 PostgreSQL、学校目标仓储、门户仓储 | 18：16 通过、2 失败 | 同左 | 两项既有失败未扩大 |
| 最终种子单测与完整基线 PostgreSQL | 原种子 9 个案例保留 | 13 通过、0 失败（含两项新增种子测试、两项完整基线测试） | 通过 |
| `pnpm typecheck` | — | 通过 | 初次残留生成路由类型清理后重新生成；未修改源码规避检查 |
| `pnpm build`（明确 development 构建环境） | — | 通过 | 两个预构建迁移钩子输出 skipped_non_production；未连接远程库 |
| `git diff --check` | — | 通过 | 无空白错误 |

执行命令：

```sh
node --conditions=react-server --test tests/unit/crm/*.test.ts tests/unit/cases/*.test.ts tests/unit/documents/*.test.ts tests/unit/tasks/*.test.ts tests/unit/notifications/*.test.ts
node --conditions=react-server --test tests/unit/schools/*.test.ts tests/unit/layout/*.test.ts tests/architecture/*.test.ts tests/unit/cases/*.test.ts tests/unit/portal/*.test.ts tests/contract/p2-be-04-candidate-list-routes.test.ts tests/migration/p2-be-04-candidate-list-case-flow-boundary.test.ts
node --conditions=react-server --test tests/integration/one-role-baseline-postgresql.test.ts tests/integration/school-directory-structure-postgresql.test.ts tests/integration/postgresql-school-target-repository.test.ts tests/integration/portal-repository-contract.test.ts
node --conditions=react-server --test tests/unit/runtime/neon-test-seed.test.ts tests/integration/one-role-baseline-postgresql.test.ts
pnpm typecheck
VERCEL_ENV=development GIT_SHA=5f6b365 NEXT_DEPLOYMENT_ID=local-school-exit pnpm build
```

既有九项失败名称（前后相同）：

- allows review for Founder, Advisor and Data Reviewer while merge stays Founder-only
- candidate creation hashes only the canonical request and produces PII-free effects
- rejects invalid list enums before persistence
- returns the repository candidate comparison pair without canonicalizing either profile
- duplicate review entry and commands use capabilities only
- merge and correction preserve history, use synchronous locks and authoritative refresh
- P4 Case Documents route remains independent from Portal/Contractor
- DOC-02 permanent browser gate owns real dependencies without committing a malicious signature
- Document routes use authoritative components and Case detail mounts the panel

它们涉及既有去重/合并契约与文件组件/生成文件断言，本票不改这些规则。另五项前后相同的失败：

| 名称 | 已核实原因 |
| --- | --- |
| marks repositories, database adapters, and runtime wiring as server-only | 起点已有 school-result-runtime 未满足 server-only 标记断言 |
| enables test-database composition only for the four approved runtimes | 旧四项运行时允许清单未含已合入的新运行时 |
| freezes the nine API v1 routes composed by those runtimes | 旧九路由允许清单未含已合入路由 |
| returns at most the first three untargeted school options after stable sorting | 旧仓储模拟器不认识已合入的新目录查询 |
| directory constraints, preserved legacy pins and reversible PostgreSQL 17 migration | 历史旧学校引用夹具与已合入的新目录引用约束不兼容 |

上述五项不是本票引入，但仍是未通过检查；未称其通过，未删掉对应测试。测试范围存在重叠，不将各行案例数相加冒充唯一测试总数。

## 8. 风险、回滚与未执行

- not_run：远程、生产、部署、分支合并；重装后完整“选校提交—家长确认—面试—结果—门户”全生命周期不属于本次关键页面复验，未重跑；本地五所种子的已有内容全字段纠偏验证未执行。
- 已核实：无新迁移、无构建/部署配置变更；应用保持本票分支运行。仅第 0 步有授权合并，实施分支尚待负责人核对。
- 合并 main 的自动部署是否启用：本次未操作云平台，未能确认。既有 `package.json` prebuild 仍包含生产 UAT 迁移钩子；不能据本地跳过日志声称未来生产构建不会执行迁移。本票自身没有新增数据库迁移。
- 代码回滚可撤销本票两个提交；数据库回滚需另行批准，将已验证的整卷备份恢复到本地卷，不能把它混作在线无损回滚。本次只实际验证了临时卷恢复，未把运行库退回旧状态。
- 删除旧页面不会删除历史表，但代码中保留的历史契约/适配器不再有活跃旧学校 HTTP 入口。后续数据库拆除仍须独立票。
- 独立 QA 仅只读源码核查，无阻塞发现；指出种子重跑仅证明固定编号幂等，此限制已如实记录。
- 本次未访问真实网站、运行爬虫、调用 LLM 服务、读取 Neon 配置、连接非本地数据库或写入真实学校资料。备份为唯一刻意保留的持久本地产物；临时工作树、脚本、恢复容器与卷收尾删除。

## 9. 相对起点的完整应用文件清单

`D` 为删除，`M` 为修改。文档仅新增本报告及同名截图目录。

```text
M	AGENTS.md
D	app/(erp)/admin/crawler/page.tsx
D	app/(erp)/admin/schools/page.tsx
D	app/(erp)/dashboard/loading.tsx
D	app/(erp)/dashboard/page.tsx
D	app/(erp)/schools/[schoolId]/page.tsx
D	app/(erp)/schools/page.tsx
D	app/(erp)/selector/page.tsx
D	app/api/crawler/config/route.ts
D	app/api/crawler/review-decisions/route.ts
D	app/api/crawler/review-queue/route.ts
D	app/api/crawler/schools/route.ts
D	app/api/crawler/summary/route.ts
D	app/api/crawler/tickets/route.ts
D	app/api/v1/admin/schools/[schoolId]/overlays/[overlayRevisionId]/reconciliations/route.ts
D	app/api/v1/admin/schools/change-requests/[changeRequestId]/reviews/route.ts
D	app/api/v1/schools/[schoolId]/change-requests/route.ts
D	app/api/v1/schools/[schoolId]/overlays/[overlayRevisionId]/disables/route.ts
D	app/api/v1/schools/[schoolId]/resolved/route.ts
D	app/api/v1/schools/provisionals/route.ts
D	app/api/v1/schools/route.ts
D	app/api/v1/test-fixtures/schools/route.ts
D	components/crawler/TicketModal.tsx
M	components/layout/AppFrame.tsx
M	components/layout/navigation-registry.ts
M	components/layout/workspace-navigation.ts
D	components/schools/ProvisionalSchoolsPanel.tsx
D	components/schools/SchoolChangeForm.tsx
D	components/schools/SchoolDetail.tsx
D	components/schools/SchoolReviewForm.tsx
M	modules/cases/infrastructure/postgresql-school-target-repository.ts
M	modules/cases/infrastructure/school-target-runtime.ts
D	modules/schools/application/governance-service.ts
D	modules/schools/application/service.ts
M	modules/schools/client.ts
D	modules/schools/crawler-client.ts
D	modules/schools/crawler-server.ts
D	modules/schools/domain/change-history.ts
D	modules/schools/infrastructure/change-command-client.ts
D	modules/schools/infrastructure/change-history-client.ts
D	modules/schools/infrastructure/crawler/client.ts
D	modules/schools/infrastructure/crawler/db.ts
D	modules/schools/infrastructure/crawler/server.ts
D	modules/schools/infrastructure/crawler/snapshot.ts
D	modules/schools/infrastructure/database-test-resolved-fixture.ts
D	modules/schools/infrastructure/directory-client.ts
D	modules/schools/infrastructure/mock-schools.ts
D	modules/schools/infrastructure/postgresql-change-repository.ts
D	modules/schools/infrastructure/postgresql-directory-repository.ts
D	modules/schools/infrastructure/postgresql-provisional-repository.ts
D	modules/schools/infrastructure/postgresql-review-repository.ts
D	modules/schools/infrastructure/production-repository.ts
D	modules/schools/infrastructure/provisional-client.ts
D	modules/schools/infrastructure/resolved-client.ts
D	modules/schools/infrastructure/resolved-view-runtime.ts
D	modules/schools/infrastructure/review-command-client.ts
D	modules/schools/infrastructure/runtime.ts
D	modules/schools/infrastructure/school-governance-runtime.ts
M	modules/schools/public.ts
M	modules/schools/server.ts
M	modules/shared/architecture/module-registry.ts
M	scripts/db/seed-local-trial-demo.ts
M	scripts/db/seed-neon-test-release1.ts
D	tests/fakes/school-change.ts
D	tests/integration/school-change-workflow.test.ts
D	tests/integration/school-governance-workflow.test.ts
M	tests/integration/trial-automatic-task-assertions.ts
M	tests/integration/trial-case-read-assertions.ts
M	tests/integration/trial-member-browser-assertions.ts
D	tests/integration/trial-provisional-school-assertions.ts
D	tests/integration/trial-provisional-school-browser-assertions.ts
D	tests/integration/trial-school-change-assertions.ts
D	tests/integration/trial-school-change-form-assertions.ts
D	tests/integration/trial-school-review-assertions.ts
D	tests/integration/trial-school-review-http-assertions.ts
D	tests/integration/trial-school-review-ui-assertions.ts
D	tests/unit/crawler/snapshot-manifest.test.ts
M	tests/unit/runtime/neon-test-seed.test.ts
D	tests/unit/schools/change-command-client.test.ts
D	tests/unit/schools/change-history-client.test.ts
D	tests/unit/schools/database-test-resolved-fixture.test.ts
M	tests/unit/schools/directory-client-boundary.test.ts
M	tests/unit/schools/manual-directory.test.ts
D	tests/unit/schools/provisional-client.test.ts
D	tests/unit/schools/resolved-client.test.ts
D	tests/unit/schools/review-command-client.test.ts
M	tests/unit/schools/school-options.test.ts
```
