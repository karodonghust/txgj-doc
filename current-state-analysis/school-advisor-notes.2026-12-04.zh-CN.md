# 学校顾问备注实施与验收

status: partial  
owner: backend  
scope: BR-051（学校目录与数据变更）v73（学校顾问备注），Schools 契约第 9.1 节  
changed: 后端分支 codex/school-advisor-notes，052302e  
evidence: 真实本地 HTTP、PostgreSQL、两位 L2 分别中英文操作，L1、L3 阅读  
not_run: 全量集成、构建、部署、远程数据库、负责人本地库升级、独立 Claude 代码复核  
risks_or_stop_conditions: 前端默认可见数量超过五条，待修。

## 固定提交合并

每次在合并后分别执行核心、渲染、类型检查，三项成功才推送。两次文档合并检查对应应用 78499b5。数字均为通过／失败／跳过。

|目标|固定提交|合并提交|核心|渲染|类型检查|
|---|---|---|---|---|---|
|文档 main|48f05ef|a0aa336|1046/0/1|20/0/0|通过|
|文档 main|a74692d|30d79dc|1046/0/1|20/0/0|通过|
|应用 rebuild/schools|fb209e9|f36e33b|1047/0/1|20/0/0|通过|
|应用 rebuild/schools|7083f48|15e5eff|1050/0/1|20/0/0|通过|

## 后端及隔离

迁移 084 增加备注和幂等回执两表，均强制组织行级安全。回执另受请求人限制，返回首次成功时的响应。每次写入重查身份，同一事务完成备注、审计和回执。按学校串行处理备注写入，避免两人同时取得第三个置顶位，学校资料的版本独立。审计保存作者、动作、学校和备注编号，不含正文。架构测试检查应用、模块、脚本、组件和 worker 对备注表与仓储的直接依赖。外部 school-tracker 不在此自动扫描范围。

修改范围为迁移与生成基线、Schools 仓储与出口、两条路由和共用处理器、Audit 既有写入函数出口、共用错误码及三项测试文件。完整文件清单可用 git diff --name-status 15e5eff..052302e 重现。

## 验证

|范围|通过／失败／跳过|观察|
|---|---|---|
|修后核心|1051/0/1|含架构隔离，类型检查另行通过|
|目录维护 PostgreSQL|12/0/0|作者、Founder、越权、重放、软删除、排序、并发最后一个置顶位及审计|
|四接口真实 HTTP|1/0/0|包含 422、403、404、两类 409 及正常读写|
|一次性数据库完整基线|初跑 1/1/0，重跑 2/0/0|首次触发既有学生软删除时间约束，未改代码重跑|
|相邻六个集成文件|32/2/3|历史结构测试的同一子测试及父测试计作两次失败，三项缺独立环境配置|

在 15e5eff 独立工作树实跑同一历史结构测试，也因断言要求 080 之后只有权限加固文件而失败。该起点已含 081–083。

核心组执行 node --conditions=react-server --test --test-concurrency=1，输入为 tests/unit、tests/architecture、tests/contract、tests/migration 的全部 *.test.ts，排除 tests/unit/ui/standard.test.ts 和 case-subpages.test.ts；这两个文件单独以 node --test 执行。另跑 pnpm typecheck、pnpm test:one-role-baseline-postgresql、school-directory-maintenance-postgresql.test.ts、school-notes-dev-http.test.ts，以及 integration 中的 p3-09-supporting-production-repositories、p1-be-01-postgresql、p3-08-postgresql-live、p3-08-core-postgresql-repositories、outbox-audit、school-directory-structure-postgresql 六个测试文件。

## 页面核对

中文与英文均在编辑学校资料时新增并修改备注。模拟请求已写入但回执断开，草稿保留，快捷键重试后只出现一条。修改后显示编辑标记和时间；三条置顶时第四条按钮禁用；删除确认框显示合成备注正文，取消后保留。第二位 L2 能新增，看不到第一位作者条目的维护按钮。L1、L3 均能阅读；已确认备注位于基本资料之后、校址之前。Founder 删除他人备注由真实仓储测试覆盖。

**前端发现**：K6（阅读与书写方式）规定默认显示最近五条。两条置顶且至少五条普通备注时，直接打开可见七条。components/schools/SchoolNotesCard.tsx 第 126 行显示全部置顶再加五条普通备注。另，第 172 行把确认框正文截取至前 200 字，本次实际确认框使用短备注。

截图：[中文置顶](school-advisor-notes/zh-TW-pinned.png)、[英文置顶](school-advisor-notes/en-pinned.png)、[中文删除确认](school-advisor-notes/zh-TW-delete.png)、[英文删除确认](school-advisor-notes/en-delete.png)、[L1 默认列表](school-advisor-notes/l1-1.png)、[L3 默认列表](school-advisor-notes/l3-3.png)。

## 上线边界

新基线在一次性 PostgreSQL 17 安装。现有本地开发库未升级。vercel.json 使用 pnpm build，其 prebuild 会调用两个既有生产 UAT 脚本，脚本清单不含 084。远程是否已配置应用 main 自动部署未能确认。本票未部署。
