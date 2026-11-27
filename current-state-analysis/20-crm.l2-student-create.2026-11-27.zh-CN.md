# 顾问建学生与本人建档可见范围实施记录

status: partial（功能与本地验收已完成；所选回归测试仍有 9 项既有失败，不作全绿声明）  
owner: backend（主代理承担源码写入、页面和本地自测；独立 QA 只读核查）  
日期：2026-11-28；票据日期与文件名保留 2026-11-27。

## 1. 结论与依据

依据 BR-BASELINE-20261127-v70（顾问本人建档可见性与抓取自动生效）、BR-015（K12 试用等级与授权）Z1（顾问能看到自己建的学生）。L2（顾问试用等级）现在可以建学生、查看和编辑自己建档的学生基本资料，并在其获授权类别中开案件。L3（任务协作试用等级）仍拒绝建档；L1（管理试用等级）行为保持。没有扩大去重处理、合并、删除和监护人维护权限。

应用分支 `codex/l2-student-create` 从 `origin/rebuild/schools` 的 `5a92e97` 出发；报告位于文档分支 `codex/br-v70-l2-visibility-crawler-enable`。未合并、未部署。

## 2. 建档人记录与迁移

新增 `079（记录学生建档人）`：`db/migrations/202611280020_079_record_student_creator.sql`。

- 在学生记录保存可为空的建档人引用，与创建学生、监护人关系、审计和幂等回执处于同一事务。采用学生本身的一项不可变事实，不用可修改的顾问分配关系推断归属。
- 建档人来自已认证服务端实际操作人，不接受客户端传值。数据库校验其与当前操作人一致且属于当前组织的有效账号；后续不可改写。
- 旧学生保持空值，不根据姓名、顾问、历史角色或案件反推建档人。原有组织隔离及行级安全不变。
- 沿用基线生成方式，分支基线为 77 源。临时授予用户表关联权限后收回；没有改历史迁移。
- 回滚：事务内失败由 PostgreSQL 回滚；已安装后需另写纠正迁移，先停用新读取/建档代码，再去除本次触发器、函数、索引和建档人列。后者会丢失新记录的建档人事实，必须另行批准，不能冒充无损回滚。本票未执行这个破坏性回滚。

第一部分 `078（案件引用新学校目录）` 时间为 `202611280010`，本部分为 `202611280020`，顺序满足票据。两个分支不可避免共同修改：`db/migrations/manifest.json`、`db/baselines/one-role/manifest.json`、`scripts/db/generate-one-role-baseline.ts`。以后集成时需按两份源迁移重新生成 **78 源**基线，不可只保留某一边的 77 源清单；本票不合并。

## 3. 范围调用逐处核查

`resolveTrialStudentScope（学生读取范围）` 复用 `resolveTrialStudentAuthorization（学生授权范围）`，返回授权类别与本人建档的集合并集，去重；另外保留原类别集合用于不获扩大的写入动作。

| 调用位置 | 实际影响 |
| --- | --- |
| `modules/crm/infrastructure/postgresql-read-repository.ts:51` | 列表使用并集；同一学生满足两条件仅出现一次 |
| 同文件 `:69` | 详情使用并集，范围外学生不返回 |
| `postgresql-guardian-relationship-repository.ts:79`、`:86` | 关联监护人及关系履历读取跟随可见学生 |
| 同文件 `:465` | 关系写入仍使用原类别集合，不由本人建档增加授权 |
| `postgresql-potential-duplicate-repository.ts:14` | 潜在重复提示读取使用并集；没有改变审核、合并权 |
| `postgresql-profile-maintenance-repository.ts:216` | 本人建档的学生基本资料可修改 |
| 同文件 `:243` | 监护人基本资料修改仍限原类别权限 |
| `postgresql-deletion-review-repository.ts:470` | 删除相关动作保留原类别范围，不扩大 |
| `postgresql-case-intake-owner.ts` 的选项读取、学生加锁检查 | 复用原案件类别授权，再允许类别可见或本人建档学生；未授权类别仍拒绝 |

建档路由契约不接收建档人。既有能力映射已允许 L2 建档、拒绝 L3，未改权限定义；修正的是存储层仍只接受 Founder/L1 的不一致。学生列表按现有建档能力显示入口。建案分类下拉通过已有分类选项接口的授权结果筛选，没有自建一套分类授权；接口不可用时显示不可用，不猜测权限。兼容学生详情已有的预选参数，使建案页可以自动选中该学生。

## 4. 本地浏览器与接口实测

原本地数据库仍是 76 源基线；官方安装器拒绝向已安装旧基线直接覆盖。本次没有清空原数据卷：暂停原容器，用只在本机 5432 端口监听、无持久卷的临时 PostgreSQL 安装本分支基线，再按既有脚本生成合成数据。验收后恢复原容器。因此本次新增的验收学生、案件不会写入负责人原有合成库，也不是已在原库安装完成的声明。

| 账号 | 观察结果 |
| --- | --- |
| `l2-international@local.invalid` | 建立「合成學生 L2 建檔驗證 1128」后自动进入详情，无权限错误；列表看到本人学生；分类下拉只含国际学校，成功建立国际学校案件；建案后列表只出现该学生一次 |
| `l2-local@local.invalid` | 列表只有其类别中的学生，不含上行学生；直接打开其详情显示「找不到學生資料」 |
| `l3@local.invalid` | 导航无学生入口，直接进入新建页显示无权；实际登录后直接 POST 学生接口得到 403 / FORBIDDEN |
| `l1@local.invalid` | 列表同时看见两类别学生及 L2 新学生；实际新建「合成學生 L1 建檔驗證 1128」成功并进入详情 |

浏览器验证过程中发现建案页原来固定列出两类别（后端会拒绝未授权类别），已改为仅列已有选项接口允许的类别，并重新实测。所有账号均非 Founder。

截图由本机浏览器原生截屏返回 JPEG，未伪称 PNG：

- [l1-all-students](20-crm.l2-student-create.2026-11-27/l1-all-students.jpg)
- [l1-created-detail](20-crm.l2-student-create.2026-11-27/l1-created-detail.jpg)
- [l2-case-created](20-crm.l2-student-create.2026-11-27/l2-case-created.jpg)
- [l2-created-detail](20-crm.l2-student-create.2026-11-27/l2-created-detail.jpg)
- [l2-local-detail-denied](20-crm.l2-student-create.2026-11-27/l2-local-detail-denied.jpg)
- [l2-local-list](20-crm.l2-student-create.2026-11-27/l2-local-list.jpg)
- [l2-student-list](20-crm.l2-student-create.2026-11-27/l2-student-list.jpg)
- [l3-create-denied](20-crm.l2-student-create.2026-11-27/l3-create-denied.jpg)

一次地址栏键入丢失冒号，浏览器形成了外部搜索地址；立即中止并改用粘贴进入 localhost。未利用外部搜索结果，未抓取真实网站或引入真实资料；不能声明完全没有发生过外部导航尝试。

## 5. 自动验证与前后对比

所有命令使用仓库要求的 Node.js 22 与现有依赖；没有升级工具链。

| 命令 | 原分支结果 | 本分支结果 |
| --- | --- | --- |
| `node --conditions=react-server --test tests/unit/crm/*.test.ts tests/unit/cases/*.test.ts tests/unit/documents/*.test.ts tests/unit/tasks/*.test.ts tests/unit/notifications/*.test.ts` | 422：410 通过、11 失败、1 跳过 | 425：415 通过、9 失败、1 跳过 |
| `node --conditions=react-server --test tests/unit/access/*.test.ts` | 51 通过、0 失败 | 51 通过、0 失败 |
| `node --conditions=react-server --test tests/integration/one-role-baseline-postgresql.test.ts` | 本票未重跑旧版本完整数据库套件 | 2 通过、0 失败；真实临时 PostgreSQL，含新增建档人与范围断言 |
| `pnpm typecheck` | — | 退出码 0 |
| `VERCEL_ENV=development GIT_SHA=5a92e97 NEXT_DEPLOYMENT_ID=local-l2-create pnpm build` | — | 退出码 0；两个构建前数据库步骤均 skipped_non_production |

选定回归范围实际复现 11 项旧失败，不把用户所述全局 12 项基线冒充本次全量结果。修复其中两项 `student-create-route-contract（学生建档路由契约）` 过时断言：补上现行新监护人类型、三个布尔值与规范化空字段；原来已合法的关系改用真正无效值检验拒绝。新增拒绝客户端伪造建档人的断言；没有放宽业务校验。另将存储测试里 L2 缺少对应角色绑定时的查询预期改为 L2，仍验证拒绝且无写入。

新增三项范围单元测试：并集去重且保留原类别集合；另一顾问与未知建档人不获额外访问；L1/L3/停用/历史无等级行为。完整数据库套件新增真实事务断言：L2 创建及幂等重放、建档人不可篡改、详情/列表可见、仅授权类别可建案、建案后不重复、L1 不变及 L3 拒绝。测试中的监护人、关系及删除原有断言继续运行。

仍失败的 9 项（均在本次修改前已失败）：

- allows review for Founder, Advisor and Data Reviewer while merge stays Founder-only
- candidate creation hashes only the canonical request and produces PII-free effects
- rejects invalid list enums before persistence
- returns the repository candidate comparison pair without canonicalizing either profile
- duplicate review entry and commands use capabilities only
- merge and correction preserve history, use synchronous locks and authoritative refresh
- P4 Case Documents route remains independent from Portal/Contractor
- DOC-02 permanent browser gate owns real dependencies without committing a malicious signature
- Document routes use authoritative components and Case detail mounts the panel

未新增失败。上述九项未在本票顺带修复。跳过项保留测试原有条件，未通过改断言隐藏失败。

## 6. 文件清单

- `app/(erp)/students/page.tsx`
- `components/crm/CaseIntakeWorkspace.tsx`
- `db/baselines/one-role/manifest.json`
- `db/migrations/manifest.json`
- `modules/crm/infrastructure/postgresql-case-intake-owner.ts`
- `modules/crm/infrastructure/postgresql-deletion-review-repository.ts`
- `modules/crm/infrastructure/postgresql-guardian-relationship-repository.ts`
- `modules/crm/infrastructure/postgresql-profile-maintenance-repository.ts`
- `modules/crm/infrastructure/postgresql-student-create-repository.ts`
- `modules/crm/infrastructure/trial-student-scope.ts`
- `scripts/db/generate-one-role-baseline.ts`
- `tests/integration/trial-case-intake-assertions.ts`
- `tests/unit/crm/postgresql-student-create-repository.test.ts`
- `tests/unit/crm/student-create-route-contract.test.ts`
- `db/baselines/one-role/generated/077_202611280020_079_record_student_creator.sql`
- `db/migrations/202611280020_079_record_student_creator.sql`
- `tests/integration/l2-student-creator-assertions.ts`
- `tests/unit/crm/trial-student-creator-scope.test.ts`

## 7. 发布、未执行与风险

- 未合并到任何分支，未部署，未连接非本地数据库，未读取 `.env.migration.neon-*`，未运行爬虫，未使用真实学生或学校资料。
- `package.json` 的构建前步骤仍可能在生产部署模式执行旧迁移；本地构建明确使用 development，两步骤均实际返回非生产跳过。本次没有改部署配置或构建脚本，新增 079 不由这些旧的限定脚本自动安装。远程自动部署设置未能确认，不得把本地构建视为可直接合并上线。
- not_run：生产/共享环境、向负责人原库安装新基线、已提交迁移的破坏性回滚、全仓库完整测试、逐页浏览器监护人写入/删除/合并。此次不扩大这些操作权限。
- 已核实与推断分开：上表是实际证据；未来两个应用分支同时集成后的 78 源基线尚未生成或验证，不能据单分支通过推断集成后通过。

## 8. 收尾核对

已恢复原本地数据库和 `rebuild/schools` 基点应用，非 Founder 账号登录 303、身份读取 200。原库新目录仍为 5 所、案件学校目标仍为 0；没有把临时验收数据写回原库。临时容器、基点测试副本、临时脚本和凭据文件已清理；唯一卷为 `tianxing-local_tianxing_postgres_data`。新功能仅在临时验收库验证，未安装到负责人原库。应用提交 `b701e46` 已推送；文档基线提交 `4cd8872` 及本报告均在本票文档分支，未合并。
