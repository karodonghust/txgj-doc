# 案件接入新学校目录：实施记录

status: partial（代码、数据库测试及选校至家长确认浏览器链路已验证；面试／结果／门户完整浏览器链路未完成，不作整票通过声明）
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

现用本地库只读检查确认已安装 76 源、658 个 public 对象；工具拒绝向已有基线直接覆盖。后来采用独立本地验收环境：停止原容器但保留原数据卷；另启仅监听本机 5432 的临时 PostgreSQL（临时内存存储、无持久卷），使用官方基线工具 dry-run/apply 与既有合成 seed。两步安装及 seed 均完成。验收数据不写入负责人原库；原库不清空、不导入，验收后恢复原容器。

### 补充浏览器实测（2026-11-28）

1. L2 国际类别顾问从新目录页面创建「合成目录案件选校」。合成案件已有背景资料未填；通过现有授权 API 写入 15 项合成背景资料，浏览器点击完成背景收集，未绕过阶段约束。
2. 浏览器从新目录选择该校、填写截止时间、提交候选名单，显示待审核及固定校名。
3. L1 登录后审核通过，仍要求家长确认。首次确认失败：分钟级默认时间早于同分钟内带秒的审核时间，数据库既有 `cases_candidate_lists_timestamps_check（名单时间顺序校验）` 拒绝，服务器错误码 23514。重新进入页面使用晚于审核的时间后确认成功，显示「已自動建立 1 項申請任務」。未改时间校验或审核规则。
4. 申请页显示新目录校名。返回目录将名称改为「合成目录改名后」，再打开案件申请页，仍显示原「合成目录案件选校」：实际浏览器验证固定引用不会随目录改名改变。
5. 目录可以标记已停办；停办校可选与已选纯信息显示由真实 PostgreSQL 套件覆盖。浏览器本轮未再提交第二个含停办标记的新名单，不冒称这一点已做浏览器实操。
6. 后续完整流程受既有页面能力阻碍：申请页显示状态／任务「未提供」、操作「唯讀」，面试页显示没有可登记的已提交申请。`components/cases/F3CaseSection.tsx:34` 起只渲染文本而不提供提交动作；`app/api/v1/cases/[caseId]/school-targets/route.ts:73` 起既有投影没有任务状态和允许动作。核对基点 `5a92e97`，同样代码已存在。未为绕过此问题改权限、阶段规则或伪造已提交状态。

浏览器 **not_run**：申请提交后的面试登记、派生面试任务、结果、家长门户最终校名全流程；安装后反向回退。自动数据库套件已运行任务链路，不替代这些浏览器步骤。整体尚未取得 Local Dev accepted。

截图（原生 JPEG，均为合成数据）：

- [名单已提交](50-schools.case-directory.2026-11-27/candidate-submitted.jpg)
- [申请目标](50-schools.case-directory.2026-11-27/application-target.jpg)
- [面试前置阻碍](50-schools.case-directory.2026-11-27/interview-prerequisite.jpg)
- [目录改名](50-schools.case-directory.2026-11-27/directory-renamed.jpg)
- [申请仍保留旧校名](50-schools.case-directory.2026-11-27/application-keeps-old-name.jpg)

补充广范围前后对比：`node --conditions=react-server --test tests/unit/crm/*.test.ts tests/unit/cases/*.test.ts tests/unit/documents/*.test.ts tests/unit/tasks/*.test.ts tests/unit/notifications/*.test.ts`，基点与本分支均 **422 项：410 通过、11 失败、1 跳过**，没有新增失败。与用户所述全局 12 项基线覆盖范围不同，不宣称所有测试均已运行。

已核实：未触碰非本地数据库、未运行爬虫、未清理四校、未向新目录承接旧资料、未使用 Founder 会话。推断：面试及门户读取已换固定记录，但最终浏览器渲染未完成。独立 QA 提醒的校址快照范围和旧目标选项上限已限定。合入 main 是否自动部署未能确认；本票不合并、不部署，生产 prebuild 钩子仍存在，不将本地跳过视为远端保证。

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

## 收尾核对

临时验收容器已删除；原 `tianxing-local-postgres-1` 已恢复并健康，唯一数据卷为 `tianxing-local_tianxing_postgres_data`。在原库按既有 L1 合成身份只读核对：新目录仍为 5 所，案件学校目标仍为 0。应用工作目录回到 `rebuild/schools` 的 `5a92e97`，开发服务已启动，非 Founder 本地账号登录返回 303，身份读取返回 200。原库尚未安装本票迁移；不能在当前恢复的页面上验收本票新功能。

本票临时脚本、凭据文件、测试日志和基点测试副本已清理。应用仅留原有未跟踪 `ui-style-c/`；未提交或修改 `AGENTS.md`。新增实现分支没有合并。
