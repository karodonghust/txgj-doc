# 测试基线续票：浏览器、门户分类与近期失败（2026-12-01）

status: partial  
owner: backend  
scope: 本地应用、合成验收、一次性 PostgreSQL 与本报告  
changed: 候选卡片等高与留白、公开 404 转场、门户错误分类、两个近期过时断言与补充保护测试。  
not_run: 已停办合成学校场景（现有五所选项无该标记）；实际数据库“结案后登记结果”生命周期（闭案分支采用受控读取模拟）。远程、部署、应用分支合并均未执行。  
risks_or_stop_conditions: 旧测试失败仍在；本票不改第四部分业务或测试。不能把分组通过视为全套零失败。

## 1. 第 0 步与分支

fetch 后文档来源确为 `d8e62a5`，使用 `git merge --no-ff --no-edit` 合入文档 main，无冲突；合并提交 `485eea7` 已推送。应用未合并，继续 `codex/test-baseline-cleanup`，起点核实为 `91f839d`。文档新分支 `codex/test-baseline-followup-report` 从合并后的 origin/main 建立，仅新增本报告和截图。

主代理负责全部写入和自测，独立 QA 只读核查源码与证据，不操作 Git、数据库、环境。不存在新增迁移、依赖、锁文件或数据库清空；不读取 Neon 环境文件，不使用负责人 Founder 登录会话。

## 2. 浏览器实操

使用仓库已有 playwright-core 1.55.0，无头驱动 `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`，独立浏览器进程与临时 profile，不连接负责人已打开的窗口。驱动在 `/tmp/tx-followup`，不提交，不下载浏览器。

首次命令 `PATH=/opt/homebrew/opt/node@22/bin:$PATH node /tmp/tx-followup/probe.cjs` 返回 `page.goto: net::ERR_CONNECTION_REFUSED at http://localhost:3000/login`。当时开发服务未启动；在本分支 `pnpm dev` 后同命令成功。后续 UI 定位曾因标签不匹配、严格模式匹配到两个编辑按钮和先填禁用字段超时；按实际页面改定位／先选择“已提供”后成功，没有绕过业务校验。这些不是浏览器不可用。

新增合成记录：学生“合成測試 20261201 基線續票”、主要监护人“合成監護人 20261201 基線續票”、案件 `TX-2027-C30A34BE`，主顾问为 l2-international。只对本票新案件填写合成评估、完成背景收集、提交三校名单；L1 随后以“合成驗收：重新檢查卡片排版”退回该新名单，供再次打开草稿检查布局。没有删除或修改票前已有学生、案件、学校、名单或资料。提交时三所学校名称和截止日期分别为合成目录学校1／2027-01-01 12:00、学校2／01-02 12:00、学校3／01-03 12:00（页面本地时区）。

| 检查 | 实际结果 |
| --- | --- |
| L2 未选／选 1／选 3 | 未选无固定说明；选中草稿是“提交後將固定學校資料版本”；保存版本才显示“學校資料版本已固定” |
| 卡片与截止栏 | 原固定 3.8em 造成所有空卡约 96.8px；去掉永久占位，未选状态全部约 61.6px；有选项时为说明预留高度，五张均 88px，桌面与390均等高 |
| 搜索后维护 | 搜索无匹配时三个已选截止栏仍可见、可修改；恢复搜索并提交，版本条目逐校显示对应日期 |
| 横向滚动 | 桌面1440、手机390，候选三状态 document.scrollWidth 均不大于 innerWidth；选项内部纵向滚动正常 |
| L1 查看新案件 | 显示保存版本的固定引用和日期；保留已有审核入口 |
| L3 查看案件 | 保持权限拒绝，不放宽案件访问 |
| 已停办 | not_run：现有五所合成选项没有已停办，不修改已有学校制造条件 |
| 404 | 访客、L1、L2、L3 × 中英文 × 两宽度，响应均404；正文正确，首页链接访客去登录、登录账号去今日工作 |
| 门户 | L1 非主顾问访问本票新案件，读取返回403统一拒绝，页面说明无管理权限而非服务不可用；L2 主顾问可读取；L3保持拒绝 |

404 曾发现：服务器404后共享外壳改跳登录，导致访客看不到正文。修复仅识别 Next 16 实际生成的 `/_not-found` 路由段，直接展示错误页；不以任意 pathname 为由跳过正常业务鉴权。读取了已安装 Next 的 useSelectedLayoutSegment 文档及实际段编码。QA 指出公开页身份为 null 时返回有效页面可能过早解引用；现先进入checking外壳，再由原认证流程确认。返回根地址曾触发 “Rendered more hooks than during the previous render.”，普通全页链接仍复现；本票仅将404的首页链接直接指向现有 /today，避开根地址双重转场，不修改根路由。重新完成16种组合，访客仍被鉴权送到登录，已登录账号进入今日工作。根地址异常的完整归因未能确认，未另行修复。

候选网格使用共用样式：内容最小行高防止最大高度容器压扁卡片；仅有选择说明时统一52px文字区，空列表不永久留白。没有更改选择、审核、日期校验或引用固定逻辑。

## 3. 门户分类

依据 BR-060（Guardian Portal 核心边界）及 BR-063（Guardian Portal 授权）：只有当前主要顾问创建授权，统一拒绝不得暴露案件或监护人存在情况。

| 类别 | 现行处理 | 证据 |
| --- | --- | --- |
| 无权、案件／监护人不匹配、查看人不存在 | PORTAL_CONTEXT_MISMATCH（访问上下文不符），内部403 PORTAL_ACCESS_DENIED（统一拒绝） | postgresql-repository 的授权检查、findViewer；portal-api-routes 内部 GET/POST 拒绝测试 |
| 构造时缺少必需读取端口 | 新 PORTAL_STORAGE_FAILURE（存储运行故障），内部503 | 构造测试直接验证不误归拒绝 |
| 新增查看人／授权写入无返回行 | 同一系统故障503，事务原有异常传播与回滚保留 | 仓储真实方法+受控SQL返回空行测试；内部GET/POST系统故障映射测试 |
| 撤销更新版本不符 | 仍原版本冲突409，不伪装系统故障 | 原仓储行数校验保留 |
| 外部访客 | 所有仓储错误仍原统一401；没有输出内部新码或存在性 | 外部兑换拒绝测试保留，外部handler未改 |

未移除或重写已有内部错误记录路径、审计或事务异常处理。系统失败不新增成功审计。新增错误码只在模块内部区分，页面接口返回既有通用码。

## 4. 两项近期失败与新增保护

独立临时工作树在指定提交实际运行：

```sh
node --conditions=react-server --test tests/contract/case-flow-route.test.ts
```

`257918f` 4通过0失败；`e9ab41b` 3通过1失败；`e60cea1` 3通过1失败。失败均为仍将 outcomes（申请结果路由）列入退役名单，来源确认是 `e9ab41b` 重新启用结果入口。

导航断言仅按已核对 `cff036c`、`b3f21fe` 的切换：学校入口变成 /school-directory 与新目录能力，移除已撤下的两个旧学校管理入口，精确集合从12变10；其余项、顺序、能力和字段检查原样。没有照抄扫描结果扩充允许清单。

退役列表仅移出 outcomes，其余退役路由断言不变；新增活跃路由契约检查身份先行、幂等键必需且传给结果服务。另新增独立HTTP测试，无数据库可达时匿名调用仍401，带键／不带键都不得进入业务。

一次性完整基线已有结果测试继续覆盖 L3拒绝、分类撤销后拒绝、成功、重复回放、过期版本拒绝；补空键／非法键拒绝与已结案拒绝。闭案由受控SQL读取返回closed来检验应用分支，**不是数据库真实结案流程验收**。没有删除版本、事务、幂等与权限保护断言。

## 5. 九项只读判定

依据 BR-037（Task 通用规则）原文：“Assignee 保存该 Task 要求的完成记录和证据后即可完成”；“拒绝结束当前 TaskAssignment，Task 保留并等待 Primary Advisor 在同一 Task 上重派”；“重派保留 Assignment 历史，新 Assignee 重新接受，不创建替代 Task”；“Founder 不逐条验收，也不经过 approved”；“拒绝、重派、取消和完成保存操作人、时间、原因或完成记录和审计”。

BR-035（申请准备与提交 Task）原文：“Task 完成前必须保存提交时间、渠道、提交人、清单完成状态，以及学校参考号或至少一份其他提交凭证。”BR-015（K12 试用等级与授权）的任务取代范围明确“任务完成条件、提交证据、历史与审计要求继续适用”。BR-012（授权模型）要求按实际能力授权，不能只凭旧角色标签。

| 测试 | 期望 | 代码实际／证据 | 判定与风险 |
| --- | --- | --- | --- |
| task-workflow accept then complete | 空原因完成拒绝；拒接rejected | release1-policy 完成requiresReason:false；拒接awaiting_reassignment | 断言过时；不是允许无完成记录 |
| task-workflow only Primary Advisor reassign/cancel | 直接写reassigned+下一受派人 | 旧状态写入先TASK_COMMAND_INVALID；现为等待重派→assigned | 旧状态断言／夹具过时；无关顾问仍应拒绝 |
| task-workflow Founder approve completed | Founder完成后批准approved | approved只供历史读取，新写入拒绝 | 断言过时；不得恢复老板逐条批准 |
| task-workflow stale/unsupported/missing target | reassigned缺目标报目标必填 | 旧状态先拒绝，现assigned才校验目标 | 过期版本保护仍有效；重派夹具须按当前规则另票修 |
| contractor presentation only | accepted,rejected | accepted,awaiting_reassignment | 动作断言过时，敏感信息不外露断言保留 |
| contractor assignee transitions | assigned可接受或rejected | 接受或等待重派；等待状态无动作 | 断言过时；不可新增承包者重派权限 |
| contractor long text | 长文本情况下仍rejected | 仍当前等待重派动作 | 动作断言过时；长度与不增加链接／动作保护仍有效 |
| case-workspace existing-student | 单个role=advisor即建案 | workspace-service要求实际能力/角色上下文，旧夹具无能力先拒绝 | 夹具过时，不应放宽授权 |
| case-workspace repository conflicts | 单个role=founder可进入仓储映射冲突 | 同样授权先拒绝、仓储未调用 | 夹具过时；需合法授权夹具才能测试错误映射 |

本票没有修改以上业务代码或九项测试。若只改期待字符串，可能掩盖指派或授权缺陷：task fake仍按reassigned处理指派（tests/fakes/task-workflow.ts:181、189、225）；案件fixture只分配5个ID，当前服务分配6个，含primaryAdvisorAssignmentId（workspace-service.ts:220–227）。这些应在后续修夹具时保留同一任务、旧指派结束、新受派人重新接受与独立ID约束。

“原因”不是“完成记录”：p3-service.ts:97、120 的自动任务完成仍调用非空 completionRecord 校验；postgresql-workspace-repository.ts:192–196 的人工任务完成仍记录完成事实、操作人、版本与时间。此次只读未发现这九项所指向的新增越权代码，不能据旧内存测试宣称整套完成证据已经验收。历史 Contractor 与试用L3不能混用权限：L3完成后只读至撤销，不代表恢复历史承包者完整案件权限。

## 6. 三方回归与剩余失败

两个历史起点均在独立工作树；命令与上份报告第6节一致，客户端渲染单独普通React模式，数据库测试自建一次性PostgreSQL；不连接负责人库跑测试。完整integration组仍保留原59文件，并增加本票匿名结果路由测试。没有删除／跳过旧测试。


**core**

| 版本 | 总／通过／失败／跳过 |
| --- | --- |
| 027c28a | 986／954／31／1 |
| 91f839d | 988／968／19／1 |
| 8ef593c | 989／971／17／1 |

**ui**

| 版本 | 总／通过／失败／跳过 |
| --- | --- |
| 027c28a | 18／18／0／0 |
| 91f839d | 18／18／0／0 |
| 8ef593c | 18／18／0／0 |

**integration**

| 版本 | 总／通过／失败／跳过 |
| --- | --- |
| 027c28a | 265／237／19／9 |
| 91f839d | 280／254／17／9 |
| 8ef593c | 284／259／16／9 |

旧失败完整名称（本票不修），按分组原样列出；环境型启动失败会波动，不把偶发通过当修复：

core：

- own profile presents employee display_name consistently as nickname
- P3 authoritative read routes expose the exact projection and request-time Access
- verifies the committed ordered migration manifest
- classifies clean rollback and exact empty node-pg-migrate metadata residue
- executes every frozen SQL file in order and always rolls back without a ledger
- reports failed dry-run migration name and SQLSTATE without raw PostgreSQL fields
- emits only approved plan and migration evidence fields
- create page contract uses JSON and the required idempotency header
- contractor browser model contains task presentation only and no case navigation
- contractor browser actions expose only assignee transitions from the resolved OD-06 matrix
- long task text remains content, not a source of new links or actions
- platform billing page declares bounded operational states
- platform billing page contains no prohibited billing or tenant controls
- portal pages cover bounded operational states without forbidden capabilities
- workspace navigation can collapse and reopen on desktop and mobile
- workspace navigation is registry-backed, capability-only and fail-closed
- language toggle updates the translated shell and document language

integration：

- CASE-01 works through PostgreSQL 17 and the real local Next Dev HTTP API
- creates an existing-student case with audit and idempotency context
- maps repository conflicts to the application error contract
- CRM-05 Advisor Guardian deletion rejects an active relationship through PostgreSQL 17 and real Next Dev HTTP
- CRM-01 through CRM-06 work through PostgreSQL 17 and the real local Next Dev HTTP API
- CRM-01 through CRM-06 work through PostgreSQL 17 and the real local Next Dev HTTP API
- DOC-01 works through PostgreSQL 17 and the real local Next Dev HTTP API
- DOC-02 uploads, scans, recovers and downloads through real local HTTP dependencies
- P2-BE-04 self-managed PostgreSQL 17 + Next HTTP candidate-list fixture
- staging root wires a private RDS module to the runtime security group
- tenant transaction pins organization and actor settings with parameterized SET LOCAL calls
- tenant transaction rolls back and releases a client when the operation fails
- the approved Release 1 matrix starts assigned and lets the current assignee accept then complete
- only the current Primary Advisor can reassign or cancel an active task
- a non-assignee Founder alone can approve an already completed task with a reason
- stale versions, unsupported transitions, and missing reassign targets deny without an effect

复跑命令：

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
 tests/integration/today-trial-scope.test.ts
# 修后组额外附加 tests/integration/school-result-auth-dev-http.test.ts；起点无此新增文件。
pnpm typecheck
VERCEL_ENV=development GIT_SHA=<对应提交的十六进制编号> NEXT_DEPLOYMENT_ID=local-followup pnpm build
```

与91f839d逐项名称对比：核心组仅消除导航与退役路由两项；integration的 database-test login 本次通过，属于环境启动波动，不计为本票修复。两组无新增失败。

未执行范围沿用上一报告的浏览器专用／历史环境测试排除，不将它们计为通过。显式可选数据库补测不属于本次指定三组，未额外重复。构建最初误用base027作为GIT_SHA，被现有校验拒绝；换成真实十六进制提交号重跑，未修改构建脚本或校验。

## 7. 截图与文件

- [404-guest-en-1440.png](tests.baseline-followup.2026-12-01/404-guest-en-1440.png)
- [404-guest-en-390.png](tests.baseline-followup.2026-12-01/404-guest-en-390.png)
- [404-guest-zh-TW-1440.png](tests.baseline-followup.2026-12-01/404-guest-zh-TW-1440.png)
- [404-guest-zh-TW-390.png](tests.baseline-followup.2026-12-01/404-guest-zh-TW-390.png)
- [404-l1-en-1440.png](tests.baseline-followup.2026-12-01/404-l1-en-1440.png)
- [404-l1-en-390.png](tests.baseline-followup.2026-12-01/404-l1-en-390.png)
- [404-l1-zh-TW-1440.png](tests.baseline-followup.2026-12-01/404-l1-zh-TW-1440.png)
- [404-l1-zh-TW-390.png](tests.baseline-followup.2026-12-01/404-l1-zh-TW-390.png)
- [404-l2-international-en-1440.png](tests.baseline-followup.2026-12-01/404-l2-international-en-1440.png)
- [404-l2-international-en-390.png](tests.baseline-followup.2026-12-01/404-l2-international-en-390.png)
- [404-l2-international-zh-TW-1440.png](tests.baseline-followup.2026-12-01/404-l2-international-zh-TW-1440.png)
- [404-l2-international-zh-TW-390.png](tests.baseline-followup.2026-12-01/404-l2-international-zh-TW-390.png)
- [404-l3-en-1440.png](tests.baseline-followup.2026-12-01/404-l3-en-1440.png)
- [404-l3-en-390.png](tests.baseline-followup.2026-12-01/404-l3-en-390.png)
- [404-l3-zh-TW-1440.png](tests.baseline-followup.2026-12-01/404-l3-zh-TW-1440.png)
- [404-l3-zh-TW-390.png](tests.baseline-followup.2026-12-01/404-l3-zh-TW-390.png)
- [candidate-none-1440.png](tests.baseline-followup.2026-12-01/candidate-none-1440.png)
- [candidate-none-390.png](tests.baseline-followup.2026-12-01/candidate-none-390.png)
- [candidate-one-1440.png](tests.baseline-followup.2026-12-01/candidate-one-1440.png)
- [candidate-one-390.png](tests.baseline-followup.2026-12-01/candidate-one-390.png)
- [candidate-saved-1440.png](tests.baseline-followup.2026-12-01/candidate-saved-1440.png)
- [candidate-saved-390.png](tests.baseline-followup.2026-12-01/candidate-saved-390.png)
- [candidate-three-1440.png](tests.baseline-followup.2026-12-01/candidate-three-1440.png)
- [candidate-three-390.png](tests.baseline-followup.2026-12-01/candidate-three-390.png)
- [case-l1-1440.png](tests.baseline-followup.2026-12-01/case-l1-1440.png)
- [case-l1-390.png](tests.baseline-followup.2026-12-01/case-l1-390.png)
- [case-l2-international-1440.png](tests.baseline-followup.2026-12-01/case-l2-international-1440.png)
- [case-l2-international-390.png](tests.baseline-followup.2026-12-01/case-l2-international-390.png)
- [case-l3-1440.png](tests.baseline-followup.2026-12-01/case-l3-1440.png)
- [case-l3-390.png](tests.baseline-followup.2026-12-01/case-l3-390.png)
- [portal-l1-1440.png](tests.baseline-followup.2026-12-01/portal-l1-1440.png)
- [portal-l1-390.png](tests.baseline-followup.2026-12-01/portal-l1-390.png)
- [portal-l2-international-1440.png](tests.baseline-followup.2026-12-01/portal-l2-international-1440.png)
- [portal-l2-international-390.png](tests.baseline-followup.2026-12-01/portal-l2-international-390.png)
- [portal-l3-1440.png](tests.baseline-followup.2026-12-01/portal-l3-1440.png)
- [portal-l3-390.png](tests.baseline-followup.2026-12-01/portal-l3-390.png)

相对91f839d的应用文件：

```text
app/not-found.tsx
app/not-found.tsx
components/cases/CandidateListWorkspace.tsx
components/layout/AppFrame.tsx
components/ui/standard.css
modules/external-portal/application/repository-port.ts
modules/external-portal/infrastructure/postgresql-repository.ts
tests/contract/case-flow-route.test.ts
tests/integration/portal-api-routes.test.ts
tests/integration/portal-repository-contract.test.ts
tests/integration/trial-automatic-task-assertions.ts
tests/unit/access/navigation-registry.test.ts
tests/integration/school-result-auth-dev-http.test.ts（新增）
```

## 8. 收尾与证据边界

应用代码未合并，文档仅第0步合并。应用源码改动不涉及迁移、环境变量、依赖、数据库清空或已有业务资料。新合成学生／监护人／案件保留供负责人核对。没有使用负责人Founder账号；自动基线测试内的合成角色夹具与负责人浏览器账号不同。

027c28a、91f839d及修后8ef593c的 pnpm typecheck 与 VERCEL_ENV=development 构建均实际退出0。应用提交8ef593c已推送到codex/test-baseline-cleanup，未合并。三个临时工作树在确认无未提交修改后删除。开发服务已切回rebuild/schools的027c28a。本地构建的生产迁移钩子只在development下跳过，不代表远程可部署；远程部署未操作、未验证。

截图共36张PNG，均为本地合成数据。第四部分只读判定完成，不修改对应代码、测试或需求。独立QA复核门户分类、匿名拒绝优先顺序及需求引文，未执行Git、数据库或环境操作。

## 9. 分部分交接

| 部分 | 分支／提交 | status | not_run | 截图 |
| --- | --- | --- | --- | --- |
| 第0步 | txgj-doc main／485eea7 | pass | 应用合并未授权、未做 | 0 |
| 第一部分 | codex/test-baseline-cleanup／8ef593c | partial | 已停办场景缺合成前置；根地址渲染异常仅登记 | 36 |
| 第二部分 | 同上／8ef593c | pass | 外部远程环境 | 0（复用门户截图） |
| 第三部分 | 同上／8ef593c | pass | 真实结案生命周期；已有受控闭案分支测试 | 0 |
| 第四部分 | codex/test-baseline-followup-report／本报告提交 | pass | 不执行修复；未声称九项业务全链路验收 | 0 |

测试中的9项跳过与1项核心跳过属于沿用原测试环境条件，未人为新增skip。未触碰非本地数据库、未使用Founder浏览器账号、未清空数据库；未改变需求、迁移、依赖或锁文件。

### 实际跳过项（not_run）

- core：applies the additive document schema and exposes tenant, version, scan, and active-pointer constraints # SKIP TEST_DATABASE_URL is required for PostgreSQL evidence
- integration：applies the additive CaseWorkflow schema and enforces case, manifest, answer, target, and outcome invariants # SKIP TEST_DATABASE_URL is required for PostgreSQL evidence
- integration：applies the additive CRM schema and enforces identity/contact history # SKIP TEST_DATABASE_URL is required for PostgreSQL evidence
- integration：migration 035 upgrades populated history and closes concurrent document scan state # SKIP TEST_DATABASE_URL is required for PostgreSQL evidence
- integration：applies the additive identity and access schema to empty PostgreSQL # SKIP TEST_DATABASE_URL is required for PostgreSQL evidence
- integration：applies P0-11 and keeps audit/outbox/notification effects linked and redacted # SKIP TEST_DATABASE_URL is required for PostgreSQL evidence
- integration：P3-08 retired live repository fails closed without a database mutation # SKIP Explicit isolated PostgreSQL admin/application URLs were not supplied.
- integration：P3-08 live PostgreSQL enforces RLS and narrow global predicates # SKIP Explicit isolated PostgreSQL admin/application URLs were not supplied.
- integration：P3-BE-05 reaches the isolated PostgreSQL endpoint when configured # SKIP blocked: P3 isolated PostgreSQL URLs are not configured
- integration：P3-BE-05 exercises the HTTP route when a running app is configured # SKIP blocked: P3 HTTP base URL is not configured

最终本地 /login 响应200；运行分支为rebuild/schools，提交027c28a。临时测试工作树、驱动与日志已清理；Docker只保留tianxing-local-postgres-1与tianxing-local_tianxing_postgres_data。应用未跟踪ui-style-c/原样保留，没有提交。
