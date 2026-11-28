# 案件流程断点修复与本地数据库重装

status: partial（重装完成；代码与自动检查完成；完整浏览器链路未完成）  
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
