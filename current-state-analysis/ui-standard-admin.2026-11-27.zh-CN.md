# 管理三页、审计记录与首页收尾（2026-11-27）

结论：管理页面已改用共用 UI（界面）组件；审计页弱化展示，技术资料默认收起；L3 首页副标题只提任务；今日工作资料时间改为本次实时读取时间。**status: partial**：本地可执行的读取与首页核验已完成；管理功能由现有权限拒绝 L1/L3，因此没有使用 Founder、没有执行管理写入，也不能声称管理表单已通过真实浏览器视觉验收。原有测试失败仍在。

```text
status: partial
owner: frontend
scope: 管理页面、审计呈现、今日工作副标题与读取时间；本地合成环境
changed: 共用组件改版、确认框、实时读取时间及回归测试
evidence: 见下列命令与浏览器实录
not_run: Founder 管理页面内容与写入、审计安全范围、真实邮件发送、全量测试、构建与部署
risks_or_stop_conditions: 管理表单视觉/交互仍需有权限者另行验收；12 个既有测试失败与首页既有 lint 错误
```

主代理负责前端、时间读取修复与自测；独立 QA（质量核查）只读审查源码，未操作 Git、数据库或浏览器。合并目标为 `rebuild/schools`（学校重建集成分支），本票不合并、不部署。按当前票限定，不执行原本需要 Founder 的操作。遵循 AGENTS.md 第 8 节，只运行定向检查；本地阶段记录不作为扩展授权。

## 1. 起点与业务边界

应用从 `origin/rebuild/schools` 的 `ba6908e` 建立 `codex/ui-standard-admin`，已包含 `today-trial-levels`（今日工作按试用等级开放）提交 `e920061`；文档从 `origin/main` 的 `87a46c8` 建同名分支，已包含该报告提交 `404b1fc`。两次祖先检查均成功，未自行合并。应用交付提交：`1de407c`；文档提交包含本报告及截图，可由同名分支定位。

依据为 `docs/implementation/UI_STANDARD.md`、`components/ui/standard.tsx` / `standard.css`、文档库 `design/ui-style-c/README.md`，以及 BR-015（K12 试用等级与授权）、BR-070（审计与一致性）、BR-071（隐私与数据边界）与邮件模块现行权限条文。只呈现现有资料，不新增分页、数据、功能或授权。

## 2. 逐项结果

| 范围 | 结果与限制 | 证据位置 |
|---|---|---|
| 身份与权限、员工等级 | 共用页头、白卡、员工表格、标签、条数；重发邀请及等级/启停保存先确认，显示操作对象与拟保存内容。邀请与历史角色编辑采用共用对话框。L1 无权进入，真实表单验收未执行 | `app/(erp)/admin/access/page.tsx`、`components/access/TrialMemberPanel.tsx` |
| 邮件设定 | 先阅读后编辑，卡标题右侧编辑，一组保存；资料版本、服务信息与新密钥输入位于页底「系統資料」。密钥保持 password 输入，已保存密钥仍不回显；确认内容只列发件名称/电邮，不含密钥 | `app/(erp)/admin/email/page.tsx` |
| 邮件范本 | 阅读态只展示已填内容；整卡编辑保存；恢复预设先确认，仍须保存才生效。版本收起。预览沿用真实模板与原有固定安全说明，预览按钮改成非操作标签 | `app/(erp)/admin/email/templates/page.tsx` |
| 审计记录 | 共用页头、范围分页签；弱化表格、真实已加载条数，保留原有游标加载。资源/操作人/请求编号与附加摘要收进页底「系統資料」。审计返回的是脱敏技术摘要，不为显示人名而额外读取姓名 | `components/audit/AuditWorkspace.tsx`、未改的 `f7-client.ts` |
| L3 首页副标题 | 中英新增任务专属文案，L3 使用；其他账号原文不变 | `app/(erp)/today/page.tsx`、两份 i18n 文件 |
| 首页资料时间 | 已修正取时来源；未改统计、范围或刷新机制 | `modules/operations/infrastructure/postgresql-case-dashboard-repository.ts` |

保留保存行为：邀请、重发、历史角色、等级、邮件设置、模板仍调用原接口及原命令；邮件保存结果不确定时保留原幂等尝试与输入锁定，不把取消当作撤销服务端操作。确认框只增加交互确认，不替代权限。通过 TypeScript 语法树对照基点的 6 个 `save` / `resendInvite` 命令处理函数，忽略新增的“保存成功退出编辑态”后完全一致。没有逐项保存需改成整卡的接口改动。

新增共用组件：`ConfirmButton`（带对象内容的确认按钮）、`StateNotice`（统一读取状态提示）。共用组件样式补充保留换行、卡标题字体。没有引入依赖。

## 3. 资料时间原因

原页面不是读取过期的统计缓存：每次请求都实时查询案件摘要，但把“整个组织内案件最近一次被修改的日期”填进了「資料時間」。演示案件上次修改在 11 月 16 日，即使今天读取、任务有变化，该日期仍可能不变。L3 走仅任务分支，使用本次请求时间，所以显示当天。

本票将案件视图的时间改为本次数据库事务的读取时间；L3 保持本次请求时间。没有更改案件/任务统计、没有改变分类范围、没有新增快照刷新任务。原查询甚至没有按顾问分类限制日期聚合；修正后不再从其他案件修改时间取这个展示值。证据：原 `max(updated_at)` 查询替换为 `transaction_timestamp()`；服务每次构建 `live-…` 读取投影，无持久化统计快照读取。

首次本地测试仍读到旧日期：开发服务保留了旧服务器模块。仅重启本地 `pnpm dev`，未动数据库；随后四等级的实时读取测试通过，L2 浏览器显示 2026 年 11 月 27 日当次读取时间。

## 4. 本地浏览器实录

使用 `http://localhost:3000`，现有合成账号和本地密码；**未使用 Founder**。

| 账号 / 操作 | 实际结果 |
|---|---|
| L1 登录 | 成功，首页名称为 `Local trial l1` |
| L1 打开身份与权限、员工等级、邮件设定、邮件范本 | 四个路由均显示「目前帳號無法查看此工作區」「目前帳號沒有此工作區的權限。」；拒绝来自原工作台入口，未绕过 |
| L1 打开审计记录 | 可读 22 条业务记录；只有「業務操作」范围，无安全范围；展开/收起「系統資料」成功。现有资料不足 50 条，无加载更早按钮可操作，不造数据 |
| L3 登录及四个管理路由 | 确认首页名称 `Local trial l3` 后重新逐路由核验，全部拒绝 |
| L3 今日工作 | 显示「查看目前指派給你的任務。」、4 项当前指派任务，无案件卡片与案件统计 |
| L2 国际学校顾问首页 | 名称 `Local trial l2 international`；1 件可见案件、3 项未完成任务、9 项阻碍；资料时间显示当天读取时刻 |

登录表单有时第一次点击只关闭浏览器输入附层，仍停在登录页；再次点击才提交。没有据此改认证。曾在账号切换未成功时得到前一账号首页，核对名称后作废该截图，并重新登录、重新验证全部 L3 路由及重拍。最终交付只含已确认账号的截图。

可执行的非 Founder 操作只有审计阅读/展开；管理邀请、重发、改等级、停用、密钥/范本保存均 **not_run**。未发真实邮件，未读取密钥。管理三页截图为实际拒绝页面，不能作为管理表单样式验收。页面没有专门样式稿；没有新增“稿中有、系统没有”的示意数据或功能。

## 5. 检查结果

环境：Node.js 22、原 pnpm 10.34.4；通过 `PATH=/opt/homebrew/opt/node@22/bin:$PATH` 使用既有工具链。没有新增依赖或升级。

| 实际命令 | 结果 |
|---|---|
| `pnpm typecheck` | 通过，无类型错误 |
| `node --test tests/unit/ui/*.test.ts` | 18 通过、0 失败 |
| `node --conditions=react-server --test tests/unit/access/*.test.ts tests/unit/audit/*.test.ts tests/unit/email/*.test.ts tests/contract/auth-users-route.test.ts tests/contract/audit-events-route.test.ts tests/contract/email-settings-route.test.ts tests/contract/email-template-route.test.ts tests/contract/internal-email-invite-route.test.ts tests/integration/today-trial-scope.test.ts` | 82 项：81 通过、1 失败；失败见下 |
| `node --conditions=react-server --test tests/unit/crm/*.test.ts tests/unit/cases/*.test.ts tests/unit/documents/*.test.ts tests/unit/tasks/*.test.ts tests/unit/notifications/*.test.ts` | 422 项：410 通过、11 失败、1 跳过，与上一票失败名称一致 |
| `RUN_TODAY_LOCAL=1 node --conditions=react-server --test tests/integration/today-trial-levels-local.test.ts` | 重启前 1 通过、4 失败（含父项）；重启后 5 通过、0 失败。真实本地服务与数据库，未写业务数据 |
| `pnpm test:architecture` | 25 通过、0 失败 |
| `pnpm lint` 后接本票 TypeScript/TSX 文件（不含 today 页） | 通过，0 错误、0 警告 |
| 同一 lint 范围加入 `app/(erp)/today/page.tsx` | 既有 1 错误：第 119 行 effect 同步调用 load；本票只改副标题，不改变加载机制 |
| `git diff --check` | 通过 |

lint 完整文件参数：

```text
'app/(erp)/admin/access/page.tsx' 'app/(erp)/admin/email/page.tsx'
'app/(erp)/admin/email/templates/page.tsx' components/access/TrialMemberPanel.tsx
components/audit/AuditWorkspace.tsx components/ui/standard.tsx
modules/operations/infrastructure/postgresql-case-dashboard-repository.ts
tests/integration/today-trial-scope.test.ts tests/integration/today-trial-levels-local.test.ts
tests/unit/audit/audit-ui.test.ts tests/unit/ui/standard.test.ts
```

本票新增/加强检查：L1/L2 的读取时间不依赖旧案件修改时间；四个真实本地等级读取时间落在本次请求窗口；确认按钮禁用时不执行操作；L3 的中英副标题只描述任务。审计原断言 `AuditTable` 改为共用 `Table`，保留原 scope、cursor、Founder 限定、加载入口断言，并新增系统资料、弱化样式与编号保留断言；未删断言来隐藏故障。

新增测试范围发现的既有失败：`own profile presents employee display_name consistently as nickname`。它要求个人资料页源码包含 `>暱稱<`；此前页面已改为共用输入的 `label="暱稱"`。个人资料页和该测试与本票基点均无差异，本票不修其他页面的历史断言。故失败总计是 **11 个前票已知失败＋1 个本次扩大检查范围发现的既有失败**，不称全部通过。

前票 11 项精确失败名（P4（案件文件）、DOC-02（文件上載、掃描與下載）标签沿用前报告）：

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

既有原因分为：重复处理旧授权/入口断言 6 项、学生建档旧契约 2 项、文件组件/生成证据断言 3 项；文档专用测试数据库未配置的结构检查跳过，不连接其他环境替代。本票没有再创建基点工作树重跑，基点判断来自失败名与未改文件对照，不宣称完成独立基点全套复跑。

独立 QA 只读确认时间根因、权限边界与密钥不多显，并指出确认框缺少对象；已补目标姓名/邮箱及拟保存等级、分类、启停状态。其未独立复跑测试或浏览器，数字均为主代理实跑。

## 6. 文件与界面文字

应用相对 `ba6908e` 修改（无新增应用文件）：

- `app/(erp)/admin/access/page.tsx`
- `app/(erp)/admin/email/page.tsx`
- `app/(erp)/admin/email/templates/page.tsx`
- `app/(erp)/today/page.tsx`
- `components/access/TrialMemberPanel.tsx`
- `components/audit/AuditWorkspace.tsx`
- `components/ui/standard.css`
- `components/ui/standard.tsx`
- `i18n/en.json`
- `i18n/zh-TW.json`
- `modules/operations/infrastructure/postgresql-case-dashboard-repository.ts`
- `tests/integration/today-trial-levels-local.test.ts`
- `tests/integration/today-trial-scope.test.ts`
- `tests/unit/audit/audit-ui.test.ts`
- `tests/unit/ui/standard.test.ts`

文档只新增本报告与同名目录 10 张 PNG；既有需求、报告及样式稿不改。`admin/access/levels/page.tsx`、`audit/page.tsx` 的原路由继续嵌入组件，路由文件本身无需改。

新增 `adminUi` 中英键：员工条数、已加载记录条数、资料版本、发送服务、自订范本、新密钥位于系统资料的操作指引、确认保存邮件设置、重新载入、L3 任务副标题。原有界面文字含义未改；范本主体的“自订版本 N”改为“自訂範本”，N 移入系统资料。界面不增加权限或业务状态。

## 7. 截图

原生 PNG，Chrome 设备工具栏 CSS（页面布局）宽度桌面 1440、手机 390；设备像素比 2，文件像素宽 2880/780。四页各两张，另两张首页，共 10 张。手机宽表在记录容器内滚动，页面本身无横向溢出；未获得管理内容访问权，无法据此核验其手机编辑布局。

![身份与权限：L1 拒绝（桌面）](ui-standard-admin.2026-11-27/access-desktop.png)

![身份与权限：L1 拒绝（手机）](ui-standard-admin.2026-11-27/access-mobile.png)

![邮件设定：L1 拒绝（桌面）](ui-standard-admin.2026-11-27/email-desktop.png)

![邮件设定：L1 拒绝（手机）](ui-standard-admin.2026-11-27/email-mobile.png)

![邮件范本：L1 拒绝（桌面）](ui-standard-admin.2026-11-27/templates-desktop.png)

![邮件范本：L1 拒绝（手机）](ui-standard-admin.2026-11-27/templates-mobile.png)

![审计记录：L1 业务读取（桌面）](ui-standard-admin.2026-11-27/audit-desktop.png)

![审计记录：L1 业务读取（手机）](ui-standard-admin.2026-11-27/audit-mobile.png)

![L3 任务首页](ui-standard-admin.2026-11-27/today-l3.png)

![L2 修正后的资料时间](ui-standard-admin.2026-11-27/today-l2.png)

## 8. 未执行与收尾

- 不使用 Founder，故管理表单实际内容与写入交互未验证；安全审计、邀请投递、真实邮件、密钥存储链路未执行。权限不允许就停在拒绝，不改权限。
- 不运行全仓库测试、构建、迁移或部署；不检查/触碰非本地环境，不读取任何 `.env.migration.neon-*`。没有新增结构或刷新机制。
- 本地网站使用应用当前工作目录运行，保持可登录；数据库未重装、未更改业务数据。没有使用真实学校或人员资料，没有运行爬虫或 LLM（大语言模型调用）。
- 验收浏览器连接时曾显示用户已打开的无关网站；未对其操作或导航，随即改用隔离窗口的 localhost。不能把系统自动返回的已有窗口画面说成访问了本项目真实环境；交付截图仅含本地页面。
- 本票未建一次性容器/卷，`docker volume ls` 仅 `tianxing-local_tianxing_postgres_data`。测试临时日志用完删除。AGENTS.md、ui-style-c/ 既有未跟踪文件保留不提交。
- 等待项目负责人核对，不继续下一票，不合并、不部署。

## 9. Founder 只读验收

status: pass（仅本续票的只读验收与样式修正；前票既有测试失败和未执行写入仍按前文保留）
owner: frontend
scope: 本地合成环境四个管理页面、AGENTS.md 原样纳入版本管理、12 张截图。

本节补齐前文未使用 Founder（创始人账号）留下的阅读与编辑态检查，不代表邀请、权限写入或真实邮件已验证。账号为 founder@env01.test.invalid；使用时间为 2026-11-27 **23:27:14–23:34:01**，另为手机布局重拍再次使用 **23:35:33–23:36:47**（Asia/Singapore；第二段从重新登录尝试开始计）。两段结束均执行退出；最后再次打开管理页返回登录页。负责人在这两个时段可能被登出。

| 页面 | 实际阅读结果 | 打开后取消的界面 | 结果 |
| --- | --- | --- | --- |
| 身份与权限 | 9 位本地合成使用者、状态、员工类型、角色、更新与等级管理入口 | 邀请使用者确认框；公司电邮、昵称、等级、员工类型可见；未填写、未发送，点取消 | 通过 |
| 员工等级 | 9 位员工；L1 全部业务、两位 L2 分别国际/本地分类、L3 指派任务、历史账号未设置等级 | 打开国际学校顾问的等级编辑卡；原有分类与状态可见，未改变选项，点取消 | 通过 |
| 邮件设定 | 「未設定」「尚有 2 項未填寫」，系统资料默认收起 | 发件电邮与名称表单，保存不可用；未输入密钥，点取消 | 通过 |
| 邮件范本 | 系统默认主旨、正文与固定安全说明预览 | 主旨与正文编辑框，取消、还原默认、保存按钮；仅点取消 | 通过 |

没有发邀请、改等级、停用账号、保存邮件设定或范本、发送邮件。登录、退出及系统正常读取产生的会话行为不作为业务写入验收。未改权限、接口、数据库或认证机制。

### 样式修正与文件

- `app/(erp)/admin/access/page.tsx`：辅助文字改用统一次要文字样式；等级入口恢复常规宽度；移除单选控件重复装饰圆点。手机截图检查发现表格外层的最小内容宽度撑大页面，给该局部容器加可收缩约束，保留卡内表格横向滚动；重拍后三百九十宽度截图为 780 像素（两倍像素密度），不再撑成 1388 像素。
- `components/access/TrialMemberPanel.tsx`：编辑卡片启用共用组件已有的编辑描边。
- `app/(erp)/admin/email/page.tsx`、`app/(erp)/admin/email/templates/page.tsx`：状态/预览标签放在行容器中，避免被卡片布局拉满整行。
- 根目录 `AGENTS.md`：单独提交 `921f9c0`，说明为「docs: AGENTS.md 原样纳入版本管理」；提交前后 SHA-256 均为 `3b3378f0d500d42eeea23d6cdc169cdad20d00d074c773bfbc7d3dba4d741318`。本票最新授权覆盖前文“不提交”的历史说明，从此纳入版本管理；文件正文没有改字。根目录 `ui-style-c/` 原样保留且未提交。

### 本次检查

- `pnpm typecheck`：通过，0 类型错误。
- `pnpm exec eslint 'app/(erp)/admin/access/page.tsx' 'app/(erp)/admin/email/page.tsx' 'app/(erp)/admin/email/templates/page.tsx' components/access/TrialMemberPanel.tsx`：四个改动文件通过。
- `node --test tests/unit/ui/*.test.ts`：18 通过、0 失败、0 跳过；未改测试断言。
- `git diff --check`：通过。未重新运行前票全套业务回归、数据库测试、构建或部署；本票仅样式修正与授权的只读交互，不将前票结果冒充本次重跑。
- 本地应用继续运行且登录页可打开。未创建临时容器、卷或测试日志；截图直接移入报告目录，下载目录无本票截图残留。`docker volume ls` 仅 `tianxing-local_tianxing_postgres_data`。没有合并、部署、触碰非本地环境或真实资料。

### 截图

均为浏览器原生 PNG 全页截图；桌面视口 1440、手机视口 390，像素密度 2。表格在卡内滚动；截图只含本地合成账号及本地默认配置。以下 12 张为修正后版本。

![身份与权限：桌面阅读态](ui-standard-admin.2026-11-27/founder-access-read-desktop.png)

![身份与权限：桌面编辑态或确认框](ui-standard-admin.2026-11-27/founder-access-edit-desktop.png)

![身份与权限：手机阅读态](ui-standard-admin.2026-11-27/founder-access-read-mobile.png)

![员工等级：桌面阅读态](ui-standard-admin.2026-11-27/founder-levels-read-desktop.png)

![员工等级：桌面编辑态或确认框](ui-standard-admin.2026-11-27/founder-levels-edit-desktop.png)

![员工等级：手机阅读态](ui-standard-admin.2026-11-27/founder-levels-read-mobile.png)

![邮件设定：桌面阅读态](ui-standard-admin.2026-11-27/founder-email-read-desktop.png)

![邮件设定：桌面编辑态或确认框](ui-standard-admin.2026-11-27/founder-email-edit-desktop.png)

![邮件设定：手机阅读态](ui-standard-admin.2026-11-27/founder-email-read-mobile.png)

![邮件范本：桌面阅读态](ui-standard-admin.2026-11-27/founder-templates-read-desktop.png)

![邮件范本：桌面编辑态或确认框](ui-standard-admin.2026-11-27/founder-templates-edit-desktop.png)

![邮件范本：手机阅读态](ui-standard-admin.2026-11-27/founder-templates-read-mobile.png)
