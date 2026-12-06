# 生产模式业务核验 · 2026-12-06

status: partial  
owner: backend  
scope: 本机 PostgreSQL 17、新建空库、合成身份、生产构建和真实 HTTP。  
changed: 应用分支 codex/production-business-runtime，提交 2a3ff4d。  
evidence: 指定业务链路在本机生产模式中实际运行，结果见下表。  
not_run: 真实云端、正式部署、真实邮件和文件内容传输。  
risks_or_stop_conditions: 相邻集成组仍有四项失败，生产存储配置缺失会影响登录。

## 合并与回归

|仓库与目标|固定提交|合并提交|核心 通过／失败／跳过|渲染 通过／失败／跳过|类型检查|
|---|---|---|---|---|---|
|文档 main|9b5c7f6|576159b|1051／0／1|20／0／0|通过（应用工作区）|
|应用 rebuild/schools|6610435|20ecfe1|1051／0／1|20／0／0|通过|
|应用 rebuild/schools|ee168e6|b074716|1051／0／1|20／0／0|通过|

三次均在验证后推送。学校目录结构 PostgreSQL 专项在 20ecfe1 得到 15／0／0。

## 本地生产构建与 HTTP 实测

在隔离的 PostgreSQL 17 空库安装基线、建立临时合成 Founder 和业务账号，以 production-aws 配 internal-email 执行 next build --webpack、next start，通过回环地址发请求。禁止出站访问。Founder 只属于本票临时库。构建保留 OSS 扫描适配器动态加载警告，Next 启动也提示 standalone 产物应使用 server.js。

|动作|实际结果|
|---|---|
|内部邮箱登录、本人身份、今日工作|303 到 /today，后两项均 200|
|成员名单、审计记录|均 200|
|建学生及主要监护人|201，同时返回学生、监护人及关系|
|建立案件、读取评估、主顾问保存评估|均 200|
|建立任务并指派给 L3|201|
|登记案件文件元资料|201|
|建立学校、读取目录、写顾问备注|均 200|
|查询家长选项、主顾问建立查看人、签发密钥、家长登录|200、201、201、201|
|上传、下载|未能核实存储桶策略，两个签名接口均为 503 SERVICE_UNAVAILABLE|
|扫描|缺扫描配置时后台程序报 DOCUMENT_SCANNER_CONFIGURATION_INVALID；离线调用扫描适配器返回 failed，对云扫描服务的提交次数为 0|
|计费页面及概览接口|均 404，实测业务没有调用仅接受 RDS 的计费适配器|

首次试跑完全缺少生产传输模式配置，登录页返回 **500**。补齐生产模式配置并使用占位凭据、保持 OSS 不可达后，上表业务才能运行。生产配置必填检查保留。运行中的存储桶检查失败只关闭文件传输，后台继续重试。扫描结论来自后台入口与适配器，文件登记成功不代表文件已通过扫描。

## 运行时与安装器

21 个运行时入口在生产邮箱认证下走既有组织范围数据库执行器，其他生产认证组合在使用缓存前拒绝。覆盖案件、申请目标、案件流转、候选家长、学生及监护人、文件版本及工作区、门户、成员、今日工作、学校选项与任务。启动实测还发现门户路由导出了 Next 不接受的辅助函数，已抽到同目录 operations.ts，三个路由共享。完整文件清单可用 git show --name-only 2a3ff4d 查看。

按 production-aws 字面值及其他环境分支复查，旧外包任务接口的 contractor-workspace-runtime 和协作者授权／撤销的 access/infrastructure/runtime 仍会拒绝；通知投递与定时任务依赖本地合成配置。另见旧案件运行时、文件上传及策略、案件结果与重建运行时，未找到现行业务路由调用这些旧入口。合成扫描器拒绝生产模式符合其用途。上述旁支未在本票开放。计费适配器未改。

一次性基线安装器接受本机 localhost、127.0.0.1 或 compose 服务名 postgres，仍要求 tianxing 库、tianxing_app 账号和 5432 端口；原香港 RDS 限制及 TLS 检查保留。以本机独立容器和进程内地址映射实跑 postgres 服务名，得到 84 个来源、85 份生成文件、634 个对象，所有者及强制行级安全检查通过。IPv6 字面地址试验在连接前报 ENOTFOUND，本次未纳入该写法。未新增迁移。应用 main 自动部署配置在真实平台的状态未能确认；本次直接执行 Next 构建，未执行 package.json 的 prebuild 或非本地迁移。

## 测试结果

以 b074716 为应用实现起点。最终代码核心 1051／0／1、渲染 20／0／0、类型检查通过；生产运行时及安装器专项合计 50／0／0。一轮核心执行继承生产环境变量，本地演示数据环境用例失败，清除该环境后原代码重跑通过。核心、渲染与类型检查命令如下。

```sh
node --conditions=react-server --test --test-concurrency=1 $(rg --files tests/{architecture,contract,migration,unit} | rg '\.test\.ts$' | rg -v '^tests/unit/ui/(case-subpages|standard)\.test\.ts$' |sort)
node --test tests/unit/ui/{case-subpages,standard}.test.ts
pnpm typecheck
```

相邻 integration 共 118 项，105 通过、4 失败、9 跳过。四项分别为案件建立 HTTP（预期 200 得 403）、学生及监护人 HTTP（Founder 搜索的拒绝断言收到 200）、文件传输 HTTP（运行前缺本地依赖镜像）、案件任务浏览器（停在任务列表至详情步骤）。这组未在起点执行同范围对照，无法判定新增失败数。未下载镜像或放宽断言。

## 后续生产运维方案（仅设计）

1. **086 起的增量迁移**。为已装库增加独立发布命令，从已安装基线标记和审核过的历史摘要建立起点。记录每次迁移的编号、摘要、结果；事务和数据库互斥锁保证同一时刻只有一个执行者。摘要不符立即中止。先从备份恢复到隔离库演练升级、回滚与业务验证，再由获授权的部署账号在维护窗口执行。涉及删列等操作应分版本过渡，不能靠再次安装空库基线升级。
2. **扫描后台程序**。在同一版本源码中增加独立镜像构建目标，编译 workers/document-worker.ts 并打包 PostgreSQL、OSS、扫描 SDK 与动态加载所需文件。单独启动后台容器，注入服务端配置，验证领取、续租、重试、退出和健康状态。Next standalone 镜像本身不提供此入口。先在断外网环境验证实际产物。
3. **学生软删除时间约束**。本次一次性 PostgreSQL 专项首轮 1 通过、1 失败，随后相邻组中的基线测试通过。失败在基线安装后的测试数据写入。tests/integration/trial-document-transfer-assertions.ts:101 在同一 UPDATE 的多个赋值中分别调用 clock_timestamp()，得到的更新时间可能早于删除时间，违反迁移 039 的时间顺序约束。产品路径 modules/crm/infrastructure/postgresql-deletion-review-repository.ts:661 对这些列统一使用同一时间表达式。此次复现指向夹具；建议夹具只取一次时间，保留数据库约束。本票只报告原因。
