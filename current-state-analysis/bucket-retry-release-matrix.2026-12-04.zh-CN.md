# 存储桶检查恢复、发布矩阵与邮件专项

status: pass  
owner: backend  
scope: 本地合成测试、应用集成分支及本票代码与报告分支  
changed: 存储桶检查调度、任务矩阵夹具与生成证据、邮件测试连接池生命周期  
evidence: 以下记录按实际运行区分  
not_run: 真实 OSS、生产部署、全量集成与构建。本票未改动密码重设投递实现。  
risks_or_stop_conditions: 新代码分支待 Claude 核对。持续无法验证桶策略时，生产启动仍等待首次成功验证。

## 合并与交付

|目标|起点|合入|结果|
|---|---|---|---|
|应用 rebuild/schools|f9a612a|2a84b31|78499b5，通过四项检查后推送|
|应用 codex/bucket-retry-release-matrix|78499b5|本票三笔提交|c648f56 存储桶，37c0fa1 发布矩阵，fb209e9 邮件夹具；已推送待核对|

## 实测

|范围|提交|通过|失败|跳过|
|---|---|---:|---:|---:|
|核心组，含架构、契约、迁移|78499b5|1046|0|1|
|渲染|78499b5|20|0|0|
|一次性 PostgreSQL 17 基线|78499b5|2|0|0|
|核心组|本票改动后|1047|0|1|
|桶签名与定时恢复，亦计入核心组|本票改动后|2|0|0|
|确定性发布矩阵与合成夹具就绪检查|本票改动后|9|0|0|
|邮件专项修前|78499b5 的测试代码|0|1|0|
|邮件专项修后|本票改动后|1|0|0|

两个版本的类型检查均以退出码 0 完成。矩阵保留了 108 个场景的唯一性、期望与实际结果比较、产物及摘要校验。各组有重叠，不合计。

```sh
node --conditions=react-server --test --test-concurrency=1 $(rg --files tests/unit tests/architecture tests/contract tests/migration -g '*.test.ts' | sort | rg -v '^tests/unit/ui/(standard|case-subpages)\.test\.ts$')
node --test tests/unit/ui/standard.test.ts tests/unit/ui/case-subpages.test.ts
pnpm typecheck
pnpm test:one-role-baseline-postgresql
node --conditions=react-server --test tests/unit/documents/oss-signed-transfer.test.ts
node --conditions=react-server --test tests/release/phase3-{deterministic-matrix,synthetic-readiness}.test.ts
node --conditions=react-server --test tests/integration/internal-email-postgresql.test.ts
```

## 存储桶恢复

每次检查结束后安排下一次，失败后等 60 秒，成功后等一小时。首次检查成功前启动等待，复查失败后签名请求被拒绝。假时钟与本地假桶验证首次失败后第 59.999 秒仍拒绝，第 60 秒复查成功即可签名，一小时后再次检查。改动文件为 modules/documents/infrastructure/oss-signed-transfer.ts 与 tests/unit/documents/oss-signed-transfer.test.ts。

## 发布矩阵

依据业务需求 40-tasks.zh-CN.md 第 37–42 行与 modules/tasks/domain/release1-policy.ts 所在目录内的现行转换矩阵。重派保留原任务，新受派人要重新接受；完成后无需逐条验收。

|场景|判断与处理|
|---|---|
|task.05（撤回已接受的指派）|进入待重新指派。重新指派给下一人由 task.04 的独立动作覆盖。|
|task.06、task.07（取消）|指派中和已接受时均保留负责人有原因取消的成功断言。|
|task.08（完成后的验收）及自己验收|两种情况都拒绝；当前规则没有从已完成到已验收的动作。|
|取消时缺少原因、跳过中间状态|保留拒绝。|
|外部协作人操作重派|选取真实存在的负责人动作，从待重派改为已指派，实测角色被拒绝；此行改为实际比较拒绝码。|

更新 tests/fixtures/release1/phase3/task-transitions.v1.json、两份 release 测试、合成夹具摘要及 evidence/release1/p3-02 下由测试生成器生成的三份证据。就绪测试的目录清单显式列入既有 p3-16-failure-manifest.json，仍逐项严格比较。未修改任务业务规则。

## 邮件专项断连

在一次性数据库上复现。日志先输出试用邀请各项业务断言通过，随后移除 PostgreSQL 容器时出现 Connection terminated unexpectedly。身份验证池已关闭，但试用邀请断言中的员工目录查询还从本地应用的全局连接池借连接，查询结束后连接回到空闲池，测试没有关闭该池。调整 tests/integration/trial-employee-invite-assertions.ts，让目录查询使用夹具自建的池，沿用相同的事务执行器、数据库角色与隔离检查，在 finally 中随直连客户端一并关闭。相同的邮件专项从失败变为通过，全部业务断言保留。结束时运行中的容器只有本地开发 PostgreSQL。

## 密码重设邮件投递建议（设计）

当前请求通过 Next.js 的 after 回调启动重设处理，请求返回和执行回调之间进程若退出，申请本身可能尚未登记；凭证提交后、发信前退出也可能造成邮件缺失。维持现状无需新增工作，用户可重新申请，代价是用户无法从统一返回页判断是否需要重试，且重试受限流约束。

建议另票接入事务消息表。改动量中等偏大，涉及请求事务、后台领取与重试、模板投递、过期和故障恢复测试。先持久登记请求和待投递事件，再统一响应。消息中只放不透明编号，不保存原始重设凭证。后台需要可重试的安全链接生成方案，例如使用专用服务端密钥和随机请求编号派生凭证，数据库只保存凭证摘要。设计评审时须明确密钥轮换和旧申请作废方式。发送前核查有效期及是否已被新申请取代；处理服务商已收件但回执未落库的情况时，优先采用供应商幂等键。继续沿用统一的用户响应及限流，避免泄露账号是否存在。部署前仍需验证重启、重复投递、过期及邮件服务不可用。
