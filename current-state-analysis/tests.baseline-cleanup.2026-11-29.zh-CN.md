# 测试基线清理与候选学校、404、门户反馈收尾（2026-11-29）

status: partial  
owner: backend  
scope: 本地应用、一次性 PostgreSQL、测试与本报告  
changed: 原票 14 项目标失败已消除；三处小修及工程测试规则已提交；未修改数据库结构或业务权限。  
evidence: 起点和本分支实际执行同一组测试、类型检查、development 构建；见下表。  
not_run: 浏览器三等级实操与桌面／390 截图；部分历史专用测试；首次失败提交尚无法确定的项目逐项注明。  
risks_or_stop_conditions: 全套测试没有全部通过；扩大范围的旧失败留待另票。本报告不表示视觉验收通过，不放行合并。

## 1. 分支、授权与结论

第 0 步先 fetch，应用来源分支确为 `b3f21fe`、文档来源确为 `f0d241d`。均使用 `git merge --no-ff --no-edit`，无冲突并已推送：应用 `rebuild/schools` 合并提交 `027c28a`；文档 `main` 合并提交 `857e0ad`。这两个提交也是本票的起点。

应用分支 `codex/test-baseline-cleanup`，实施提交 `91f839d`；文档分支 `codex/test-baseline-cleanup-report`。只提交本报告，不修改业务需求、旧报告或样式稿。实施分支未合并。主代理负责全部写入与自测；独立 QA 子代理只读源码与测试日志，不操作 Git、数据库或环境。

已核实：原 14 项中，案件接入新目录引入 2 项，流程修复引入 1 项，L2 建学生一批没有引入这 14 项中的新失败；其余 11 项早已存在。扩大执行范围后另发现旧失败，未顺带修复。源码已完成三处小修，但浏览器工具不可用，因此第二部分为部分完成。

## 2. 14 项的来源与处理

依据包含 BR-020（学生）、BR-021（监护人基础资料）中不提供手工合并／反合并的规则，BR-033（候选学校名单确认）、BR-051（学校目录与数据变更），以及已经核对并合入的实现提交。这里的测试英文名称原样保留，便于定位，不以当前运行结果反推业务规则。

| 原失败名称 | 首次失败证据 | 判定与实际处理 | 最终 |
| --- | --- | --- | --- |
| allows review for Founder, Advisor and Data Reviewer while merge stays Founder-only | `fe961a4^` 通过、`fe961a4` 失败 | 断言过时：旧手工合并功能已拒绝所有角色；改为所有历史角色调用均拒绝，且仓储零调用 | 通过 |
| candidate creation hashes only the canonical request and produces PII-free effects | 同上 | 退役旧候选创建成功路径；改验有效命令也拒绝、无持久化副作用，不再要求生成不存在的合并效果 | 通过 |
| rejects invalid list enums before persistence | 同上 | 旧合并路径已整体停用；改验包括创建在内的六个操作均拒绝且不访问仓储，保留“不落库”保障 | 通过 |
| returns the repository candidate comparison pair without canonicalizing either profile | 同上 | 不再读取旧人工比较队列；查询同样拒绝，仓储不被调用 | 通过 |
| duplicate review entry and commands use capabilities only | `fe961a4^` 通过、`fe961a4` 失败 | 学生列表不再提供旧手工去重入口；仍保留历史组件自身的能力检查断言 | 通过 |
| merge and correction preserve history, use synchronous locks and authoritative refresh | `dac84eb^` 此项通过、`dac84eb` 此项失败 | 已核对 UI 改版改变了说明文字；仅对齐原文，不删除同步锁与权威刷新断言 | 通过 |
| P4（案件文件）Case Documents route remains independent from Portal/Contractor | `554242f^` 通过、`554242f` 失败；进入集成历史为 `92133eb` | 已核对文件页由 CaseDocumentsPanel 承载；替换旧组件名，Portal／Contractor 独立性仍检查 | 通过 |
| DOC-02（文件上载与扫描）permanent browser gate owns real dependencies without committing a malicious signature | `34761df^` 通过、`34761df` 失败 | 固定 36 文件已失效，改为批准源数量加 manifest；已退役旧浏览器门禁脚本不再假称活跃，检查其历史 skip；其余真实依赖和恶意签名保护不变 | 通过 |
| Document routes use authoritative components and Case detail mounts the panel | `34761df^` 此项通过、`34761df` 失败 | 案件文件面板在现有 documents 子页，改检查该页，不再要求概览重复挂载 | 通过 |
| marks repositories, database adapters, and runtime wiring as server-only | `9d7ef6e` 通过，流程修复 `e9ab41b` 首次失败；`5f6b365` 复现 | 代码标记写法不符仓库约定：仅将 school-result-runtime 首行改为统一双引号；检查本身不动 | 通过 |
| enables test-database composition only for the four approved runtimes | `5f0878e^` 此项通过、`5f0878e` 失败 | 逐项审核后更新明确允许清单，严格集合相等不变；见第 3 节 | 通过 |
| freezes the nine API v1 routes composed by those runtimes | `2513d63^` 此项通过、`2513d63` 失败（该父提交另一运行时测试已失败） | 逐项审核路由用途；移除已退役 transitions，保留严格集合相等 | 通过 |
| returns at most the first three untargeted school options after stable sorting | `5a92e97` 通过、案件接入 `b7c16be` 失败 | 模拟 SQL 回应改为新目录不可变引用选项；仍验证排序、排除已选、最多三条，不再模拟旧学校仓储 | 通过 |
| directory constraints, preserved legacy pins and reversible PostgreSQL 17 migration | `5a92e97` 通过、`b7c16be` 失败 | 078（案件新目录引用）后旧外键夹具失效；改为真实新目录固定引用，同时保留旧档案和两个回退边界，详见下文 | 通过 |

删除测试文件：**0**。四条旧手工合并成功／读取测试被明确退役并替换为六条拒绝测试；没有把仍可用业务的测试删除或设为 skip。没有改动历史迁移、允许跨组织、忽略错误、放宽断言或添加新依赖。DOC-02 断言检查的是此前已存在的历史 skip，本票没有新增 skip。

### 历史实跑方法与六个指定起点

独立临时工作树逐个检出历史提交，实际运行下面同一组九个文件（无文件修改）；结果不是根据日志标题或 Git diff 推测。Node 22，串行测试，PostgreSQL 测试自行创建一次性容器。

```sh
node --conditions=react-server --test --test-concurrency=1  tests/unit/crm/duplicate-review-service.test.ts  tests/unit/crm/duplicate-review-ui.test.ts  tests/unit/documents/p4-fe-04.test.ts  tests/unit/documents/transfer-ui-contract.test.ts  tests/unit/documents/ui-contract.test.ts  tests/architecture/module-boundaries.test.ts  tests/architecture/test-database-runtime-boundary.test.ts  tests/integration/postgresql-school-target-repository.test.ts  tests/integration/school-directory-structure-postgresql.test.ts
```

| 提交 | 总数 | 通过 | 失败 | 跳过 | 说明 |
| --- | ---: | ---: | ---: | ---: | --- |
| `5a92e97` | 63 | 52 | 11 | 0 | 案件接入之前 |
| `b7c16be` | 50 | 37 | 13 | 0 | 新增两项学校引用夹具失败；结构父测试提前退出，所以尚未展开子测试，总数下降 |
| `b701e46` | 63 | 52 | 11 | 0 | L2 建学生分支，未新增这 14 项中的失败 |
| `9d7ef6e` | 50 | 37 | 13 | 0 | 两分支集成后 |
| `e9ab41b` | 50 | 36 | 14 | 0 | 流程修复新增 server-only 写法失败 |
| `5f6b365` | 50 | 36 | 14 | 0 | 与前一行相同 |

还逐个运行 `fe961a4`、`dac84eb`、`34761df`、`554242f`、`5f0878e`、`2513d63` 及其父提交，验证上表的前后界线。扩大范围的静态／纯业务失败，另在第一父链 `634cf6f^..027c28a` 的每个提交实际跑对应测试文件；该链的“首次观察”不冒称整个所有分支历史的绝对首次，未定位到独立源提交的下文明确写未能确认。

### 目录结构测试没有削弱的保障

最终真实 PostgreSQL 结构组 14 项通过。保留两名称皆空拒绝、无教育局编号可建、学校编号唯一、校址共用改分开、逐字段恢复、删校址后履历、名单／最后校址不可删、组织与权限约束。旧档案夹具实际含三条快照，并比较修改前后摘要，不做空集合比较。

当前完整基线中建立真实目录学校、不可变引用和案件目标：改校名不改变引用与目标，直接修改固定引用被拒。存在 078 依赖时尝试撤回 076（学校目录结构），收到 `2BP01` 依赖拒绝，回滚事务后旧档案、案件目标仍不变。

另在同一临时容器的独立数据库，执行实际生成基线的 076 前缀，再以应用账号安装／撤回 076 两轮；一条真实合成旧学校档案始终保留，新表重装为空，组织／用户表 REFERENCES 权限安装前、事务内与安装后均收回。**历史边界可撤回，不代表当前含 078 的整库可直接撤回 076。**

## 3. 允许清单逐项核对

新增运行时共 21 个，不由扫描结果自动生成。原四个案件／学生运行时保留，总数 25。下表为新增项的用途与保留理由；清单更新不改变既有运行模式边界；本票只在本地验证，不赋予用户新权限。

| 新增运行时（modules/ 下） | 核对理由 |
| --- | --- |
| access/infrastructure/member-management-runtime.ts | 已有内部邀请及账号维护；仍由其访问边界控制 |
| access/infrastructure/trial-member-runtime.ts | 已有试用等级管理，不放宽 Founder 限定 |
| cases/infrastructure/candidate-guardian-context-runtime.ts | 候选名单的真实监护人确认上下文 |
| cases/infrastructure/interview-invitation-runtime.ts | 已有面试邀请事实与权限边界 |
| cases/infrastructure/school-result-runtime.ts | 已核对流程修复 e9ab41b 中的申请结果 |
| crm/infrastructure/guardian-confirmation-options-runtime.ts | 已有关联监护人选项，非任意联系人读取 |
| crm/infrastructure/legacy-duplicate-runtime.ts | 仅历史隔离保留，六个命令均拒绝所有旧角色；不是启用人工合并授权 |
| documents/infrastructure/scan-runtime.ts | 既有扫描生命周期 |
| documents/infrastructure/transfer-runtime.ts | 既有授权上传／下载 |
| documents/infrastructure/version-runtime.ts | 既有不可变文件版本 |
| documents/infrastructure/workspace-runtime.ts | 既有按范围读取文件资料 |
| email/infrastructure/runtime.ts | 既有内部邮件发送组合，本票不发邮件 |
| email/infrastructure/settings-runtime.ts | 已有管理员邮件设置，遮蔽与授权不变 |
| email/infrastructure/template-runtime.ts | 已有邮件范本管理 |
| external-portal/infrastructure/runtime.ts | 已有受白名单与会话保护的只读门户 |
| identity/infrastructure/user-directory-runtime.ts | 已有员工目录与昵称资料 |
| notifications/infrastructure/runtime.ts | 已有内部通知读取 |
| operations/infrastructure/case-dashboard-runtime.ts | 已核对的试用等级今日工作投影 |
| schools/infrastructure/school-options-runtime.ts | 已核对 b7c16be 的新目录选项，不回落旧学校 |
| tasks/infrastructure/p3-read-runtime.ts | 已有按任务范围读取 |
| tasks/infrastructure/runtime.ts | 已有任务指派与操作边界 |

路由清单仍只检查实际调用四个指定运行时入口的路由，不误称覆盖全站所有 API。新增 6 个、移除已退役 1 个，总数 14：

| 新增／移除路径（app/api/v1/ 下） | 理由 |
| --- | --- |
| cases/[caseId]/candidate-lists/[versionId]/guardian-decision/route.ts | 保留已有名单家长决定 |
| cases/[caseId]/candidate-lists/[versionId]/review/route.ts | 保留已有名单内部审核 |
| cases/[caseId]/candidate-lists/route.ts | 保留已有名单版本创建与读取 |
| cases/[caseId]/lifecycle/route.ts | 保留人工结案，不混作暂停规则 |
| cases/[caseId]/workflow-actions/route.ts | 已核对流程修复的明确阶段动作 |
| cases/intake-options/route.ts | 已有授权范围内开案件选项 |
| 移除 cases/[caseId]/transitions/route.ts | 已退役为 404，不再组合旧运行时 |

## 4. 三处小修与工程规则

| 项目 | 已核实的实现 | 未完成的验证 |
| --- | --- | --- |
| 候选学校卡片 | 校名、次要文字分层；未选不显示固定提示；已选草稿显示「提交後將固定學校資料版本」，真正保存且有两个固定引用字段的版本条目才显示「學校資料版本已固定」。截止日期输入移到选项网格之外；已停办仍可选、仅显示信息 | 桌面／390 实际布局、三等级浏览器实操 |
| 404 | 新增 app/not-found.tsx，复用 Page／Card／Empty 和返回首页次按钮；中英文词典新增 notFound 标题、说明、返回首页，使用当前 i18n 语言 | 实际浏览器语言切换、404 响应呈现与截图 |
| 门户错误 | 内部上下文不符改映射为既有 403 PORTAL_ACCESS_DENIED（统一拒绝），不返回是否存在案件或监护人；外部仍 401 PORTAL_ACCESS_INVALID（统一无效访问） | 浏览器操作；真实门户全生命周期未重跑 |
| 工程规则 | AGENTS.md 测试小节只新增票据指定的一条要求及分隔空行 | 无额外要求 |

门户接口新增两项保护测试：内部 GET／POST 上下文不符得到同一拒绝结构；外部兑换上下文不符仍不泄露内部错误。该文件最终 9 通过、0 失败。没有改身份验证、权限范围、案件阶段、接口业务含义、数据库或迁移。

浏览器交付状态：**not_run，截图 0 张**。本会话浏览器连接明确返回 “Local browser access is unavailable for this chat”；随后尝试本机 Google Chrome，返回 `cgWindowNotFound`。没有将接口结果或静态组件渲染算作浏览器通过。曾准备独立合成库与开发服务器供验收，工具仍不可用；之后仅用于明确隔离的本地接口补测，全部清理。不得据本报告验收视觉效果。

## 5. 完整前后对比与新的失败基线

起点 `027c28a` 在独立临时工作树执行；修后为 `91f839d` 的同一内容。Node 22.23.2；未安装或升级依赖。两个工作区使用同版本依赖，基线构建使用本机复制的依赖（不是连接工作树外的 node_modules 软链接）。

| 命令组 | 起点：总／过／败／跳 | 修后：总／过／败／跳 | 结论 |
| --- | --- | --- | --- |
| 全部 unit、architecture、contract、migration，除两个客户端渲染文件 | 986／954／31／1 | 988／968／19／1 | 原 12 项目标失败消除；拒绝测试改为六操作，增加两项 |
| 两个客户端渲染文件（普通 React 模式） | 18／18／0／0 | 18／18／0／0 | 全部通过；不可用 react-server 模式跑 ReactDOM 渲染 |
| integration 常规 59 文件 | 265／237／19／9 | 280／255／16／9 | 两项目标失败消除；结构子测试展开、门户新增两项；登录 HTTP 在起点出现启动阶段失败，修后通过，未把它算本票修复 |
| 六个显式启用隔离 PostgreSQL 的文件 | 37／36／1／0 | 37／36／1／0 | crm-schema 原始字段夹具失败不变；与常规组有重复，不累加 |
| 今日工作、学生筛选、历史任务 HTTP 显式本地组 | 16／14／2／0 | 16／14／2／0 | 只有学生联系电话前置缺失，另一个失败为父测试汇总；无新增 |
| pnpm typecheck | 通过 | 通过 | 均在生成 Next 类型后实际执行 |
| development 本地构建 | 通过 | 通过 | 两个预构建迁移钩子均 skipped_non_production |
| git diff --check | — | 通过 | 无空白错误 |

首次探测曾把两个客户端渲染文件也置于 react-server 模式，产生两次收集失败；已按其实际渲染依赖改为普通 Node React 模式重跑，两边均 18 通过。上表使用最终正确命令，不把这两个调用模式错误当作业务缺陷。初次基线构建的工作树外依赖软链接被 Next 拒绝，改为复制现有依赖后构建与类型检查均通过；没有改构建配置。

“无新增失败”仅指以上已经实际执行的相同命令、对照 `027c28a`；不是全站零失败，也不涵盖 not_run。新失败基线分组保留：核心 19；常规 integration 16；显式数据库 1；显式本地 HTTP 1 个失败子项（Node 同时统计父项，显示 2）。组间重叠，不能把数字直接相加成唯一失败总数。未处理下面的额外失败。

### 扩大范围后仍失败的名称、原因与历史界线

“首次父链观察”表示在实际逐提交测试中首次出现；若没有同时核实源分支父提交，绝对首次仍为未能确认。环境型失败只在两个当前起点复现，没有伪造历史首次提交。


**core 组**

| 测试名称 | 原因（本票不修） | 首次失败定位 |
| --- | --- | --- |
| own profile presents employee display_name consistently as nickname | 界面已改为共用组件，源码正则仍寻找直接的 >暱稱<。 | 首次父链观察 `5b08f6f`；独立源提交未能确认 |
| retired Case write routes authorize and validate path without parsing body or reaching runtime | 旧契约还要求退役写路由使用 requireIdentityActor；现在是已合入的业务路由。 | 首次父链观察 `8fca2c1`；独立源提交未能确认 |
| P3 authoritative read routes expose the exact projection and request-time Access | 源码正则仍要求旧 task_kind 条件文字。 | 首次父链观察 `0379778`；独立源提交未能确认 |
| verifies the committed ordered migration manifest | 固定迁移数量 54 与实际 78 不同。 | 首次父链观察 `1485b00`；独立源提交未能确认 |
| classifies clean rollback and exact empty node-pg-migrate metadata residue | 旧 Neon 引导校验固定 64 个源，与当前 manifest 不同。 | 首次父链观察 `1485b00`；独立源提交未能确认 |
| executes every frozen SQL file in order and always rolls back without a ledger | 同一旧引导固定源数量校验拒绝。 | 首次父链观察 `1485b00`；独立源提交未能确认 |
| reports failed dry-run migration name and SQLSTATE without raw PostgreSQL fields | 旧固定源数量先拒绝，未走到测试预设 migration_sql 阶段。 | 首次父链观察 `1485b00`；独立源提交未能确认 |
| emits only approved plan and migration evidence fields | 固定迁移数量 54 与实际 78 不同。 | 首次父链观察 `1485b00`；独立源提交未能确认 |
| registers exactly the twelve approved capability-backed navigation routes | 仍期待旧 /schools + schools.read，切换后是 /school-directory + 新目录能力。 | 首次父链观察 `027c28a`；独立源提交未能确认 |
| create page contract uses JSON and the required idempotency header | 源码仍要求新建页直接含 idempotency-key；现由共用提交入口承载。 | 首次父链观察 `fe961a4`；独立源提交未能确认 |
| contractor browser model contains task presentation only and no case navigation | 预期 rejected，实际 awaiting_reassignment。 | 首次父链观察 `8fcb7c6`；独立源提交未能确认 |
| contractor browser actions expose only assignee transitions from the resolved OD-06 matrix | 预期 rejected，实际 awaiting_reassignment。 | 首次父链观察 `8fcb7c6`；独立源提交未能确认 |
| long task text remains content, not a source of new links or actions | 预期 rejected，实际 awaiting_reassignment。 | 首次父链观察 `8fcb7c6`；独立源提交未能确认 |
| platform billing page declares bounded operational states | 读取旧 app/platform/billing/page.tsx，文件不存在。 | 在追溯起点 634cf6f 已失败；绝对首次未能确认 |
| platform billing page contains no prohibited billing or tenant controls | 读取旧 app/platform/billing/page.tsx，文件不存在。 | 在追溯起点 634cf6f 已失败；绝对首次未能确认 |
| portal pages cover bounded operational states without forbidden capabilities | 读取旧 app/portal/access/page.tsx，文件不存在。 | 在追溯起点 634cf6f 已失败；绝对首次未能确认 |
| workspace navigation can collapse and reopen on desktop and mobile | 仍寻找已退出的旧侧栏展开变量。 | 首次父链观察 `8fcb7c6`；独立源提交未能确认 |
| workspace navigation is registry-backed, capability-only and fail-closed | 仍要求旧导航筛选源码形状。 | 首次父链观察 `8fcb7c6`；独立源提交未能确认 |
| language toggle updates the translated shell and document language | 仍要求旧标题／语言切换源码形状。 | 首次父链观察 `8fcb7c6`；独立源提交未能确认 |

**integration 组**

| 测试名称 | 原因（本票不修） | 首次失败定位 |
| --- | --- | --- |
| CASE-01 works through PostgreSQL 17 and the real local Next Dev HTTP API | 当前复跑失败于 direct_case_create_connect；起点曾在 postgres_version_inspection 失败，涉及临时环境／夹具，不作业务归因。 | 两个当前对照均出现；历史首次未能确认 |
| creates an existing-student case with audit and idempotency context | 旧应用服务测试角色上下文被 CASE_WORKSPACE_FORBIDDEN 拒绝。 | 首次父链观察 `8fcb7c6`；独立源提交未能确认 |
| maps repository conflicts to the application error contract | 同上，在到达模拟仓储冲突前被拒绝。 | 首次父链观察 `8fcb7c6`；独立源提交未能确认 |
| CRM-05 Advisor Guardian deletion rejects an active relationship through PostgreSQL 17 and real Next Dev HTTP | 当前复跑失败于 unexpected_failure；起点曾为 postgres_version_inspection，未能确认稳定根因。 | 两个当前对照均出现；历史首次未能确认 |
| CRM-01 through CRM-06 work through PostgreSQL 17 and the real local Next Dev HTTP API | 夹具的旧建档人被 STUDENT_CREATE_FORBIDDEN 拒绝；起点曾更早失败于数据库版本检查。两个入口文件导入同一组测试，各记录一次。 | 两个当前对照均出现；历史首次未能确认 |
| CRM-01 through CRM-06 work through PostgreSQL 17 and the real local Next Dev HTTP API | 夹具的旧建档人被 STUDENT_CREATE_FORBIDDEN 拒绝；起点曾更早失败于数据库版本检查。两个入口文件导入同一组测试，各记录一次。 | 两个当前对照均出现；历史首次未能确认 |
| DOC-01 works through PostgreSQL 17 and the real local Next Dev HTTP API | 本地 HTTP 夹具失败于 baseline_seed。 | 两个当前对照均出现；历史首次未能确认 |
| DOC-02 uploads, scans, recovers and downloads through real local HTTP dependencies | 真实依赖门禁失败于 runtime_preflight；需要的旧辅助服务未就绪，不扩建环境。 | 两个当前对照均出现；历史首次未能确认 |
| P2-BE-04 self-managed PostgreSQL 17 + Next HTTP candidate-list fixture | 临时候选名单 HTTP 夹具创建返回 500 INTERNAL_ERROR；起点曾更早失败于 readiness，尚未追到稳定源提交。 | 两个当前对照均出现；历史首次未能确认 |
| staging root wires a private RDS module to the runtime security group | 基础设施静态测试期待旧私网 RDS 装配；实际不匹配。没有执行云操作。 | `534dee9` 引入该测试时即失败，已实跑 |
| tenant transaction pins organization and actor settings with parameterized SET LOCAL calls | 事务上下文已有更多设置／清理，旧 SQL 调用序列不一致。 | 首次父链观察 `8fcb7c6`；独立源提交未能确认 |
| tenant transaction rolls back and releases a client when the operation fails | 断言期望最后调用 ROLLBACK，实际最后为 RESET app.causation_id。 | 首次父链观察 `8fcb7c6`；独立源提交未能确认 |
| the approved Release 1 matrix starts assigned and lets the current assignee accept then complete | 旧任务状态矩阵预期拒绝的动作未拒绝。 | 首次父链观察 `8fcb7c6`；独立源提交未能确认 |
| only the current Primary Advisor can reassign or cancel an active task | 实际 TASK_COMMAND_INVALID，与旧预期错误类别不同。 | 首次父链观察 `8fcb7c6`；独立源提交未能确认 |
| a non-assignee Founder alone can approve an already completed task with a reason | 实际 TASK_COMMAND_INVALID，与旧预期错误类别不同。 | 首次父链观察 `8fcb7c6`；独立源提交未能确认 |
| stale versions, unsupported transitions, and missing reassign targets deny without an effect | 实际 TASK_COMMAND_INVALID，与旧预期错误类别不同。 | 首次父链观察 `8fcb7c6`；独立源提交未能确认 |

显式 PostgreSQL 补测的额外失败：`applies the additive CRM schema and enforces identity/contact history`，夹具引用不存在的 `crm_student_guardian_relationships.end_reason_code`，SQLSTATE 42703；两边相同，历史首次未能确认。

显式本地 HTTP 补测的额外失败：`search hits existing contactPhone`，现行种子没有该合成学生的联系电话，父项 `local Student API filters within the existing advisor visibility` 随之失败。没有为验收补造联系电话。两边相同，历史首次未能确认。四等级今日工作、其余搜索／状态／范围检查和历史任务 HTTP 探测均通过。

起点另有 `database-test login works through the local Next Dev HTTP runtime` 在 postgres_version_inspection 阶段失败，修后通过。此测试未改，不把环境时序波动记作修复。上述首次来源未确认项目是本次调查的剩余限制，不以静态推断补填提交号。

## 6. 可复跑的完整命令与未执行范围

以下在起点独立工作树和修后工作区各执行一次。运行环境移除继承的数据库／远程服务变量，再仅为指定一次性测试提供环回地址；不读取 `.env.migration.neon-*`。测试中涉及数据库的实际连接均为本票新建的一次性 PostgreSQL。原负责人的库只停止／恢复容器以让出本地工具固定的 5432，数据卷未重装、未清空、未查询或写入。

```sh
# 两个客户端渲染文件用普通 React；其余测试需要 server-only 条件。
node --conditions=react-server --test --test-concurrency=1 $(
  rg --files tests/unit tests/architecture tests/contract tests/migration -g '*.test.ts' |
  sort | rg -v '^tests/unit/ui/(standard|case-subpages)\.test\.ts$'
)
node --test tests/unit/ui/standard.test.ts tests/unit/ui/case-subpages.test.ts
```

integration 常规组的准确文件清单如下，每个都是同一条命令的显式参数：

```sh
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
```

六个数据库补测文件分别使用一座全新空库，不共用库内容；容器 `postgres:17.10-alpine3.24`，`--pull=never`、tmpfs、不创建持久卷、仅绑定 127.0.0.1 随机端口。`TEST_DATABASE_URL` 为该次临时库地址，未写入提交。

```sh
for f in tests/integration/case-schema.test.ts  tests/integration/crm-schema.test.ts  tests/integration/identity-access-schema.test.ts  tests/integration/outbox-audit.test.ts  tests/integration/document-transfer-migration-postgresql.test.ts  tests/unit/documents/lifecycle.test.ts; do
  # 每个 f 先创建独立临时空库并设置 TEST_DATABASE_URL。
  node --conditions=react-server --test "$f"
done
```

显式本地接口组：临时库安装已提交基线，再用现有基础／trial seed 和身份配置脚本准备四个非 Founder 合成账号；不迁移或改动负责人的运行库。两次服务分别从独立起点工作树和修后工作区启动，测试不调用浏览器。

```sh
RUN_TODAY_LOCAL=1 RUN_UI_LOCAL_FILTER=1  P3_ISOLATED_POSTGRES_ADMIN_URL="$temporaryAdminUrl"  P3_ISOLATED_POSTGRES_APP_URL="$temporaryAppUrl"  P3_HTTP_BASE_URL=http://localhost:3000  node --conditions=react-server --test --test-concurrency=1  tests/integration/today-trial-levels-local.test.ts  tests/integration/ui-students-filter-local.test.ts  tests/integration/p3-be-05-postgresql-http.test.ts
pnpm typecheck
VERCEL_ENV=development GIT_SHA=027c28a NEXT_DEPLOYMENT_ID=test-cleanup-baseline pnpm build
# 修后使用同一构建命令，NEXT_DEPLOYMENT_ID=test-cleanup-after；标识不同不改变构建逻辑。
git diff --check
```

| 未执行或未进入业务断言的文件 | 原因 |
| --- | --- |
| tests/integration/case-01-dev-browser.test.ts | 历史浏览器门禁；本次无浏览器工具 |
| tests/integration/crm-04-duplicate-review-dev-browser.test.ts | 已有历史 skip；不启用已退役人工合并 |
| tests/integration/crm-05-pending-delete-review-dev-browser.test.ts | 历史浏览器门禁 |
| tests/integration/crm-06-referral-source-case-link-dev-browser.test.ts | 历史浏览器门禁 |
| tests/integration/crm-student-create-dev-browser.test.ts | 历史浏览器门禁 |
| tests/integration/crm-guardian-relationship-dev-browser.test.ts | 导入学生浏览器门禁 |
| tests/integration/doc-01-case-document-registration-read-dev-browser.test.ts | 历史浏览器门禁 |
| tests/integration/doc-02-document-upload-scan-download-dev-browser.test.ts | 历史浏览器及旧辅助服务门禁 |
| tests/integration/internal-email-postgresql.test.ts | 实际含浏览器／邮件验收，不能因文件名当作纯 SQL |
| tests/integration/task-01-case-task-workflow-dev-browser.test.ts | 浏览器测试，本次工具不可用 |
| tests/integration/local-synthetic-identity-postgresql.test.ts | 固定本地库并配置／验证包括 Founder 的账号；不对负责人库运行 |
| tests/integration/p3-08-postgresql-live.test.ts | 两项仍 skip；依赖历史双角色库及第二组织夹具，与现行单机构和单角色基线不一致，不绕过规则构造环境 |

常规组中因未注入数据库变量而 skip 的 schema、document-transfer 与历史任务探测，已由上述补测实际启用；不声称它们在首次命令中通过。辅助断言脚本、fixture 工具不是独立 `*.test.ts` 入口，不计作跳过。

## 7. 文件、环境与回滚

相对起点应用文件清单：

```text
M	AGENTS.md
M	app/api/v1/cases/[caseId]/portal-grants/handler.ts
A	app/not-found.tsx
M	components/cases/CandidateListWorkspace.tsx
M	components/ui/standard.css
M	i18n/en.json
M	i18n/zh-TW.json
M	modules/cases/infrastructure/school-result-runtime.ts
M	tests/architecture/test-database-runtime-boundary.test.ts
M	tests/integration/portal-api-routes.test.ts
M	tests/integration/postgresql-school-target-repository.test.ts
M	tests/integration/school-directory-structure-postgresql.test.ts
M	tests/unit/crm/duplicate-review-service.test.ts
M	tests/unit/crm/duplicate-review-ui.test.ts
M	tests/unit/documents/p4-fe-04.test.ts
M	tests/unit/documents/transfer-ui-contract.test.ts
M	tests/unit/documents/ui-contract.test.ts
```

文档仓库仅新增本报告。未提交既有未跟踪 ui-style-c/。没有新迁移、依赖或构建／部署配置变更。回滚本票应用提交即可撤回代码和断言；无需数据库回滚。只把标准静态 404 替换为本站组件，不新增路由授权。

没有操作非本地数据库、真实网站、爬虫或真实资料；没有登录负责人的 Founder 账号。仅第 0 步合并已授权分支，后续实施／报告分支只推送不合并。

构建：本次 development 构建明确跳过两个生产迁移钩子。合并 main 是否触发平台自动部署未能确认，本票也未授权；不能据本地跳过结果保证生产构建不会执行现有迁移钩子。本票无新增迁移。

独立 QA 只读核查未发现本轮改动的阻断缺陷，并明确提醒：局部通过不可掩盖总回归失败，历史边界可回退不代表当前 078 依赖可直接拆除。以上限制已纳入报告。

收尾已复核：应用工作区与开发服务位于 `rebuild/schools` 的 `027c28a`，`pnpm dev` 报 Ready，`GET /login` 返回 200。未对负责人的原库执行账号登录验证，因此仅确认登录页面可达。两个临时工作树及本票 `/tmp/tx-test-cleanup` 全部删除；`docker ps` 仅原本地 PostgreSQL 容器，`docker volume ls` 仅 `tianxing-local_tianxing_postgres_data`。浏览器与截图仍为 not_run，不能报 Local Dev accepted。
