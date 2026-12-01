# 根地址、界面收尾与过时测试（2026-12-01）

status: partial
owner: frontend
scope: 本地合成环境、外壳与家长入口呈现、已授权的过时测试及夹具
changed: 根地址单一跳转责任、标准状态页、门户拒绝态、过时断言与合法夹具。
not_run: 生产运行模式下的已登录根地址完整矩阵；历史根地址同一异常的首次引入提交；真实远程、部署及本票分支合并。
risks_or_stop_conditions: 本地生产启动的运行保护未放宽；完成任务空原因断言保持失败，等待负责人决定；不能将核心组通过当作全套通过。

结论：当前开发模式根地址 80 次矩阵无控制台错误；界面交付 50 张 PNG；核心过时失败已清零，集成组仍有旧失败。生产模式与历史根因证据不完整，因此整票为部分完成。

## 1. 合并与职责

fetch 后核实应用来源 `8ef593c`、文档来源 `59a4348`。分别以 `git merge --no-ff --no-edit` 无冲突合并，应用集成分支提交 `6dad1e4`、文档 main 提交 `a60760c`，均已推送。应用工作分支 `codex/ui-tail-and-stale-tests`、报告分支 `codex/ui-tail-and-stale-tests-report` 从这两个提交创建。未合并本票分支。

按 AGENTS.md 第4节，主代理负责全部写入与自测；独立 QA 子代理只读核查源码和证据，不操作 Git、数据库或环境。本次未改 AGENTS.md。未新增迁移、依赖、未清空数据库，未使用 Founder 登录。应用根目录原有未跟踪 ui-style-c/ 原样保留、不提交。

## 2. 根地址核查：已核实与限制

业务解释：以前根地址既由服务器决定去登录还是今日工作，外壳又自行判断并发起第二次跳转。外壳还可能在认证过程中遮住服务器的跳转内容。现在只让现有服务器入口负责根地址跳转；外壳不再与它竞争。服务器仍验证会话、组织和今日工作能力；其他业务页面的权限检查不变。

证据：`components/layout/AppFrame.tsx` 的 isRootLanding 分支和删除的根地址客户端 replace；`app/page.tsx` 的 cookies、resolveRequestAccessContext、today.read 检查原样未改；新增 `tests/contract/root-landing-ui.test.ts` 防止以后删除这些检查。该源码测试不代替浏览器。

当前开发服务修复前的80次探测实际捕获：`Failed to execute 'measure' on 'Performance': '​Home' cannot have a negative time stamp.`，以及访客认证请求401。上票记录的 hooks 数量错误本次未稳定复现，不能证明这两个错误拥有完全相同的内部原因。删除重复转场后，同一驱动80次均无 pageerror 或 console.error，客人回登录，L1、L2、L3回今日工作。对底层 React 性能计时异常的推断仅限“与双重转场有关”，未声称定位框架缺陷。

| 提交／方式 | 实际执行 | 结果与可得结论 |
| --- | --- | --- |
| 6dad1e4 独立临时工作树，开发模式 | 4身份×4方式×5次=80次 | 每组均捕获HTTP500；登录后探测能推进但根地址及身份读取异常。未取得同一性能或hooks错误的干净对照，不能据此认定首次引入 |
| 027c28a 独立临时工作树，开发模式 | 同80次 | 同样500；未能确认是否与上票异常同因 |
| 5a92e97 独立临时工作树，开发模式 | 同80次 | 同样500；不能断言该提交即首次引入 |
| 本票修后，主工作目录开发模式 | 同80次 | 0控制台错误／0操作异常，目标页面符合身份 |
| 三个历史版本，本地 production 构建 | 各自 VERCEL_ENV=development 构建与 typecheck | 均退出0；prebuild显示 skipped_non_production，不执行迁移 |
| 三个历史版本，production 启动浏览器 | 每版访客20次，登录L1时中断 | 页面无可填写的登录框；完整已登录矩阵 not_run，不能用构建成功替代 |
| 本票 production | 构建成功，启动与浏览器另行尝试 | 见下文环境边界；已登录矩阵未完成 |

驱动使用已有 playwright-core 1.55.0 和本机 Chrome headless，新建独立浏览器，不连接负责人窗口；网络拦截只允许 localhost/127.0.0.1。直接打开、页面内链接、登录后访问根地址、后退各重复5次。“站内链接”用驱动在当前页面注入普通同源 `/` 链接（现有导航通常去 /today），不是声称测试了不存在的产品菜单；访客的登录后组仅覆盖登录页返回根地址，不伪称访客完成认证。每次收集 pageerror 与 console.error，等待650ms。

历史工作树复制现有本地配置与已安装依赖，不读 Neon 私密配置，不迁就旧代码改库。最初开发启动误携带 VERCEL_ENV 后已去掉并完整重跑上述80次；保留后一次结果。三个历史版本500的更深原因未能确认，没有看到足以断定数据库结构不兼容的证据。

生产模式限制：`lib/runtime/runtime-environment.ts:70–78` 明确要求本地 development 配 NODE_ENV=development，并拒绝 VERCEL_ENV。生产服务器使用 NODE_ENV=production，不能假装为开发认证。构建阶段仅设置 VERCEL_ENV=development 以避开生产迁移，启动阶段不以关闭保护方式强行登录。第一次本票启动遗漏构建身份，原始错误为 `GIT_SHA is required for a production multi-instance build`；补齐 GIT_SHA 与 NEXT_DEPLOYMENT_ID 后重新尝试，结果另记于本节补充。没有修改 next.config、认证或运行模式。

实际命令形式：
```sh
# 每个独立工作树分别运行；配置仅来自现有本地开发配置
pnpm exec next dev -p 3100
node /tmp/tx-ui-tail/root-matrix.cjs http://localhost:3100 <版本-dev>
VERCEL_ENV=development GIT_SHA=<版本> NEXT_DEPLOYMENT_ID=local-ui-tail-final pnpm build
GIT_SHA=<版本> NEXT_DEPLOYMENT_ID=local-ui-tail-final pnpm exec next start -p 3100
node /tmp/tx-ui-tail/root-matrix.cjs http://localhost:3100 <版本-prod>
```

## 3. 界面交付与合成写入

| 范围 | 实际结果 | 证据 |
| --- | --- | --- |
| 404 | 共用居中状态容器、卡片有边距与间距；两宽度、四身份、中英文响应均404；公开可读 | app/not-found.tsx、StatePage、ui-centered-state；16张404截图 |
| 返回入口 | 使用既有 /today 或 defaultWorkspacePath(capabilities)，L3具有今日工作能力，无新增授权 | AppFrame、原能力集合；L3根地址实操到今日工作 |
| 家长入口 | 共用页头、卡片、下拉、提示、按钮、标签、弱化系统资料；读取拒绝不显示建立表单、旧密钥或旧授权资料 | access/page.tsx 的 canManage 门控；L1拒绝／L2允许／L3外壳拒绝 |
| 外壳状态 | 说明改中英文，无旧 Contractor 泛称；无权时给实际能力对应返回入口 | shellState 文案与外壳截图 |
| 密钥 | 原一次显示、签发／重新生成／撤销接口与7天规则未变；截图 mask 遮住完整密钥 | 2张主顾问成功截图，未保存明文密钥 |
| 响应式 | 48个页面组合 document.scrollWidth≤innerWidth | 浏览器实际检测，两宽度无横向页面滚动 |

BR-060（Guardian Portal 核心边界）及 BR-063（Guardian Portal 授权）继续由后端强制执行；隐藏表单不是新增权限。既有加载状态中的失败、拒绝及会话说明统一呈现（撤销／重新生成的其他失败反馈未全面验收），不修改API响应或门户授权逻辑。此次没有主动吊销现有会话来制造过期态，真实会话过期专项验收 not_run；源码仍有对应状态。

本票未新建学生或案件。使用上一票已明确标为合成的案件 TX-2027-C30A34BE，学生“合成測試 20261201 基線續票”、监护人“合成監護人 20261201 基線續票”。L2主顾问建立1个查看者及1个授权；为重拍遮密钥截图重新生成1次，原授权撤销、新授权有效，因此新增2条授权记录、1条查看者记录。不删除既有数据，不涉及真实人员；不报告密钥、Cookie或连接串。

新增界面文案集中在中英文词典 shellState（15键）与 portalAccessUi（27键），含返回入口、会话状态、家长入口操作和授权状态。原“只有Founder或主要顾问”说明改为不泄露旧角色的拒绝说明；权限仍以既有服务端结果为准。系统资料仅收纳原有指纹和版本，不增加暴露内容。

截图索引见末尾：guest、l1、l2-international、l3 × zh-TW/en × 1440/390 × 404/portal/denied，共48张；另2张主顾问成功签发。访客访问受保护页面看到登录页；L3看到外壳拒绝而非门户内部数据，这是正确边界。访客登录页原品牌说明在英文时仍有中文，本票未重做登录页，不声称该既有页面完整双语。

## 4. 过时测试逐项处理

没有删除测试文件，没有 skip 新增或注释掉断言。新增根地址2项、冻结迁移前缀拒绝1项、状态容器渲染1项。

九项依据上一票第5节及 BR-037（Task 通用规则）：“拒绝结束当前 TaskAssignment，Task 保留并等待 Primary Advisor 在同一 Task 上重派”“新 Assignee 重新接受，不创建替代 Task”“Founder 不逐条验收，也不经过 approved”。BR-012（授权模型）要求实际能力，不以单个旧角色代替。

| 九项 | 处理与保留约束 |
| --- | --- |
| accept then complete | 按票据例外，空原因完成的期待值和断言一字未改，仍失败；不代负责人决定 |
| Primary Advisor reassign/cancel | 先拒接进入等待重派，再同任务 assigned；新增旧指派结束、独立新指派、新受派人重新接受断言，保留无关顾问拒绝 |
| Founder approve completed | 旧approved已退役，新写入对所有角色均拒绝且无副作用；不恢复老板逐条审核 |
| stale/unsupported/missing target | 使用现行assigned重派命令触发目标必填；保留过期版本、无关人、缺对象和无副作用保护 |
| contractor presentation | 拒接动作改等待重派，敏感资料与无案件链接保护不动 |
| contractor transitions | assigned接受／等待重派；历史rejected及awaiting均无新增动作 |
| contractor long text | 当前动作替换，长文本不能注入链接或动作断言保留 |
| case existing-student | 合法角色＋能力上下文，6个独立ID含主顾问指派；非workspace角色不访问仓储断言保留 |
| case repository conflicts | 同样修合法上下文与ID，仓储冲突映射期待值保留 |

`tests/fakes/task-workflow.ts` 对齐 assigned 重派并保存 assignmentHistory；失败提交检查之后才结束旧指派、写新指派，避免内存夹具失败也留下历史。只修改测试夹具，不改任务业务逻辑。

核心其余14项均为过时结构／呈现断言，逐项如下（没有将仅因实际代码不同就判为正确）：

| 序 | 原失败 | 依据与修改 |
| --- | --- | --- |
| 1 | own profile nickname | 已合并UI批次以 FilledData/Input 展示暱稱，验证 label与真实display_name，不再匹配旧HTML字面片段；管理员邮箱断言不动 |
| 2 | P3 authoritative reads | 已合并试用等级开放今日工作及任务范围，检查request-time Access、绑定参数、有效成员组织、L1/L2分类/L3指派与脱敏；不扩大角色允许清单 |
| 3 | ordered migration manifest | 已批准78源后固定54过时；从实际SQL文件独立列举排序，与manifest名称、唯一性逐一比较，再独立sha256原始字节；原tamper测试保留 |
| 4 | clean rollback metadata | Neon旧引导明确冻结至065，测试提供经独立完整性校验的64源前缀，不喂入新本地目录迁移；空元数据清理期待不变 |
| 5 | execute frozen SQL rollback | 同冻结前缀，逐文件执行顺序与无ledger回滚断言继续 |
| 6 | failed dry-run SQLSTATE | 同前缀，失败SQLSTATE和敏感字段不外泄保护继续 |
| 7 | approved evidence fields | 同前缀；拒绝未批准属性按对象键递归验证，避免把合法SQL文件名中email字符串误判为账号字段；主机／秘密值不泄露保护继续 |
| 8 | create page JSON/idempotency | 已合并 fe961a4 将旧reconstruction创建页退役，改为notFound且无表单、fetch、pilot、幂等动作；活跃建案路由测试仍在，不是删除幂等要求 |
| 9 | billing bounded states | BR-003（Release 1 范围）已排除计费；修正真实路由组路径，验证notFound与不发请求、不展示表单按钮 |
| 10 | billing forbidden controls | 同BR-003；禁止计费／租户控制断言保留，修正确切文件路径 |
| 11 | portal bounded states | 路由组路径修正，状态和禁止能力保护保留；原硬编码文案改查词典与一次密钥清除、拒绝表单门控 |
| 12 | collapse navigation | 已合并标准样式明确顶部导航，不再测试已退役左侧栏；检查TopBar及响应式呈现 |
| 13 | registry capability navigation | 仍检查registry来源、capability-only、无能力空导航、管理项权限、原顺序及无个人资料；不按旧角色推断权限 |
| 14 | language toggle | 已合并顶部导航语言切换结构，检查原切换行为、品牌中英文键一致，不再依赖旧侧栏结构 |

Neon项只修改测试，未改脚本，也未连接远程。新增测试明确当前扩展manifest不被旧Neon引导接受；前缀末文件名和摘要另有固定锚点，防止仅拿生成值与自己比较。现有测试读取的是已跟踪占位模板 `.env.migration.neon-test.example`；三份真实Neon迁移配置未读未用。

## 5. 前后对照、剩余失败与命令

对比起点为本票第0步后的 `6dad1e4` 独立工作树。数据库集成检查由各测试新建一次性PostgreSQL，不连接负责人持久库运行测试。浏览器实操才连接现有本地合成服务。

| 组 | 起点 总/通过/失败/跳过 | 修后 总/通过/失败/跳过 |
| --- | --- | --- |
| core | 989/971/17/1 | 992/991/0/1 |
| 客户端渲染 | 18/18/0/0 | 19/19/0/0 |
| 常规integration＋school-result-auth | 284/258/17/9 | 284/264/11/9 |
| pnpm typecheck | 退出0 | 退出0 |
| development构建 | 退出0 | 退出0，两个prebuild均skipped_non_production |

集成组修复的五项为三个任务过时状态及两个建案夹具。database-test login起点有一次运行失败，修后成功属环境波动，本票未修该功能，不能计为代码修复。无新增失败名称。保留失败逐项在下表；没有将运行失败改成skip。

| 测试位置／名称 | 仍失败原因／本票处理 |
| --- | --- |
| case-create-dev-http：CASE-01（案件创建）real HTTP | direct_case_create_connect，旧harness运行阶段失败；不修 |
| crm-05-deletion-probe-dev-http | unexpected_failure；深层原因未能确认，不修 |
| crm-student-create-dev-http（由两个入口各执行一次） | STUDENT_CREATE_FORBIDDEN，旧夹具授权不符；共计2项，不修 |
| doc-01-case-document-dev-http | baseline_seed失败，不修 |
| doc-02-document-upload-scan-download-dev-http | runtime_preflight失败，不修 |
| p2-be-04-candidate-list-dev-http | candidate_list_create_500_INTERNAL_ERROR，不修 |
| staging-db：private RDS wiring | 静态配置期待runtime_to_private_postgresql与当前文件不符；未执行云操作，不修 |
| staging-db：tenant settings | 当前新增actor_kind等设置与精确SQL序列不符，不修 |
| staging-db：rollback | 当前清理RESET causation_id与固定末调用ROLLBACK期待不符，不修 |
| task-workflow：accept then complete | 空原因完成没有拒绝，Missing expected rejection；按票据明确保留 |

下列完整命令两边一致；core会自动纳入本票新增测试，客户端渲染必须用普通Node模式。学校结果匿名鉴权文件两边都追加，不遗漏。测试启动器清除继承的数据库及云环境变量，子测试自行创建临时本地服务。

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
 tests/integration/today-trial-scope.test.ts \
 tests/integration/school-result-auth-dev-http.test.ts
# 两边 integration 命令均追加 tests/integration/school-result-auth-dev-http.test.ts（本票起点已有）。
pnpm typecheck
VERCEL_ENV=development GIT_SHA=<对应提交的十六进制编号> NEXT_DEPLOYMENT_ID=local-ui-tail-final pnpm build
```

既有条件跳过逐项见后续附录，不冒充已验证。合并部署与远程运行一律not_run；未改构建或部署文件。已执行构建中生产迁移入口明确跳过，不代表未来合入main时也会跳过。

## 6. 文件与收尾

新增：`tests/contract/root-landing-ui.test.ts`，本报告和50张PNG。

应用修改文件：
- `app/(erp)/cases/[caseId]/access/page.tsx`
- `app/not-found.tsx`
- `components/layout/AppFrame.tsx`
- `components/ui/standard.css`
- `components/ui/standard.tsx`
- `i18n/en.json`
- `i18n/zh-TW.json`
- `tests/contract/auth-users-route.test.ts`
- `tests/contract/p3-task-read-routes.test.ts`
- `tests/fakes/task-workflow.ts`
- `tests/integration/case-workspace-service.test.ts`
- `tests/integration/task-workflow.test.ts`
- `tests/migration/local-runner.test.ts`
- `tests/migration/neon-test-runner.test.ts`
- `tests/unit/case-reconstruction-ui-model.test.ts`
- `tests/unit/contractor-workspace-model.test.ts`
- `tests/unit/platform-billing-overview-page.test.ts`
- `tests/unit/portal-pages.test.ts`
- `tests/unit/ui/standard.test.ts`
- `tests/unit/workspace-shell-ui.test.ts`

本票不新增生产功能、权限、迁移或依赖；原UI样式稿未提交。最终收尾核对另记于下文。

## 7. 截图索引

- [guest-en-1440-404.png](ui-tail-and-stale-tests.2026-12-01/guest-en-1440-404.png)
- [guest-en-1440-denied.png](ui-tail-and-stale-tests.2026-12-01/guest-en-1440-denied.png)
- [guest-en-1440-portal.png](ui-tail-and-stale-tests.2026-12-01/guest-en-1440-portal.png)
- [guest-en-390-404.png](ui-tail-and-stale-tests.2026-12-01/guest-en-390-404.png)
- [guest-en-390-denied.png](ui-tail-and-stale-tests.2026-12-01/guest-en-390-denied.png)
- [guest-en-390-portal.png](ui-tail-and-stale-tests.2026-12-01/guest-en-390-portal.png)
- [guest-zh-TW-1440-404.png](ui-tail-and-stale-tests.2026-12-01/guest-zh-TW-1440-404.png)
- [guest-zh-TW-1440-denied.png](ui-tail-and-stale-tests.2026-12-01/guest-zh-TW-1440-denied.png)
- [guest-zh-TW-1440-portal.png](ui-tail-and-stale-tests.2026-12-01/guest-zh-TW-1440-portal.png)
- [guest-zh-TW-390-404.png](ui-tail-and-stale-tests.2026-12-01/guest-zh-TW-390-404.png)
- [guest-zh-TW-390-denied.png](ui-tail-and-stale-tests.2026-12-01/guest-zh-TW-390-denied.png)
- [guest-zh-TW-390-portal.png](ui-tail-and-stale-tests.2026-12-01/guest-zh-TW-390-portal.png)
- [l1-en-1440-404.png](ui-tail-and-stale-tests.2026-12-01/l1-en-1440-404.png)
- [l1-en-1440-denied.png](ui-tail-and-stale-tests.2026-12-01/l1-en-1440-denied.png)
- [l1-en-1440-portal.png](ui-tail-and-stale-tests.2026-12-01/l1-en-1440-portal.png)
- [l1-en-390-404.png](ui-tail-and-stale-tests.2026-12-01/l1-en-390-404.png)
- [l1-en-390-denied.png](ui-tail-and-stale-tests.2026-12-01/l1-en-390-denied.png)
- [l1-en-390-portal.png](ui-tail-and-stale-tests.2026-12-01/l1-en-390-portal.png)
- [l1-zh-TW-1440-404.png](ui-tail-and-stale-tests.2026-12-01/l1-zh-TW-1440-404.png)
- [l1-zh-TW-1440-denied.png](ui-tail-and-stale-tests.2026-12-01/l1-zh-TW-1440-denied.png)
- [l1-zh-TW-1440-portal.png](ui-tail-and-stale-tests.2026-12-01/l1-zh-TW-1440-portal.png)
- [l1-zh-TW-390-404.png](ui-tail-and-stale-tests.2026-12-01/l1-zh-TW-390-404.png)
- [l1-zh-TW-390-denied.png](ui-tail-and-stale-tests.2026-12-01/l1-zh-TW-390-denied.png)
- [l1-zh-TW-390-portal.png](ui-tail-and-stale-tests.2026-12-01/l1-zh-TW-390-portal.png)
- [l2-international-en-1440-404.png](ui-tail-and-stale-tests.2026-12-01/l2-international-en-1440-404.png)
- [l2-international-en-1440-denied.png](ui-tail-and-stale-tests.2026-12-01/l2-international-en-1440-denied.png)
- [l2-international-en-1440-portal.png](ui-tail-and-stale-tests.2026-12-01/l2-international-en-1440-portal.png)
- [l2-international-en-390-404.png](ui-tail-and-stale-tests.2026-12-01/l2-international-en-390-404.png)
- [l2-international-en-390-denied.png](ui-tail-and-stale-tests.2026-12-01/l2-international-en-390-denied.png)
- [l2-international-en-390-portal.png](ui-tail-and-stale-tests.2026-12-01/l2-international-en-390-portal.png)
- [l2-international-zh-TW-1440-404.png](ui-tail-and-stale-tests.2026-12-01/l2-international-zh-TW-1440-404.png)
- [l2-international-zh-TW-1440-denied.png](ui-tail-and-stale-tests.2026-12-01/l2-international-zh-TW-1440-denied.png)
- [l2-international-zh-TW-1440-portal.png](ui-tail-and-stale-tests.2026-12-01/l2-international-zh-TW-1440-portal.png)
- [l2-international-zh-TW-390-404.png](ui-tail-and-stale-tests.2026-12-01/l2-international-zh-TW-390-404.png)
- [l2-international-zh-TW-390-denied.png](ui-tail-and-stale-tests.2026-12-01/l2-international-zh-TW-390-denied.png)
- [l2-international-zh-TW-390-portal.png](ui-tail-and-stale-tests.2026-12-01/l2-international-zh-TW-390-portal.png)
- [l3-en-1440-404.png](ui-tail-and-stale-tests.2026-12-01/l3-en-1440-404.png)
- [l3-en-1440-denied.png](ui-tail-and-stale-tests.2026-12-01/l3-en-1440-denied.png)
- [l3-en-1440-portal.png](ui-tail-and-stale-tests.2026-12-01/l3-en-1440-portal.png)
- [l3-en-390-404.png](ui-tail-and-stale-tests.2026-12-01/l3-en-390-404.png)
- [l3-en-390-denied.png](ui-tail-and-stale-tests.2026-12-01/l3-en-390-denied.png)
- [l3-en-390-portal.png](ui-tail-and-stale-tests.2026-12-01/l3-en-390-portal.png)
- [l3-zh-TW-1440-404.png](ui-tail-and-stale-tests.2026-12-01/l3-zh-TW-1440-404.png)
- [l3-zh-TW-1440-denied.png](ui-tail-and-stale-tests.2026-12-01/l3-zh-TW-1440-denied.png)
- [l3-zh-TW-1440-portal.png](ui-tail-and-stale-tests.2026-12-01/l3-zh-TW-1440-portal.png)
- [l3-zh-TW-390-404.png](ui-tail-and-stale-tests.2026-12-01/l3-zh-TW-390-404.png)
- [l3-zh-TW-390-denied.png](ui-tail-and-stale-tests.2026-12-01/l3-zh-TW-390-denied.png)
- [l3-zh-TW-390-portal.png](ui-tail-and-stale-tests.2026-12-01/l3-zh-TW-390-portal.png)
- [primary-created-key-1440.png](ui-tail-and-stale-tests.2026-12-01/primary-created-key-1440.png)
- [primary-created-key-390.png](ui-tail-and-stale-tests.2026-12-01/primary-created-key-390.png)

## 8. 条件跳过与证据边界

以下为原测试自己的环境条件跳过，修前修后相同，本票未新增skip：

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

## 9. 最终验证补充

应用提交：`4b4c8bb`，分支 `codex/ui-tail-and-stale-tests`；对应最终测试为核心992/991通过/0失败/1跳过、界面19/19/0/0、integration284/264/11/9。typecheck与构建均退出0。除明确新增测试外，修前修后采用相同命令与环境隔离。没有新增失败，仍非全套零失败。

生产模式补充：补齐构建身份后，`next start -p 3100` 的访客20次全部到登录页，无控制台错误；L1登录在定位电邮框时30秒超时，原始错误 `locator.fill: Timeout 30000ms exceeded; waiting for locator('input[type=email]')`。因为配置 output:standalone，随后复制本次构建静态资源到生成目录，按提示用 `PORT=3100 HOSTNAME=127.0.0.1 GIT_SHA=6dad1e4 NEXT_DEPLOYMENT_ID=local-ui-tail-final node --env-file=.env.local .next/standalone/server.js` 重试：访客20次仍全部到登录页、无控制台错误；同样无法登录。页面实际文字为“登入服務目前不可使用”“目前沒有可用的登入方式”，没有账号输入框。这与既有本地development/production运行保护边界一致；未对认证机制做猜测性修复，L1/L2/L3生产矩阵均 not_run。

独立QA最终只读确认根地址服务端授权仍在、拒绝态密钥及系统资料门控已补齐、冻结迁移前缀及夹具保护没有放宽；提醒源码断言不能代替浏览器，本报告已分开记录。会话过期专项、rotate/revoke各类错误反馈不声称实际验收。

最终收尾：应用 `4b4c8bb` 已推送（首次TLS连接失败，原命令重试成功）；没有合并本票。三个临时工作树已删除，临时生产端口3100不再监听；Docker只剩 tianxing-local-postgres-1，卷只剩 tianxing-local_tianxing_postgres_data。开发服务已切回第0步后的 rebuild/schools `6dad1e4`，localhost:3000 可登录。一次性工具及本票 /tmp/tx-ui-tail 已删除，不删除负责人持久数据。截图50张均为PNG且密钥完整遮蔽。应用工作区仅保留票前未跟踪 ui-style-c/，没有其他未提交改动；文档只提交本报告及同名截图目录。
