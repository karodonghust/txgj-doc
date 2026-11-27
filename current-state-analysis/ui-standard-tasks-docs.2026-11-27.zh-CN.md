# 任务、文件、通知、个人资料 UI 标准落地

日期：2026-11-27。结论：页面改版、学生范围内搜索与筛选已完成，本地顾问与 L1 操作可审阅；整票 **partial**。L1 今日工作被现有权限规则拒绝，按票停止修复。取消的建档入口调整没有实施。没有合并、部署或修改权限。

```text
status: partial
owner: frontend / backend
scope: 本地合成环境；本票页面、学生读取筛选、共用呈现组件与对应测试
changed: 见下列结果及文件清单
evidence: 本地浏览器、真实本地接口测试、定向单元测试、类型检查与架构检查
not_run: 今日工作权限修复；文件上传/扫描/下载；空通知的已读操作；生产验证
risks_or_stop_conditions: 今日工作权限须另票决定；11 项既有测试失败仍在
```

分工经负责人确认：主代理负责前端、筛选修复、诊断及自测；独立 QA（质量核查）子代理只读检查源码，不改文件，不操作 Git 或数据库。工程本地计划仍记录旧阶段，本次按已放行票据执行，不扩大范围。

## 1. 基点与逐项结果

应用交付提交：`b13089a`；文档交付提交由包含本报告的 Git 提交确定。

两仓库分支均为 `codex/ui-standard-tasks-docs`。应用从 `origin/rebuild/schools` 的 `39f32f0` 开始，已包含学生页面合并；文档从 `origin/main` 的 `4fa2c14` 开始，已包含上一批报告。

| 范围 | 实际结果 | 证据位置 |
| --- | --- | --- |
| 任务列表与详情 | 共用页头、卡片、表格、状态标签、编辑入口、确认框；按已有到期时间判断香港当天／逾期；无假分页 | `components/tasks/TasksDirectory.tsx`、`TaskDetailView.tsx`、`task-due.ts` |
| 全站文件 | 使用现有正确的目录读取组件，复用案件文件卡片与状态色；保留进入案件文件的链接 | `app/(erp)/documents/page.tsx`、`components/documents/DocumentsDirectory.tsx`、`CaseDocumentCard.tsx` |
| 通知 | 统一表格、标签、空状态和提示；保留原有已读与重试流程 | `components/notifications/NotificationsWorkspace.tsx` |
| 个人资料 | 先看后改，昵称一次保存；编号与版本收进系统资料 | `app/(erp)/profile/page.tsx` |
| 学生搜索与筛选 | 在原可见学生范围内叠加姓名／电邮／电话搜索及状态筛选；原范围判定和排序不变 | `app/api/v1/students/route.ts`、`modules/crm/application/read-service.ts`、`modules/crm/infrastructure/postgresql-read-repository.ts` |
| 建档入口调整 | 按最新决定取消；未改学生列表按钮、新建页面或后端建档权限，无需撤回 | 本票差异未包含上述页面和权限定义 |
| L1 今日工作 | 停止修复：服务只接受原有 Founder／Advisor 角色，L1 被拒绝；不是成功结果被前端误判 | `modules/operations/domain/case-dashboard-projection.ts:212`、`modules/operations/infrastructure/postgresql-case-dashboard-repository.ts`、`app/(erp)/today/page.tsx` |

L1 当前实际收到 403，页面显示「無法查看今日工作／目前身份沒有今日工作台的授權」，没有复现上一票的「暫時無法使用」。顾问的该接口也被拒绝。相关权限代码未改，不能借外观票决定 L1 是否应有访问权。

任务负责人目前接口给出角色与编号尾码的标签，未提供可核验的实际名称；保留现有标签，未伪造人名。这一处尚未达到理想的人名呈现，扩充接口资料不在本票内。编号／记录版本本身已收进系统资料。

## 2. 保存、确认与内容边界

任务接收、完成、撤销指派、文件授权、文件撤销及放弃上传仍是原有独立命令，不合并为新的整卡事务；没有更改状态流转、上传与存储含义。共用编辑卡只负责收起／展开，收起不清空输入，所以按钮明确为「收起」而非「取消」。共用确认框显示目标与动作，保留原生校验，确认后进入原有提交处理。个人资料仍仅保存昵称。

本票没有新增依赖。页面继续使用现有共用组件，没有新增业务状态。新增中英文文案都在 `workUi` 命名空间；没有删除或改变既有键的含义。

样式稿有而现有数据／功能没有，未编造的内容共 5 类：任务负责人实际姓名；列表服务端分页；任务列表创建入口；空通知中的示例消息；L1 今日工作的统计与事项（权限拒绝，不伪造内容替代）。文件目录没有添加上传等新动作。


新增界面用语（中英文成对）：

| 键 | 繁体中文 | 英文 |
| --- | --- | --- |
| `edit` | 編輯資料 | Edit details |
| `confirmAction` | 確認執行這次操作？ | Confirm this action? |
| `task` | 任務 | Task |
| `due` | 到期時間 | Due |
| `status` | 狀態 | Status |
| `count` | 共 {{count}} 項 | {{count}} items |
| `overdue` | 已逾期 | Overdue |
| `dueToday` | 今天到期 | Due today |
| `backTasks` | 返回任務清單 | Back to tasks |
| `taskId` | 任務編號 | Task ID |
| `version` | 資料版本 | Record version |
| `notification` | 通知 | Notification |
| `date` | 時間 | Time |
| `actions` | 操作 | Actions |
| `profile` | 帳戶資料 | Account details |
| `userId` | 帳戶編號 | Account ID |
| `collapse` | 收起 | Collapse |

## 3. 本地浏览器实操

使用顾问 `l2-international@local.invalid` 与 `l1@local.invalid`，均用指定本地密码。没有使用 Founder。保留现有数据，只执行票内验收动作。

| 操作 | 顾问实际看到 | L1 实际看到 |
| --- | --- | --- |
| 登录 | 成功 | 成功 |
| 任务筛选 | 全部 3 条，已接收最初 0 条，切回恢复 | 全部 4 条，已接收 1 条，切回恢复 |
| 详情与修改 | 「合成顧問 UI 驗證任務」通过确认框接收，成功提示且状态更新 | 「合成 UI 驗證任務」通过确认框接收，成功提示且状态更新 |
| 全站文件 | 两份现有合成文件，等待上传标签、案件链接可见 | 同样两份文件可见 |
| 通知 | 真实空状态；没有制造通知 | 真实空状态 |
| 个人资料 | 昵称改为「合成顧問 UI 驗證」成功，再恢复原昵称成功 | 昵称改为「合成 L1 UI 驗證」成功，再恢复原昵称成功 |
| 学生搜索 | 电邮命中 1 条，不存在的词为 0 条 | 电话命中 1 条，不存在的词为 0 条，清空后 3 条 |
| 建档入口 | 保留既有按钮，不执行已取消的隐藏要求 | 原样保留 |
| 今日工作 | 接口拒绝，未修权限 | 页面实际显示无权说明，见截图 |

未执行：通知已读（没有现有通知）；自动任务专门转换及文件传输生命周期（本次未具备相应验收前置，未补造数据）。本地两条合成任务已被接收；昵称已恢复。

浏览器操作偏差：调整手机截图宽度时输入焦点误在地址栏，曾意外导航至 Google 的 `390` 搜索地址；随即返回 localhost，未读取或使用搜索结果。故不能声称本次绝对没有外部页面导航。未访问真实学校网站、未使用真实业务资料。

## 4. 测试与检查

运行时使用已安装 Node 22；未升级工具链。

| 命令 | 实际结果 |
| --- | --- |
| `pnpm typecheck` | 通过，退出码 0 |
| `node --conditions=react-server --test tests/unit/crm/*.test.ts tests/unit/cases/*.test.ts tests/unit/documents/*.test.ts tests/unit/tasks/*.test.ts tests/unit/notifications/*.test.ts` | 421 项：409 通过、11 失败、1 跳过、0 无法收集 |
| `node --test tests/unit/ui/*.test.ts` | 16 通过、0 失败 |
| `pnpm test:architecture` | 25 通过、0 失败 |
| `RUN_UI_LOCAL_FILTER=1 node --test tests/integration/ui-students-filter-local.test.ts` | 8 通过、0 失败；固定 localhost，实际登录与本地数据库读取链路 |
| `pnpm exec eslint <本票改动的 ts/tsx 文件>` | 0 错误、1 既有警告：`postgresql-read-repository.ts` 中未使用的 `resolveDuplicateProfile`；未借本票清理 |
| `git diff --check` | 通过 |

学生接口测试覆盖姓名、电邮、电话命中，未命中，active／pending_delete 状态筛选，顾问不可见学生不被搜索带出，以及无效筛选拒绝。任务新增两项测试覆盖香港日期边界与结束状态不标到期。

11 项失败名称与上一批报告记录一致，没有新增失败名称；本次未重跑基点副本，不把该比较写成全量回归通过。其中 P4（案件文件）、DOC-02（文件上載、掃描與下載）的标签沿用上一批报告。精确测试名称如下：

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

原因沿用上一批记录：旧重复处理授权与入口断言 6 项；建档旧契约断言 2 项；文件页旧组件／证据数量断言 3 项。唯一跳过项是文档结构 PostgreSQL 检查，未设置其测试数据库变量。本票不改数据库，未连接其他数据库替代。

本票修改一处既有通知 UI 测试断言：原先检查已替换的 `StaleState` 组件名称，改为同时检查 stale 分支、原提示文字及重新载入动作；没有删除过期重载保护。未执行全量测试或构建（本票未点名授权，按 AGENTS.md 第 8 节）；未执行生产验证。

## 5. 文件清单

应用修改：

- `app/(erp)/documents/page.tsx`
- `app/(erp)/notifications/page.tsx`
- `app/(erp)/profile/page.tsx`
- `app/api/v1/students/route.ts`
- `components/documents/CaseDocumentCard.tsx`
- `components/documents/DocumentsDirectory.tsx`
- `components/notifications/NotificationsWorkspace.tsx`
- `components/tasks/AutomaticTaskTransitionControls.tsx`
- `components/tasks/TaskAssignmentRevocationControl.tsx`
- `components/tasks/TaskDetailView.tsx`
- `components/tasks/TaskDocumentLinks.tsx`
- `components/tasks/TaskDocumentTransferControls.tsx`
- `components/tasks/TaskTransitionControls.tsx`
- `components/tasks/TasksDirectory.tsx`
- `components/tasks/task-ui.tsx`
- `components/ui/standard.tsx`
- `i18n/en.json`
- `i18n/zh-TW.json`
- `modules/crm/application/read-service.ts`
- `modules/crm/infrastructure/postgresql-read-repository.ts`
- `tests/unit/notifications/p4-fe-05.test.ts`
- `components/tasks/task-due.ts`（新增）
- `tests/integration/ui-students-filter-local.test.ts`（新增）
- `tests/unit/tasks/task-due-ui.test.ts`（新增）

文档仅新增本报告与下方 16 张 PNG；需求文档、历史报告、school-tracker 均未改。AGENTS.md 和原有 ui-style-c/ 未提交。权限定义、路由授权、认证、数据库、部署配置及构建脚本均未改。接口仅补齐票据授权的学生筛选，没有扩大可见范围。

## 6. 截图

Chrome 原生完整页面 PNG；CSS 视口为桌面 1440、手机 390，设备像素比 2，故图片宽度为 2880／780。均为本地合成数据。任务阅读／编辑截图在接收前拍摄，后续接收结果见实操表。

### 任务列表

![任务列表 desktop](ui-standard-tasks-docs.2026-11-27/tasks-desktop.png)

![任务列表 mobile](ui-standard-tasks-docs.2026-11-27/tasks-mobile.png)

### 任务详情阅读

![任务详情阅读 desktop](ui-standard-tasks-docs.2026-11-27/task-detail-desktop.png)

![任务详情阅读 mobile](ui-standard-tasks-docs.2026-11-27/task-detail-mobile.png)

### 任务详情编辑

![任务详情编辑 desktop](ui-standard-tasks-docs.2026-11-27/task-edit-desktop.png)

![任务详情编辑 mobile](ui-standard-tasks-docs.2026-11-27/task-edit-mobile.png)

### 全站文件

![全站文件 desktop](ui-standard-tasks-docs.2026-11-27/documents-desktop.png)

![全站文件 mobile](ui-standard-tasks-docs.2026-11-27/documents-mobile.png)

### 通知空状态

![通知空状态 desktop](ui-standard-tasks-docs.2026-11-27/notifications-desktop.png)

![通知空状态 mobile](ui-standard-tasks-docs.2026-11-27/notifications-mobile.png)

### 个人资料

![个人资料 desktop](ui-standard-tasks-docs.2026-11-27/profile-desktop.png)

![个人资料 mobile](ui-standard-tasks-docs.2026-11-27/profile-mobile.png)

### 学生搜索

![学生搜索 desktop](ui-standard-tasks-docs.2026-11-27/student-search-desktop.png)

![学生搜索 mobile](ui-standard-tasks-docs.2026-11-27/student-search-mobile.png)

### L1 今日工作拒绝状态

![L1 今日工作拒绝状态 desktop](ui-standard-tasks-docs.2026-11-27/l1-today-desktop.png)

![L1 今日工作拒绝状态 mobile](ui-standard-tasks-docs.2026-11-27/l1-today-mobile.png)

独立只读 QA 已复核源码、范围披露与 16 张截图存在性；未独立重跑测试、未操作 Git／数据库／浏览器。确认框校验顺序说明和编号标签已按复核意见修正。

## 7. 交接与复核方法

本地应用保持 `http://localhost:3000` 可登录。用上述两账号进入任务列表，筛选并打开现有合成任务；在「更新任務」右侧进入编辑，沿用可用动作并确认。再打开文件、通知、个人资料；昵称保存后可还原。学生列表输入姓名、电邮或电话查看命中，输入不存在的词查看空结果。L1 今日工作的无权说明是本票停止点，不是验收通过。

没有连接非本地数据库，没有写入真实资料，没有运行爬虫或 LLM。最终只保留本地数据库卷 `tianxing-local_tianxing_postgres_data`；自建临时日志与截图联系表收尾删除，保留本地应用运行。完成后停止，不开始下一票。
