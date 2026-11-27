# 今日工作按试用等级开放与任务负责人名称

日期：2026-11-27。结论：四个指定试用账号均已在本地登录并打开今日工作，范围符合本票；任务列表、详情及今日工作显示现有员工名称。没有修改案件分类、任务指派／流转、数据库或认证机制。整体为 **partial**：本票新增测试与实操通过，但仓库原有 11 项测试失败及首页既有 lint 错误仍在，不宣称全套检查通过。

```text
status: partial
owner: frontend / backend
scope: 本地合成环境，今日工作读取与展示、任务显示资料
changed: 复用案件和任务范围，补齐试用 L3 的今日工作入口，读取现有名称
evidence: 四账号浏览器、五张 PNG、本地接口测试、范围测试、类型检查
not_run: Founder 浏览器；真实账号；非本地环境；全量测试与构建
risks_or_stop_conditions: 11 项既有失败、首页既有 lint 错误；等待负责人核对，不合并部署
```

依据：BR-015（K12 试用等级与授权）与当前票据。负责人此前确认的主代理前后端写入、自测与独立只读 QA（质量核查）分工沿用。QA 不修改文件、不操作 Git、数据库或浏览器；实际验收由主代理完成。本地执行计划仍是旧阶段记录，按当前票范围执行。

## 1. 开工条件及原因

刷新远程后确认应用 `origin/rebuild/schools` 为 `5b08f6f`，已包含上一票应用提交 `b13089a`；文档 `origin/main` 为 `e85d0ff`，已包含上一票报告提交 `f3826c0`。两仓库新建 `codex/today-trial-levels`，没有自行合并。应用交付提交为 `e920061`；文档提交由包含本报告的提交确定。

旧今日工作有两层限制：服务层只接受旧 Founder／Advisor；资料读取也只依旧角色和顾问指派。显式试用 L1、L2 因而被拒。另在浏览器发现 L3 工作台入口缺少今日工作能力；它原本尚未进入页面就被外壳拒绝。任务负责人则使用角色与编号尾码组成标签，未读取员工显示名称。

## 2. 改动与边界

| 改动 | 实际做法／边界 | 证据位置 |
| --- | --- | --- |
| 试用身份 | 原有会话验证后复用现行访问上下文；无等级账号仍把原会话角色传给历史分支 | `app/api/v1/dashboard/cases/route.ts` |
| 案件范围 | 导出现有案件范围与当前账号校验函数供今日工作复用，函数规则本身不改；按范围先过滤再形成摘要 | `modules/cases/infrastructure/postgresql-workspace-repository.ts`、`modules/operations/infrastructure/postgresql-case-dashboard-repository.ts` |
| 任务范围 | 直接调用任务模块既有列表服务，不复制分类／指派条件 | `app/api/v1/dashboard/cases/route.ts` |
| L3 的资料边界 | 仓库在查询案件前返回空案件；仅任务模块提供当前可读任务；前端也拒绝任务专属响应中包含案件 | 同上与 `app/(erp)/today/page.tsx` |
| L3 入口 | 仅对有效、显式试用 L3 增加 `today.read`（今日工作入口）；不改历史角色能力表、不增加案件能力。现有导航和路径判断自动使用该能力 | `modules/access/domain/authorization.ts` |
| 历史账号 | 无等级仍走原 Founder／Advisor 范围与拒绝行为，不与试用权限取并集；无等级的 L1／L2／L3 也不能凭角色名字进入新读取分支 | `modules/operations/domain/case-dashboard-projection.ts` |
| 名称 | 从现有员工资料读取显示名称；空白／缺失回退原标签；任务指派候选的集合与指派规则不改 | `modules/tasks/infrastructure/postgresql-workspace-repository.ts` |
| 读取返回 | 原 `assignee.label`（负责人标签）优先为名称；当前指派新增可选 `assignee_label`（指派人显示标签），客户端兼容旧返回 | 任务服务类型、路由读取转换与 `modules/tasks/client.ts` |
| 页面 | 保留主色区和原版式；试用账号左栏呈现真实可见任务与状态，标题为「可查看任務」；L3 只显示当前任务数，隐藏案件卡片、统计、阻碍和案件筛选 | 今日工作页面、任务列表和详情 |

L1／L2 的案件摘要沿用案件模块可见范围，包括该模块可读的学生状态，不另行强加旧看板的 active-only 过滤。L3 的“目前指派任务”数量包含原任务模块仍允许读取的已完成但未撤销任务；列表显示原状态，不把它们声称为未完成。L1／L2 主色区的未完成数按既有任务结束状态排除，不写死数字。

没有新增依赖、业务字段或迁移；没有改变首页 CSS 布局。新增中英文界面用语仅为「可查看任務／Visible tasks」「目前指派任務／Currently assigned tasks」「查看任務／View task」「目前沒有可查看的任務。／No visible tasks at present.」。旧键含义不改。

## 3. 实际本地结果

四账号都使用现有本地合成身份和指定密码 123456；没有使用 Founder，没有新建或修改业务数据。

| 账号 | 案件 | 任务 | 浏览器实际看到 |
| --- | --- | --- | --- |
| `l1@local.invalid` | 2，国际和本地各一 | 4 | 主色区 2 案件、4 未完成任务、19 阻碍；右侧两张案件卡 |
| `l2-international@local.invalid` | 1，仅国际 | 3 | 主色区 1 案件、3 任务、9 阻碍；只有国际分类案件卡 |
| `l2-local@local.invalid` | 1，仅本地 | 1 | 主色区 1 案件、1 任务、10 阻碍；只有本地分类案件卡 |
| `l3@local.invalid` | 0 | 4，均当前指派本人 | 主色区只有「4 目前指派任務」；没有案件卡片、案件数、阻碍数及案件筛选 |

四个今日工作接口均实际返回 HTTP 200。测试逐项将今日工作任务 ID 与同账号任务模块返回比对；L3 检查每条当前受派人等于自身、任务返回无案件编号／学生资料、摘要无阻碍字段。现有合成任务全部指派给此 L3；“其他受派人／撤销／完成保留只读”等规则由原试用策略测试验证，不冒充本次浏览器制造过这些状态。

L3 浏览器打开任务列表，四条负责人均为系统已有名称「Local trial l3」；打开“合成 UI 驗證任務”详情，「目前指派」为「Local trial l3 · 已接受」。其他账号的今日工作同样显示此名称。任务选项名称优先和空名回退另有仓库层测试，未在浏览器执行重派或新建任务。

## 4. 测试与限制

| 命令 | 实际结果 |
| --- | --- |
| `pnpm typecheck` | 通过，退出码 0 |
| `RUN_TODAY_LOCAL=1 node --test tests/integration/today-trial-levels-local.test.ts` | 5 通过、0 失败（含父测试与四账号）；本地真实读取链路 |
| `node --conditions=react-server --test tests/integration/today-trial-scope.test.ts tests/unit/access/trial-policy.test.ts` | 29 通过、0 失败；含 6 项本票范围／入口测试 |
| `node --conditions=react-server --test tests/integration/case-dashboard-projection.test.ts` | 8 通过、0 失败；保留历史投影与旧角色测试 |
| `node --conditions=react-server --test tests/unit/tasks/postgresql-workspace-repository.test.ts` | 5 通过、0 失败；含新增名称优先／空名回退，旧断言未删 |
| `node --conditions=react-server --test tests/unit/crm/*.test.ts tests/unit/cases/*.test.ts tests/unit/documents/*.test.ts tests/unit/tasks/*.test.ts tests/unit/notifications/*.test.ts` | 422 项：410 通过、11 失败、1 跳过 |
| `node --test tests/unit/ui/*.test.ts` | 16 通过、0 失败 |
| `pnpm test:architecture` | 25 通过、0 失败 |
| `pnpm exec eslint <本票变更 ts/tsx 文件>` | 1 错误、0 警告：今日工作既有 `useEffect(() => load(), [load])` 的同步状态更新检查；基点已有同一行，未在本票变更它 |
| `git diff --check` | 通过 |

未放宽／删除原测试断言。首次类型检查发现新代码类型不匹配，修正后重跑通过。没有新增失败名称，11 项与上一票相同；本次没有重新运行基点副本，因此仅作失败名称和源码范围对照。P4（案件文件）及 DOC-02（文件上載、掃描與下載）标签沿用前报告。精确失败名：

- `allows review for Founder, Advisor and Data Reviewer while merge stays Founder-only`
- `candidate creation hashes only the canonical request and produces PII-free effects`
- `rejects invalid list enums before persistence`
- `returns the repository candidate comparison pair without canonicalizing either profile`
- `duplicate review entry and commands use capabilities only`
- `merge and correction preserve history, use synchronous locks and authoritative refresh`
- `parses only the frozen JSON aggregate and server command context`
- `rejects unknown identity, organization, authorization and relationship fields`
- `P4 Case Documents route remains independent from Portal/Contractor`
- `DOC-02 permanent browser gate owns real dependencies without committing a malicious signature`
- `Document routes use authoritative components and Case detail mounts the panel`

既有原因：重复处理旧授权与入口断言 6 项、学生建档旧契约 2 项、文件组件／生成证据断言 3 项。唯一跳过为未配置专用测试数据库的文档结构检查；没有连接其他数据库代替。本票未运行全量测试、构建、迁移、部署；按 AGENTS.md 第 8 节采用定向验证。历史账号行为采用原有模拟测试，未使用真实历史账号验收。

独立只读 QA 已核查权限复用、历史分支、L3 入口增量及不返回案件；指出的任务标题误导已修正为“可查看任務”并展示状态。QA 未独立运行测试或浏览器，不把主代理实操数字记为独立复跑。

## 5. 文件清单

应用相对 `5b08f6f`：

- `app/(erp)/today/page.tsx`
- `app/api/v1/dashboard/cases/route.ts`
- `app/api/v1/tasks/handler.ts`
- `components/tasks/TaskDetailView.tsx`
- `components/tasks/TasksDirectory.tsx`
- `i18n/en.json`
- `i18n/zh-TW.json`
- `modules/access/domain/authorization.ts`
- `modules/cases/infrastructure/postgresql-workspace-repository.ts`
- `modules/operations/domain/case-dashboard-projection.ts`
- `modules/operations/infrastructure/case-dashboard-route.ts`
- `modules/operations/infrastructure/postgresql-case-dashboard-repository.ts`
- `modules/tasks/application/workspace-service.ts`
- `modules/tasks/client.ts`
- `modules/tasks/infrastructure/postgresql-workspace-repository.ts`
- `tests/unit/tasks/postgresql-workspace-repository.test.ts`
- `tests/integration/today-trial-levels-local.test.ts`（新增）
- `tests/integration/today-trial-scope.test.ts`（新增）

文档仅新增本报告与同名目录中五张 PNG；不改需求基线、旧报告、设计稿或 school-tracker。AGENTS.md 与原未跟踪 ui-style-c/ 保留，不暂存。没有修改数据库、认证机制、案件分类、任务指派／流转、部署配置或构建脚本。

## 6. 截图

桌面 CSS 视口宽 1440，设备像素比 2，原生 PNG 宽 2880。均为本地合成资料。

![L1 今日工作](today-trial-levels.2026-11-27/today-l1.png)

![国际学校顾问今日工作](today-trial-levels.2026-11-27/today-l2-international.png)

![本地学校顾问今日工作](today-trial-levels.2026-11-27/today-l2-local.png)

![L3 仅任务今日工作](today-trial-levels.2026-11-27/today-l3.png)

![任务详情负责人](today-trial-levels.2026-11-27/task-assignee.png)

## 7. 自己核对与收尾

打开 `http://localhost:3000/login`，分别用上述四账号登录，进入今日工作，对照第 3 节。再打开“任务”，进入任一现有合成任务，查看名称；不要为了本票验收新建或重派任务。无等级账号不得按这些试用预期放行。

本地服务保持可登录，数据库未重装；本票仅产生登录会话读取，没有改动业务数据。一次性日志及截图联系表收尾删除，未创建容器或数据卷；现有卷仅 `tianxing-local_tianxing_postgres_data`。未读取 Neon 配置，未连接非本地数据库，未导航真实网站、未使用真实资料。完成后停止等待核对，不合并、不部署。
