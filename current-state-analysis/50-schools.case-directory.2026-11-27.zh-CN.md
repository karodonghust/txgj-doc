# 案件接入新学校目录：实施记录

status: partial（代码及一次性本地数据库验证完成；现用库安装与浏览器验收受阻，禁止合并）
owner: backend

执行日期：2026-11-28。应用分支 `codex/case-school-directory` 基于 `5a92e97`；文档分支 `codex/case-school-directory-report` 基于 `13da416`。第 0 步已按授权将精确提交 `d97d2a9` 无冲突合入文档 main 并推送，合并提交 `13da4167e1a9937f7d5a1b2bb2c397920ca71065`。本票实施分支未合并。

遵守 BR-051（学校目录与数据变更）v62 P11（学校停用／退场）：停办学校照常可选；选项与已选名单显示纯信息标记，不加限制。负责人撤回排除停办学校的要求后，不作相关需求补充登记。主代理写入、自测；独立 QA（质量核查）只读查源码，不操作 Git、数据库或环境。

## 新引用设计与已核实范围

新增 schools_directory_references（选校时学校资料记录），保存目录稳定编号、当时目录版本、学校级资料（含中英文名和停办标记）及内容校验值。选择时在既有提交事务里锁定目录版本，再写入不可变记录；过期选项拒绝，不静默换成新资料。名单条目与申请目标仍使用既有传输字段名，但外键指向新记录。家长确认继续从名单生成目标，直接创建目标的旧命令仍拒绝，不绕过 BR-033（候选学校名单确认）。

候选名单、申请目标、面试任务事实和门户校名改读固定记录；门户按引用编号读名称，避免同校不同版本相互覆盖。旧表、旧页面及三校 seed 保留，不迁移、不按名称匹配。快照只固定当前这些入口所用的学校级展示资料，不宣称固定全部 23 项：11 项校址资料未被复制，本票这些入口不展示它们；后续若展示，须明确固定资料范围后补充。

证据：新增迁移 `db/migrations/202611280010_078_case_directory_references.sql`；学校选项仓储、案件名单查询仓储、目标查询仓储、面试事实仓储、案件及学校门户读取适配器；完整文件清单见末节。历史目标直接创建的路由仍返回拒绝，其仓储旧创建分支未作为本票可用入口；目标来自名单确认。历史目标工作区的三项选项上限仍保留，实际候选名单通过带游标的正式学校选项接口读取。

## 本地引用重查（已核实）

仅连接容器 `tianxing-local-postgres-1` 的本地数据库 `tianxing`，使用 `tianxing_app`，开启只读事务并设置既有合成组织上下文，查询后回滚；没有禁用行级安全或修改权限。组织计数为 1。

| 对象 | 当前行数/引用数 |
| --- | ---: |
| cases_candidate_school_list_versions（候选名单版本） | 0 |
| cases_candidate_school_list_items（候选名单条目） | 0 |
| cases_school_targets（申请目标） | 0 |
| cases_school_target_assignments（目标分工） | 0 |
| cases_school_target_transition_facts（目标流转事实） | 0 |
| tasks_tasks.school_target_id（任务学校目标引用） | 0 |
| cases_case_outcomes.school_target_id（案件结果学校目标引用） | 0 |

查询口径：`BEGIN READ ONLY; SET LOCAL app.organization_id='51000000-0000-4000-8000-000000000001';`，各表 `SELECT count(*)`；任务及案件结果加 `WHERE school_target_id IS NOT NULL`；`ROLLBACK;`。本结果只覆盖当前本地环境，不代表将来执行或其他环境。

## 迁移、权限与撤回

仅追加 078，更新迁移清单、固定源数量/摘要并重新生成 77 源基线。没有改历史迁移、构建或部署配置。新表强制组织行级安全，应用仅能读/插入；触发器拒绝改写、删除及截断，插入必须与当前目录事实相符。现有候选/目标外键改为新引用。关联权限与已废弃函数执行权限只在安装事务内临时打开并收回。空引用前置检查临时取消 FORCE 后检查所有行，再恢复 FORCE，沿用既有 036 做法；失败回滚整个安装事务。

撤回界限：安装事务失败自动回滚，一次性 PostgreSQL 的 dry-run 已验证无残留。若已提交且引用仍为零，可另写回退迁移恢复旧外键、旧函数定义并撤除新增函数/空表；必须先确认零引用。已有新引用时不得直接删除记录、改绑旧学校或自动降级，须另行决定保留与回退方案。本票未执行安装后反向撤回，不能声称已验证该回退操作。

## 实际验证

| 命令/操作 | 结果 |
| --- | --- |
| `node --conditions=react-server --test tests/unit/cases/*.test.ts tests/unit/portal/*.test.ts tests/contract/p2-be-04-candidate-list-routes.test.ts tests/migration/p2-be-04-candidate-list-case-flow-boundary.test.ts` | 基点 114 通过/0 失败/0 跳过；本分支 114 通过/0 失败/0 跳过 |
| `node --conditions=react-server --test tests/integration/one-role-baseline-postgresql.test.ts` | 2 通过/0 失败；真实一次性 PostgreSQL 17，空跑/安装、权限/RLS、名单提交、L1 审核、家长确认、任务链路；新增停办可选、目录改名后旧名单名称不变、不可变记录拒绝 UPDATE 断言 |
| `pnpm typecheck` | 通过 |
| `VERCEL_ENV=development GIT_SHA=5a92e97 NEXT_DEPLOYMENT_ID=local-case-directory pnpm build` | 通过；两个 prebuild 远端迁移钩子均明确 skipped_non_production |
| `pnpm db:baseline:local:dry-run` | 失败，preflight_database_inspection，未开启写入事务 |

断言调整：两个候选名单单测夹具加入固定校名与停办布尔值，并保留严格解码和精确投影断言；真实数据库夹具改建新目录合成学校，不再插入旧爬虫快照供案件选校。没有放宽业务断言。上述是针对性前后对比，不冒称全仓库已知 12 项失败已全部复跑。

## 阻塞、not_run 与尚未覆盖的风险

现用本地库的只读检查确认已安装 76 源、658 个 public 对象，既有基线工具仅允许空库安装，拒绝此次新基线。没有清空现用库或自行设计另一套安装方式。因此浏览器完整流程、L1/L2 截图、现用库改名后回看、结果与门户端到端验收均 not_run；未取得 Local Dev accepted。需先放行保留现有合成资料的增量安装方式或另设验收环境，不能直接合并本分支。

已核实：一次性数据库实际运行；未触碰非本地数据库、未访问真实网站、未运行爬虫、未清理四校、未向新目录承接旧资料；未使用 Founder 浏览器会话。推断：当前读取链路应保持固定校名，但实际浏览器与门户最终渲染未验证。独立 QA 提醒的校址快照范围及旧目标工作区选项上限已如实限定。合入 main 的自动部署是否发生未能确认；本票不合并、不部署，prebuild 生产钩子仍存在，不将本地跳过视为远端保证。

## 改动文件

新增：迁移 078 及生成文件 `db/baselines/one-role/generated/077_202611280010_078_case_directory_references.sql`。

修改：

- `app/api/v1/cases/[caseId]/candidate-lists/route.ts`
- `app/api/v1/schools/options/route.ts`
- `components/cases/CandidateListWorkspace.tsx`
- `components/cases/candidate-list-client.ts`
- `db/baselines/one-role/manifest.json`
- `db/migrations/manifest.json`
- `modules/cases/application/candidate-list-query-service.ts`
- `modules/cases/application/portal-read-port.ts`
- `modules/cases/infrastructure/postgresql-candidate-list-query-repository.ts`
- `modules/cases/infrastructure/postgresql-interview-task-request-facts.ts`
- `modules/cases/infrastructure/postgresql-portal-read-adapter.ts`
- `modules/cases/infrastructure/postgresql-school-target-repository.ts`
- `modules/external-portal/infrastructure/postgresql-repository.ts`
- `modules/schools/application/school-options-service.ts`
- `modules/schools/infrastructure/postgresql-portal-read-adapter.ts`
- `modules/schools/infrastructure/postgresql-school-options-repository.ts`
- `scripts/db/generate-one-role-baseline.ts`
- `tests/integration/trial-candidate-assertions.ts`
- `tests/unit/cases/candidate-list-client.test.ts`
- `tests/unit/cases/p2-be-04-candidate-list-query.test.ts`
