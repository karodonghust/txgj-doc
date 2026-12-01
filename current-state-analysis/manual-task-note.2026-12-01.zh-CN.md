# 人工任务完成说明与家长入口补充（2026-12-01票据）

status: partial
owner: backend
scope: 本地合成环境、家长入口、人工任务说明、需求独立分支及学校对象只读盘点
changed: 成功签发密钥保留与失败提示；人工完成说明、历史读取与行为测试。
not_run: 自动任务各完成页的本地浏览器外观专项；负责人库旧表计数（连接权限拒绝）。远程、部署及本票分支合并未执行。
risks_or_stop_conditions: 全套仍有既有integration失败；旧学校拆除未授权。不能把测试通过或对象清单当作实施拆除授权。

结论：人工任务空说明拒绝已实际通过，L3可完成自己的任务且保留说明；门户签发成功后读取503／网络失败仍显示密钥，401／403清除并隐藏。当前接口缺少授权到家长姓名的可靠映射，按票据回退指纹。需求单独提交，不合并。全部浏览器为本机Chrome无头独立进程，仅本地合成资料，无Founder登录。

## 1. 第0步与分支

fetch核实应用来源 `4b4c8bb`、文档来源 `0bcee71`，均与票据相符。按 `git merge --no-ff --no-edit` 无冲突合并后推送：应用 rebuild/schools `86f9c64`；文档 main `d85a376`。

- 应用 `codex/manual-task-note` 从 origin/rebuild/schools `86f9c64` 创建，提交 `5396c65` 已推送。
- 需求 `codex/br-v71-manual-task-note` 从 origin/main `d85a376` 创建，提交 `1bbd98d` 已推送。
- 报告 `codex/manual-task-note-report` 从相同 origin/main 创建，仅新增本报告、学校对象报告及截图，不混入需求改动。

主代理负责所有写入、自测与浏览器；独立QA按AGENTS.md第4节只读核对源码与报告，不操作Git、数据库或环境。未改AGENTS、规则常量、种子规则、迁移或依赖。原未跟踪ui-style-c/保留。

## 2. 家长入口：规则、实现与行为证据

依据 BR-060（Guardian Portal 核心边界）、BR-063（Guardian Portal 授权）和本票明确要求。`components/portal/access-controller.ts` 负责页面状态与命令，页面使用 useSyncExternalStore 订阅；不是新增接口，也不持久化或记录密钥。

| 情形 | 结果与证据 |
| --- | --- |
| 建立／重新生成成功，随后读取503 | 保存本次一次密钥后刷新，刷新不可用不清除密钥；L2实操拦截GET为503，截图仍显示密钥区，完整mask遮蔽 |
| 随后读取网络失败 | 相同保留；L2新建第二位合成家长授权，拦截GET断网，实际仍显示密钥区 |
| 读取401／403 | controller清除secret、grants、guardians，页面隐藏表单与旧资料；两种状态均行为测试，非源码文字替代 |
| 撤销／重新生成拒绝、409、503、网络错误 | 中英文提示deniedError/conflictError/serviceError/networkError；两种命令×四类失败均行为测试；浏览器撤销503提示实际可见 |
| 重复点击 | command忙时立即返回，按钮disabled；延迟响应测试证明同一在途命令只发一次。**不声称失败后再次操作沿用同一幂等键**，原每次新命令键规则未扩展 |
| 授权区分 | 原列表只有portal_viewer_id、fingerprint等，不含家长关系ID；guardian options虽有姓名，也不能可靠连接。恢复每卡指纹，未凭顺序猜姓名，未扩API |
| 标签 | 外层正常宽度容器包裹Tag，标签不再被grid拉满；两宽度截图核对 |
| 权限与7天 | 现有接口、请求体、7天签发、一次显示与后端权限保持；L1非主顾问及L3继续拒绝 |

新增行为测试14项：rotate成功后503/网络2项；刷新401/403清除2项；revoke/rotate三类HTTP失败6项、网络2项；在途防重复1项；issue成功后刷新失败及指纹不同1项。测试调用实际页面controller，不以源码正则代替。原源码架构测试调整读取范围到抽出的controller，no-store、门户只读与权限保护期待不删除。

## 3. v71需求登记

搜索现行需求无v71占用；BR-037（Task 通用规则）现文要求保存该任务所需完成记录，但未明确人工说明非空，与本票不冲突。登记 `BR-BASELINE-20261201-v71`（人工任务完成说明），来源项目负责人2026-12-01决定，状态confirmed。

仅修改40-tasks、README、CHANGELOG：人工完成须非空一句说明，空白视未填；BR-035（申请准备与提交 Task）、BR-036（面试辅助 Task）原记录凭证不变；旧完成不补写、不重开、不改历史；不恢复Founder逐条验收。无superseded，历史原文保留。需求提交 `1bbd98d` 独立于应用与报告，未合并。

## 4. 人工任务边界与历史

| 入口／读取位置 | 处理与证据 |
| --- | --- |
| app/api/v1/tasks/[taskId]/transitions/route.ts → TaskWorkspaceService → PostgresqlTaskWorkspaceRepository.transition | 现行人工任务HTTP写入。解析原本即要求reason字段；服务补类型保护，缺字段不再抛trim异常；真实仓储只允许manual，在身份／范围／回执重放检查后、任何业务写入前拒绝空白 |
| TaskTransitionControls（任务详情与案件任务复用） | 完成操作显示必填“完成說明”，纯空白禁用提交并显示解释；失败不清输入，过期版本读取后也保留草稿，幂等尝试机制不变 |
| 旧TaskWorkflowService／TaskTransitionRepository契约 | 当前runtime没有为旧服务构造生产适配器；唯一实现为tests/fakes/task-workflow。夹具复用相同非空helper，在重放之后检查，使既有空原因拒绝断言原样通过；不将测试夹具误称线上入口 |
| 自动P3入口 | p3-service／p3-postgresql-repository原申请、面试完成记录及证据检查不动，明确拒绝人工任务进入自动仓储；自动控件文件未改 |
| 动作投影 | 人工completed的requiresReason为true，共享RELEASE_1_TASK_TRANSITION_RULES和tasks_transition_rules完全未改，原完整矩阵一致性检查继续 |
| 任务详情历史 | 先原selectVisibleTasks确认可见，再按organization_id/task_id读取人工completed回执的reason与created_at。返回可选completion_history，列表和自动任务不新增历史；客户端严格解码，旧空值不伪造补写 |
| 完成历史显示 | TaskDetailView共用弱化收起区块，既有可见人读取；L3完成后继续只读至撤销，历史Contractor完成即失权规则未放宽 |

说明存储复用原回执reason、completion_record_json及任务last_transition_reason，不新增列、不迁移历史。说明历史只扩充原有可见任务的展示，不暴露案件、监护人或其他任务。读取错误不退回无鉴权查询。

真实PostgreSQL：one-role-baseline-postgresql使用一次性容器安装78源，既有trial任务验收中补三种拒绝（缺字段、空串、纯空白），逐次比较tasks_tasks、tasks_task_assignments、tasks_task_transition_receipts、audit_events、audit_outbox、shared_idempotency_records的全表摘要，拒绝前后完全相同；成功后重放同键同体摘要不变，历史说明可读，完成动作必填为true。原自动任务真实验收和L3撤销、分类越权、回滚检查继续通过。

旧已成功空说明回执重放另有仓储行为测试：通过当前身份／任务范围后原结果返回，未触发新写入；这条是受控SQL返回测试，**不是声称在真实库补造历史空说明回执**。旧完成的null／空串／非空历史客户端均可读。非法身份、过期版本、缺重派对象原断言保留。原 accept then complete 的空原因拒绝期待未改。

## 5. 浏览器与新增合成记录

使用已有playwright-core驱动本机Chrome，不下载浏览器、不操纵负责人窗口；网络限制localhost/127.0.0.1。界面均1440与390；截图密钥区全部mask，报告不含密钥、Cookie或连接串。

- L2在已有合成案件TX-2027-C30A34BE新建人工任务“合成驗收20261202完成說明”（任务ID c6693565-394e-44a7-a9a1-c3cad687587e），指派L3。
- L3接受、选择完成，输入空格后“確認更新”禁用；输入“合成完成說明：已核對本次驗收資料。”并确认后完成。完成记录展开显示该说明，仍只显示任务内容。
- L1与L2分别查看同一完成任务历史，说明可见；没有更改任何既有任务。
- 门户使用同一已有合成案件，L2重新生成现有合成授权1次（原授权撤销、新增授权1条）；另新建合成监护人“合成監護人20261202完成說明驗收”及学生关系1组、查看者1条、授权1条。新增监护人不是主要联系人，原主要联系人未变。未新建学生或案件。
- 两位合成家长均有有效授权卡片，指纹不同。新建第二位后GET网络失败的密钥保留、撤销503提示已实际检查。L1、L3门户拒绝未放宽。
- 浏览器首次脚本因把option当可见元素、input无显式type及确认框二次确认未点击而等待超时；修正定位与操作后完成，不修改业务去迎合脚本。填写说明会取消原确认勾选，按原流程重新勾选后成功。

not_run：本机现有任务列表仅有人工演示任务，未为自动申请／面试补造整套前置资料，自动任务各种完成页外观专项未执行；其源码未改且已有自动任务真实PG测试继续通过。401/403密钥清除、409/网络命令失败由行为测试覆盖，不伪称每类均浏览器实操。

## 6. 修前修后测试

起点 `86f9c64` 在独立临时工作树，以相同现有依赖和同组命令执行。测试子进程清除继承数据库／云环境变量；数据库测试自行建一次性PostgreSQL，不接负责人持久库。不得用本票合成浏览器写入代替测试。

| 组 | 起点 总/通过/失败/跳过 | 修后 总/通过/失败/跳过 |
| --- | --- | --- |
| core | 992/991/0/1 | 1008/1007/0/1 |
| 客户端渲染 | 19/19/0/0 | 19/19/0/0 |
| integration | 284/263/12/9 | 284/265/10/9 |
| typecheck | 构建生成路由类型后通过（初次缺生成类型，见下） | 通过，退出码0 |
| development构建 | 通过，退出码0 | 通过，退出码0 |

起点工作树初次类型检查因尚无生成的路由类型，在3处报告 RouteContext 未定义；未改源码，development构建生成类型后复跑通过。修后类型检查通过。单独真实PostgreSQL为2项通过、0失败；针对性行为与契约组为37项通过、0失败。

起点比上票11失败多出database-test-login的一次运行失败；这是实际本次对照，不把它藏掉。修后完成空原因拒绝修复计1项；登录测试偶发恢复不算代码修复。其余10个失败是本票不修的既有项：case-create-dev-http direct_case_create_connect；crm-05 deletion unexpected_failure；crm-student-create两个入口均STUDENT_CREATE_FORBIDDEN；doc-01 baseline_seed；doc-02 runtime_preflight；p2-be-04 candidate_list_create_500；staging-db的private RDS静态关系、tenant设置序列、rollback末调用三项。没有删除或跳过这些失败。

新增断言与调整：抽出门户controller后两个源码合同改为同时读取controller，保留原no-store与禁止能力；旧密钥门控正则按本票改为仅denied隐藏，真实行为另测。人工夹具添加非空说明校验，完成空原因拒绝期待未改。真实PG夹具增加原子性摘要与重放，未减少原权限断言。新增完成历史客户端、旧回执重放测试。没有修改共享规则常量、数据库政策或历史迁移。

完整复跑命令（core自动纳入本票新增unit；真实PG新增断言由既有one-role文件调用）：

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
VERCEL_ENV=development GIT_SHA=<对应提交的十六进制编号> NEXT_DEPLOYMENT_ID=local-manual-note pnpm build
```

测试数据库条件跳过沿用上票：core文件schema1项；integration CaseWorkflow、CRM、document035、identity、audit-outbox、P3-08两项、P3-BE-05两项，共9项，缺专用隔离URL／HTTP配置，明确not_run，不声称通过。测试只使用占位Neon模板，未读任何真实.env.migration.neon-*配置、未连接远程。

## 7. 旧学校对象盘点

另见 [旧学校数据库对象摸底](legacy-school-db-objects.2026-12-01.zh-CN.md)。一次性当前基线查询已完成；负责人库postgres角色不允许登录，计数not_run，未改权限或换高权路径。必须保留已改为新目录校验的旧名函数及案件、门户、任务固定引用。学校对象盘点未执行学校拆除，未向负责人库写入学校数据；一次性库基线安装与前述合成浏览器验收写入分别记录。

## 8. 文件与清理

新增应用文件：
- `components/portal/access-controller.ts`
- `modules/tasks/domain/manual-completion.ts`
- `tests/unit/portal-access-controller.test.ts`

修改应用文件：
- `app/(erp)/cases/[caseId]/access/page.tsx`
- `app/api/v1/tasks/handler.ts`
- `components/tasks/TaskDetailView.tsx`
- `components/tasks/TaskTransitionControls.tsx`
- `components/ui/standard.tsx`
- `i18n/en.json`
- `i18n/zh-TW.json`
- `modules/tasks/application/workspace-service.ts`
- `modules/tasks/client.ts`
- `modules/tasks/infrastructure/postgresql-workspace-repository.ts`
- `tests/contract/root-landing-ui.test.ts`
- `tests/fakes/task-workflow.ts`
- `tests/integration/trial-task-assertions.ts`
- `tests/unit/portal-pages.test.ts`
- `tests/unit/portal/p5-fe-06.test.ts`
- `tests/unit/tasks/client.test.ts`
- `tests/unit/tasks/postgresql-workspace-repository.test.ts`

需求仅三文件的独立分支；报告分支仅两报告及截图。不改权限定义、数据库结构、共享规则、认证或依赖。prebuild以VERCEL_ENV=development运行，修前修后均记录 skipped_non_production，prebuild未执行数据库安装；未来合并main／部署未授权，不能根据本地构建断言线上不执行迁移。

收尾核实：一次性工作树已删除；一次性容器已删除；docker仅余 tianxing-local-postgres-1，卷仅余 tianxing-local_tianxing_postgres_data。本票临时目录 /tmp/tx-manual-note 已删除。开发服务已切回 rebuild/schools 的 86f9c64，重新以L3在独立Chrome进程登录并到达 /today；未使用Founder。独立QA最终只读核对未发现阻塞，报告已收窄盘点与prebuild的写入表述。

## 9. 截图

- [l1-history-1440.png](manual-task-note.2026-12-01/l1-history-1440.png)
- [l1-history-390.png](manual-task-note.2026-12-01/l1-history-390.png)
- [l1-portal-1440.png](manual-task-note.2026-12-01/l1-portal-1440.png)
- [l1-portal-390.png](manual-task-note.2026-12-01/l1-portal-390.png)
- [l1-portal-denied-1440.png](manual-task-note.2026-12-01/l1-portal-denied-1440.png)
- [l1-portal-denied-390.png](manual-task-note.2026-12-01/l1-portal-denied-390.png)
- [l2-international-history-1440.png](manual-task-note.2026-12-01/l2-international-history-1440.png)
- [l2-international-history-390.png](manual-task-note.2026-12-01/l2-international-history-390.png)
- [l2-international-portal-1440.png](manual-task-note.2026-12-01/l2-international-portal-1440.png)
- [l2-international-portal-390.png](manual-task-note.2026-12-01/l2-international-portal-390.png)
- [l2-key-network-failure-1440.png](manual-task-note.2026-12-01/l2-key-network-failure-1440.png)
- [l2-key-network-failure-390.png](manual-task-note.2026-12-01/l2-key-network-failure-390.png)
- [l2-key-reload-503-1440.png](manual-task-note.2026-12-01/l2-key-reload-503-1440.png)
- [l2-key-reload-503-390.png](manual-task-note.2026-12-01/l2-key-reload-503-390.png)
- [l2-revoke-failure-1440.png](manual-task-note.2026-12-01/l2-revoke-failure-1440.png)
- [l2-revoke-failure-390.png](manual-task-note.2026-12-01/l2-revoke-failure-390.png)
- [l2-task-assigned-1440.png](manual-task-note.2026-12-01/l2-task-assigned-1440.png)
- [l2-task-assigned-390.png](manual-task-note.2026-12-01/l2-task-assigned-390.png)
- [l2-two-guardian-fingerprints-1440.png](manual-task-note.2026-12-01/l2-two-guardian-fingerprints-1440.png)
- [l2-two-guardian-fingerprints-390.png](manual-task-note.2026-12-01/l2-two-guardian-fingerprints-390.png)
- [l2-two-guardian-fingerprints-en-1440.png](manual-task-note.2026-12-01/l2-two-guardian-fingerprints-en-1440.png)
- [l2-two-guardian-fingerprints-en-390.png](manual-task-note.2026-12-01/l2-two-guardian-fingerprints-en-390.png)
- [l3-blank-note-1440.png](manual-task-note.2026-12-01/l3-blank-note-1440.png)
- [l3-blank-note-390.png](manual-task-note.2026-12-01/l3-blank-note-390.png)
- [l3-completed-history-1440.png](manual-task-note.2026-12-01/l3-completed-history-1440.png)
- [l3-completed-history-390.png](manual-task-note.2026-12-01/l3-completed-history-390.png)
- [l3-portal-denied-1440.png](manual-task-note.2026-12-01/l3-portal-denied-1440.png)
- [l3-portal-denied-390.png](manual-task-note.2026-12-01/l3-portal-denied-390.png)
- [l3-task-accept-confirm-1440.png](manual-task-note.2026-12-01/l3-task-accept-confirm-1440.png)
- [l3-task-accept-confirm-390.png](manual-task-note.2026-12-01/l3-task-accept-confirm-390.png)
