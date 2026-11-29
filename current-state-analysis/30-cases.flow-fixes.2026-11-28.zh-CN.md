# 案件流程断点修复与本地数据库重装

status: pass（2026-11-28 续票已完成完整本地浏览器链路；历史未完成记录保留，最新结论见第 8 节）
owner: backend（主代理负责源码、页面、自测与本地重装；独立 QA 只读核查）  
日期：2026-11-28，时区 Asia/Singapore（UTC+08:00）。

## 1. 范围与分支

- 应用集成分支 `codex/integrate-case-dir-l2`：`9d7ef6e`，已推送，未合入 `rebuild/schools`。
- 本票应用分支 `codex/case-flow-fixes`（`e9ab41b`，已推送）从上述提交创建；文档分支 `codex/case-flow-fixes-report` 从第 0 步后的 `origin/main`（`bc86b49`）创建。均只提交、推送，不合并。
- 第 0 步文档 main 的两个合并提交：`05a1ae1`、`bc86b49`，此前已推送。
- 最终开发服务恢复到集成分支；本报告的修复分支不是默认运行版本。原有未跟踪 `ui-style-c/` 未修改、未提交。

## 2. 第二部分：备份与重装（已核实）

仅操作指定本地容器 `tianxing-local-postgres-1`、数据库 `tianxing`、数据卷 `tianxing-local_tianxing_postgres_data`。无其他环境变更，无非合成资料导入。

### 2.1 整卷备份及恢复验证

- 备份文件：`/Users/karo/Backups/tianxing/2026-11-28-case-dir-l2/tianxing-volume.tar.gz`
- 大小：`12928309` 字节。
- SHA256：`e89b372bc7f4eab59e3ff3806419be7ecadc882f9ba821680481cd06f6e4a654`。
- 镜像：`postgres:17.10-alpine3.24`；镜像 ID：`sha256:742f40ea20b9ff2ff31db5458d127452988a2164df9e17441e191f3b72252193`。
- 先停止原容器，再用一次性容器只读挂载原卷，执行 `tar -czpf`；打包文件保存在上述仓库外目录，不提交、不上传。
- 解包到新临时卷 `tianxing-backup-verify-20261128`，用相同镜像启动同名临时容器，仅发布 `127.0.0.1:55432`。
- 只读口径：`BEGIN READ ONLY`，设置原 `app.organization_id`，分别计数后 `ROLLBACK`。学生 **3**、监护人 **3**、案件 **2**、任务 **4**，与原库一致。按本票标准备份验证通过。
- 临时容器与临时卷均已删除。未启用 postgres 登录、未改变角色权限或关闭行级安全。
- 原 `tianxing.INCOMPLETE.dump` 保留原名，`982144` 字节，明确不是有效备份，不用于恢复。

### 2.2 原卷重装及检查

备份验证通过后清空指定卷，启动原容器，按顺序执行：

```sh
pnpm db:baseline:local:dry-run
ONE_ROLE_BASELINE_APPLY_CONFIRM=tianxing-one-role-v1 pnpm db:baseline:local
pnpm db:seed:local-release1
pnpm db:seed:local-trial-demo
```

官方安装器报告 78 源迁移、79 生成文件、669 个 public 对象、所有权和强制行级安全检查通过；空跑回滚无残留，实际安装完成。标准 seed 成功。

标准 seed 只生成旧学校合成数据，不生成新目录五校。因此另外沿用 `DirectoryStructureStore`、L1 合成操作人和 `synthetic-manual` 来源，创建五所全新合成目录学校（合成目录学校1–5）。不是从备份导入或声称保留原五校身份。补充生成沿用现有校址字段模式和履历机制。

重装后用 L1 合成上下文只读确认：新目录 **5**；`schools_directory_references`（选校时学校资料记录） **0**；`cases_school_targets`（申请目标） **0**；`crm_students.created_by_user_id`（建档人字段）存在。结果表已存在，第三部分无新增迁移、无基线版本变化。

通过官方 provision 工具为九个本地合成账号初始化登录凭据，密码只保存在仓库外权限 0600 文件，未进入报告、日志或 Git。九个账号均通过实际 HTTP 登录返回 303 到工作页，并立即退出返回 303：Founder、Admin、Advisor、第二 Advisor、Contractor、L1、国际 L2、本地 L2、L3。

Founder 仅登录与退出，未读取业务页面、未进行业务操作。使用时段：**2026-11-28 09:26:45.539–09:26:45.861（UTC+08:00）**。证据在备份目录 `login-checks.json`。

### 2.3 恢复方式（说明，未对原卷执行恢复）

先停止本地开发服务。以下步骤将覆盖重装后的库；如需保留当前合成验收数据，应先另行备份。

```sh
shasum -a 256 /Users/karo/Backups/tianxing/2026-11-28-case-dir-l2/tianxing-volume.tar.gz
docker stop tianxing-local-postgres-1
docker run --rm --network none --entrypoint sh \
  -v tianxing-local_tianxing_postgres_data:/reset postgres:17.10-alpine3.24 \
  -c 'find /reset -mindepth 1 -maxdepth 1 -exec rm -rf {} +'
docker run --rm --network none --entrypoint tar \
  -v tianxing-local_tianxing_postgres_data:/restore \
  -v /Users/karo/Backups/tianxing/2026-11-28-case-dir-l2:/backup:ro \
  postgres:17.10-alpine3.24 -xzpf /backup/tianxing-volume.tar.gz -C /restore
docker start tianxing-local-postgres-1
```

启动后重复上述只读计数核对。恢复的是原 76 源库，应使用对应 `rebuild/schools`（`5a92e97`）代码，而非把新 78 源代码与旧库视为兼容。整卷恢复同时恢复原凭据。详细本机说明保存在备份目录 `RESTORE.md`。

## 3. Git 历史调查（已核实）

检查 `git log --all -- components/cases/F3CaseSection.tsx`、`git show 34761df:components/cases/F3CaseSection.tsx` 以及 `fd9268c` 的父版本。

- `34761df` 引入的该组件已只渲染状态、任务和 allowed_actions 文本，不存在可点击的提交申请表单。
- `fd9268c`（共享 UI 标准迁移）前也是只读展示；该迁移没有删除提交申请动作。
- 正式申请子页挂载 F3 组件；另一个 `SchoolTargetsPanel` 同样明确只读。状态字典没有 preparing/submitted 等目标状态，导致已有状态也显示“未提供”。
- 现有任务详情已有申请准备、接受、完成与提交证据表单；面试子页已有邀请登记及派生任务恢复功能。
- 结果登记路由此前恒返回冲突；旧 outcome-runtime 恒抛出不可用。旧实施记录的案件阶段已不符合现行需求，未直接启用。

结论：在本次检查到的正式历史中，这是申请页从未接入既有任务动作的断点，不能归因于此次 UI 迁移。其他不可达或未提供历史是否曾有完整动作：**未能确认**。

## 4. 修复及业务依据

| 动作／修复 | 当前依据 | 实施内容 |
| --- | --- | --- |
| 提交申请 | BR-035（申请准备与提交 Task）、BR-037（Task 通用规则）、BR-015（K12 试用等级与授权） | 从已授权任务 API 读取真实任务、状态和 allowed_actions，按目标关联；“提交申请”进入原任务详情，沿用接受任务、清单、提交时间／渠道／提交人和参考号／凭证要求。不提供直接改 submitted 的捷径。 |
| 登记面试 | BR-036（面试辅助 Task）、BR-034（SchoolTarget 状态） | submitted 目标及既有服务端权限满足时链接现有面试页面；保留邀请凭证、面试资料、幂等派生任务及重试逻辑。 |
| 登记结果 | BR-034（SchoolTarget 状态）、BR-015（K12 试用等级与授权） | 支持 submitted/interview → waitlisted/accepted/rejected，waitlisted → accepted/rejected。表单记录结果、日期、来源和来源参考；复用既有结果表与历史版本机制。 |
| 家长确认时间 | BR-033（候选学校名单确认）、本票明确时间修正要求 | 默认时间保留毫秒且不早于批准时间；过早／未来／无效时间显示可读提示；服务端在同事务锁定版本并预检，数据库时间约束不变。 |

结果登记实时检查试用等级、有效绑定、案件类别、案件活动状态、目标归属与版本；目标、结果历史、审计、outbox 和幂等回执同事务提交。重复请求回放历史回执，权限撤销后不允许回放。结果事件命名 `cases.school_result_recorded`，不把候补或录取称为终态，不自动结案。

本次结果登记面向显式试用等级 Founder/L1/L2；L3 拒绝。无试用等级的历史角色不因此获得新入口。家长接受／拒绝 offer、结果纠错及撤回不在新增三种结果动作中，未作完成声明。现行规则足以实施本票三种学校结果，未将技术缺口伪称为缺失业务规则。

页面使用共享 UI 组件；新增结果表单和动作文案登记中英文词典。家长时间的旧源码断言要求分钟级 max，已改为检查明确校验与毫秒精度，另用行为测试验证过去／未来拒绝，不通过放宽数据库约束消除错误。

## 5. 浏览器实测与阻塞

已核实：本机 Chrome 使用 L2 国际顾问登录，建立“合成學生流程1128”及合成主要监护人，进入详情成功。随后打开建立案件页面。

![L2 建学生成功](30-cases.flow-fixes.2026-11-28/l2-student.jpg)

完整链路未完成：本聊天浏览器连接返回 `Local browser access is unavailable for this chat`。改用原生 Chrome 控制后可登录、建学生，但建立案件的原生类别下拉框多次通过菜单项、键盘、坐标及设置值尝试均未改变选择，部分调用返回控制状态变化错误。不能确认这是应用下拉框缺陷，还是本次原生控制工具问题；未绕过页面操作来冒充浏览器通过。

本节唯一截图只证明 L2 建学生；**没有**开案、选校、L1 审核、同分钟家长确认、提交申请、面试及派生任务、结果、家长门户完整浏览器截图。数据库测试不能替代这些浏览器证据。完整 Local Dev accepted 尚未达到。

## 6. 自动检查与前后对比

| 命令 | 集成分支基点 | 修复分支 |
| --- | --- | --- |
| `node --conditions=react-server --test tests/unit/crm/*.test.ts tests/unit/cases/*.test.ts tests/unit/documents/*.test.ts tests/unit/tasks/*.test.ts tests/unit/notifications/*.test.ts` | 415 通过 / 9 失败 / 1 跳过 | 417 通过 / 同 9 失败 / 1 跳过 |
| `node --conditions=react-server --test tests/unit/cases/*.test.ts tests/unit/portal/*.test.ts tests/contract/p2-be-04-candidate-list-routes.test.ts tests/migration/p2-be-04-candidate-list-case-flow-boundary.test.ts` | 114 通过 | 116 通过 |
| `node --conditions=react-server --test tests/unit/access/*.test.ts` | 51 通过 | 51 通过 |
| `node --conditions=react-server --test tests/integration/one-role-baseline-postgresql.test.ts` | 2 通过 | 2 通过，真实临时 PostgreSQL 17 |
| `pnpm typecheck` | 退出码 0 | 退出码 0 |
| `VERCEL_ENV=development GIT_SHA=9d7ef6e NEXT_DEPLOYMENT_ID=local-case-flow-fixes pnpm build` | 同方式通过 | 通过；远端迁移钩子均 skipped_non_production |

数据库套件新增：过早家长确认明确拒绝；L2 候补登记、L1 录取、拒绝结果分支；L3 与撤销类别权限后的拒绝；精确错误码、过期版本和非法状态边拒绝；幂等重放及不可变结果历史。原申请完成、面试邀请／派生任务等断言继续通过。未新增最终失败。

九项既有失败与先前 L2 报告相同，涉及旧重复审核／合并、文件及页面边界断言；未在本票扩大范围修复。日志保存在本机备份目录，不提交可能包含运行上下文的完整日志。

独立 QA 只读复核未发现当前 L1/L2 结果路径的实质越权或事务拆分；要求披露历史角色范围、浏览器证据缺口，并补充精确错误码、L1 与撤销授权测试，已按对应范围补充。

## 7. 文件与未验证范围

应用修改：

- `app/api/v1/cases/[caseId]/school-targets/[targetId]/outcomes/route.ts`
- `components/cases/CandidateListWorkspace.tsx`
- `components/cases/F3CaseSection.tsx`
- `components/cases/SchoolResultForm.tsx`
- `components/cases/guardian-confirmation-time.ts`
- `i18n/en.json`、`i18n/zh-TW.json`
- `modules/cases/infrastructure/postgresql-candidate-list-repository.ts`
- `modules/cases/infrastructure/school-result-runtime.ts`
- `modules/cases/server.ts`
- `tests/integration/trial-automatic-task-assertions.ts`
- `tests/integration/trial-candidate-assertions.ts`
- `tests/unit/cases/candidate-list-workspace.test.ts`
- `tests/unit/cases/guardian-confirmation-time.test.ts`

文档仅新增本报告及其实际截图。

not_run：完整本地浏览器链路及其余截图、家长门户选校旧名浏览器核对、移动端／键盘完整验收、无试用等级历史角色结果登记、对原卷实际恢复、生产／共享环境与云部署。暂停／结案状态结果登记未独立完成浏览器验收。自动测试为辅助证据，不能推断这些范围通过。

远程自动部署配置：未能确认。此次无合并到 main、无部署；本地构建已明确跳过非本地迁移钩子。修复无数据库迁移，78 源基线保持。


## 8. 续票：合并、固定本地密码与完整浏览器验收

本节为最新结论，取代第 5、7 节关于完整浏览器链路未完成的状态；前文保留历史事实。owner: backend（主代理写入、自测；独立 QA 只读审阅）。

### 8.1 分支与账号（已核实）

- fetch 后确认 `origin/codex/integrate-case-dir-l2` 为 `9d7ef6e`，无冲突以 `--no-ff --no-edit` 合入 `rebuild/schools`；合并提交 `257918f4e753d58db4056f65db6d3cd9c6d608aa`，已推送。
- 修复分支新增提交 `e60cea1`，已推送；修复及报告分支没有合并。
- 九个本地合成账号均由官方 `db:provision:local-identity --rotate` 重设为票据约定固定密码，并逐个实际登录返回 303 到相应工作页、退出返回 303。首次未带 rotate 的调用被工具拒绝且回滚；随后使用官方轮换选项成功。
- Founder 仅登录／退出，没有读取业务页：2026-11-28 **10:20:37.061–10:20:37.289（UTC+08:00）**。本节完整业务链路不使用 Founder。
- 九账号全部验证通过后，已删除仓库外的 `local-login-password.txt`。证据为备份目录 `login-fixed-checks.json`，不含密码。原卷备份及不完整导出均保留。

### 8.2 工具与验收过程（已核实）

使用仓库现有 `playwright-core 1.55.0`，`channel: chrome` 驱动已安装 Chrome；没有安装依赖或下载浏览器。业务页面仅访问 localhost；浏览器上下文拦截非 localhost/127.0.0.1 请求。驱动辅助脚本及合成邀请文件位于 `/tmp/txgj-case-flow-browser-20261128/`，未提交。主链路在持久化 Node 执行环境逐步驱动，按实际页面读取定位控件；不是一次无人工调整的回放脚本。

工具绕过：原生 Chrome 菜单控制的问题以 `selectOption` 解决。包的 ESM 入口加载失败，改用 `createRequire` 加载已有 CommonJS 入口；部分表单标签定位不匹配，改按实际 select 顺序或既有 id 定位。点击后等待页面状态再截图，不用数据库写入替代 UI 操作。

完整链路：国际 L2 建立新合成学生／监护人 → 建案并指派自己为主要顾问 → 填完背景必填项并完成背景收集 → 从新目录选择“合成目录学校1”并设置申请截止时间 → 提交候选名单 → L1 批准 → L2 代录家长确认 → 申请目标及自动申请任务 → 接受任务、填写提交和清单证据、完成提交 → 登记面试邀请、自动派生面试支援任务 → 登记录取结果 → L2 签发家长只读入口 → L1 将目录名称改为“合成目录学校1－选校后改名” → 独立无内部登录上下文进入家长门户，仍显示“合成目录学校1 · 已錄取”，随后退出。

同分钟确认：审核与家长决定均为 10:25。将默认时间截到分钟后提交，页面显示“家長確認時間不能早於這份名單的審核通過時間，請核對後再提交。”；恢复默认毫秒时间 `10:25:53.322` 后成功确认，未放宽数据库约束。

面试邀请要求安全文件：通过文件登记和上传页面上传纯合成 PNG，实际完成本地扫描并可使用后再选择为邀请凭证。先尝试 TXT 被页面按允许类型拒绝，改为受支持 PNG；没有绕过扫描或直接改库。登记文件名为“合成面試邀請1128.pdf”，上传的实际内容类型为 PNG，不代表真实外部申请。

### 8.3 发现及修复的网站断点

1. 本地 `.env.local` 缺少门户签名配置，返回 503。补齐本机签名配置并重启，值不写入日志、报告、Git。它不是账号密码。敏感操作的重新认证过期返回 401，通过正常重新登录恢复。
2. 当前 L2 主要顾问被旧 `advisor` 角色检查拒绝签发。依据 BR-060（Guardian Portal 核心边界）、BR-063（Guardian Portal 授权）及 BR-015（试用等级与授权），允许 `advisor/l1/l2` 作为候选调用角色；数据库仍要求本案当前主要顾问，L1 不是因为等级就能给他人案件签发。
3. 内部签发、幂等重放、公开兑换和已有会话读取均实时核验试用成员、有效角色绑定和案件类别；分类撤销、停用、降级或主要顾问变更后拒绝。未登记过试用体系的历史顾问沿用原路径；已登记但停用的成员不回退旧权限。分类通过 Cases 读取端口提供，未跨模块直读私有表。

本次新增源码范围仅六个文件：`modules/cases/application/portal-read-port.ts`、`modules/cases/infrastructure/postgresql-portal-read-adapter.ts`、`modules/external-portal/application/service.ts`、`modules/external-portal/infrastructure/postgresql-repository.ts`、`tests/integration/portal-repository-contract.test.ts`、`tests/unit/portal/service.test.ts`。无新迁移。

独立 QA 只读复核未发现阻止交付的新增越权问题。现存限制：部分 `PORTAL_CONTEXT_MISMATCH` 拒绝仍被内部路由呈现为 503；拒绝仍有效，但提示不够准确，本票未扩改此错误映射。

### 8.4 最终验证与前后对比

| 检查 | 上轮结果 | 本轮最终结果 |
| --- | --- | --- |
| CRM／cases／documents／tasks／notifications 回归，同第 6 节命令 | 417 通过、9 既有失败、1 跳过 | 相同；无新增失败 |
| 第 6 节 cases／portal 范围，加 `tests/integration/portal-repository-contract.test.ts` | 原范围 116 通过 | 扩展范围 127 通过 |
| `tests/integration/one-role-baseline-postgresql.test.ts` | 2 通过 | 真实临时 PostgreSQL 2 通过 |
| `pnpm typecheck` | 通过 | 通过 |
| 本地构建，第 6 节方式，GIT_SHA=e9ab41b、NEXT_DEPLOYMENT_ID=local-case-flow-browser | 通过 | 通过，远端迁移钩子跳过 |
| 完整本地浏览器链路 | 未完成 | 通过，含同分钟确认及目录改名后的门户旧名 |

新增门户拒绝／重放场景使用模拟数据库 runner 的契约测试，不能声称它们全部在真实 PostgreSQL 上逐项演练；真实数据库套件与实际浏览器成功链路是独立证据。中途测试 fixture 未支持新增查询及 TypeScript 字面量类型过窄已修正，最终无新增失败。日志留在本机临时目录。

本轮 Local Dev accepted 仅指上述指定桌面业务链路。not_run：移动端／完整键盘验收、所有历史角色的结果登记、暂停／结案状态的独立浏览器验收、真实 PostgreSQL 中逐项撤权场景、对原卷恢复、共享／生产／云部署。没有将修复合入集成分支。结束后的开发服务按本票恢复到 `rebuild/schools` 的 `257918f`，因此默认运行版本不包含本修复分支。

### 8.5 每步实际截图

**L2 建学生**

![L2 建学生](30-cases.flow-fixes.2026-11-28/01-student.png)

**L2 建案成功**

![L2 建案成功](30-cases.flow-fixes.2026-11-28/02-case.png)

**新目录选校**

![新目录选校](30-cases.flow-fixes.2026-11-28/03-directory-selection.png)

**提交候选名单**

![提交候选名单](30-cases.flow-fixes.2026-11-28/04-candidate-submitted.png)

**L1 审核通过**

![L1 审核通过](30-cases.flow-fixes.2026-11-28/05-l1-approved.png)

**同分钟过早时间提示**

![同分钟过早时间提示](30-cases.flow-fixes.2026-11-28/06a-confirm-time-rejected.png)

**带毫秒的确认时间**

![带毫秒的确认时间](30-cases.flow-fixes.2026-11-28/06b-confirm-time-precise.png)

**家长确认及自动申请任务**

![家长确认及自动申请任务](30-cases.flow-fixes.2026-11-28/06c-confirmed.png)

**申请目标及提交入口**

![申请目标及提交入口](30-cases.flow-fixes.2026-11-28/07-application-target.png)

**申请提交证据**

![申请提交证据](30-cases.flow-fixes.2026-11-28/08a-application-evidence.png)

**申请任务完成**

![申请任务完成](30-cases.flow-fixes.2026-11-28/08b-application-completed.png)

**学校申请已提交**

![学校申请已提交](30-cases.flow-fixes.2026-11-28/08c-application-submitted.png)

**合成邀请扫描通过**

![合成邀请扫描通过](30-cases.flow-fixes.2026-11-28/09a-invitation-clean.png)

**面试邀请表单**

![面试邀请表单](30-cases.flow-fixes.2026-11-28/09b-interview-input.png)

**面试登记成功**

![面试登记成功](30-cases.flow-fixes.2026-11-28/09c-interview-saved.png)

**派生面试支援任务**

![派生面试支援任务](30-cases.flow-fixes.2026-11-28/10-derived-tasks.png)

**录取结果登记**

![录取结果登记](30-cases.flow-fixes.2026-11-28/11a-result-form.png)

**录取结果已保存**

![录取结果已保存](30-cases.flow-fixes.2026-11-28/11b-result-saved.png)

**已签发入口，原始密钥已清除**

![已签发入口，原始密钥已清除](30-cases.flow-fixes.2026-11-28/12-portal-grant.png)

**L1 修改目录名称**

![L1 修改目录名称](30-cases.flow-fixes.2026-11-28/13-directory-renamed.png)

**门户保留选校时校名**

![门户保留选校时校名](30-cases.flow-fixes.2026-11-28/14-portal-pinned-name.png)

### 8.6 规则分支与最终运行状态

`codex/agents-md-merge-rule` 从合并后的 `origin/rebuild/schools`（`257918f`）创建，只改 `AGENTS.md`，提交 `1f8e7b0`，已推送、未合并。规则限定第 0 步明确分支／提交才合并、允许目标和冲突停止条件；补充本机 Chrome 后备验收方式及九账号固定本地密码。差异为 7 行新增、2 行删除，应用代码无变更。本部分 not_run：运行测试（纯规则文本，无运行行为变化）、分支合并。
