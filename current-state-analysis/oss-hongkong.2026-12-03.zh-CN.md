# 香港文件存储与门户核对 · 2026-12-03

status: partial  
owner: backend  
scope: 本地合成环境、阿里云 SDK 离线核对、合并与测试  
changed: 应用工作分支 codex/oss-hongkong-backend，提交 fe6feed。报告与六张截图在 codex/oss-backend-report。

## 合并

| 目标 | 起点 | 固定提交 | 已推送合并提交 |
| --- | --- | --- | --- |
| 文档 main | fedf141 | 0e97562 | 34915a9 |
| 应用 rebuild/schools | 3eac426 | 039c7ff | c4cbaed |

两个候选版本检索了 R2、Cloudflare、apac、亚太。未发现仍要求生产文件放在 R2 或亚太区的现行规定。文件内容与扫描按文档安全控制第 10 节限定在香港。

## 浏览器证据

L2（顾问）使用合成案件打开门户授权页。中英文的重新生成与撤销均先显示家长姓名和操作后果，四次取消发出的写请求分别为 0、0、0、0。截图：[中文重新生成](oss-review/zh0.png)、[中文撤销](oss-review/zh1.png)、[英文重新生成](oss-review/en0.png)、[英文撤销](oss-review/en1.png)。

在真实本地页面拦截结案请求并模拟失败和成功。请求未完成时按钮禁用，失败后显示黄色提示并可重试，重试成功后保持禁用。两次操作共发出两次请求。此处验证前端反馈，没有执行真实结案。截图：[失败](oss-review/close1.png)、[重试成功](oss-review/close2.png)。

## 文件后端

- 阿里云 OSS 签名适配层使用服务端配置，地区限定 cn-hongkong。签发前读取私有访问、默认服务端加密和版本控制设置，上传有效期 600 秒，下载有效期 300 秒并固定对象版本。本地替身已验证签名参数和拒绝条件。实际桶的权限、加密、跨区复制均未验证。
- 新增 081（文件存储区域）向前迁移并重新生成 80 源基线。原有记录保留其原地区。本地传输仓储新写入 local-fake，可显式传入 cn-hongkong。旧列默认值仍为 ap-east-1，因此不能把旧脚本省略字段的写入视为已切换。
- PostgreSQL 扫描领取复用现有扫描记录，按所属组织锁定父文件并跳过正在处理的文件，状态、次数和审计在同一事务推进。生产运行时仍拒绝启动扫描。未验证并发工作进程和进程崩溃恢复，旧 SQS 测试工具与依赖仍存在。
- SDK @alicloud/sas20181203 12.0.1 的 dist/client.js 第 98 行将香港区域映射到上海服务地址。该地址单独不足以判断文件扫描的执行地。CreateOssBucketScanTaskRequest 接受桶和前缀，未见用于指定唯一对象版本的字段。尚缺能证实香港执行及扫描结果绑定准确版本的供应商资料。没有接通扫描，没有把结果未知的文件放行。
- 生产文件传输入口仍关闭。现行试用账号要求实际传输时再次检查身份，见 postgresql-transfer-repository.ts 的 requiresIdentityRecheck 和 consumeCapability。仅把签名地址返回浏览器不能完成这一步。生产路径的上传校验、权限复核、对象回执及扫描完成后的下载尚未端到端接通。
- AGENTS.md 第 6 节已登记阿里云香港例外。真实阿里云、其他非本地数据库与部署均未操作。生产构建有历史 prebuild 迁移逻辑；本次 081 未加入这些脚本。应用 main 合并是否触发实际部署未能确认。

## 测试

| 实际范围 | 通过 | 失败 | 跳过 |
| --- | ---: | ---: | ---: |
| 核心（unit、architecture、contract、migration，两个渲染文件单列） | 1017 | 0 | 1 |
| 两个渲染文件 | 20 | 0 | 0 |
| 一次性 PostgreSQL 基线安装 | 2 | 0 | 0 |
| OSS 签名专项，已计入核心 | 1 | 0 | 0 |
| 匿名文件路由独立重跑，第 1 至第 5 次 | 每次 1 | 每次 0 | 每次 0 |
| 合并前 3eac426 的发布矩阵 | 1 | 1 | 0 |

evidence: pnpm typecheck、pnpm db:baseline:check 均成功。数据库测试命令为 pnpm test:one-role-baseline-postgresql。匿名请求测试为 tests/integration/document-route-auth-dev-http.test.ts，五次都得到预期的未登录拒绝，整组偶发 404 的根因未能确认。发布矩阵为 tests/release/phase3-deterministic-matrix.test.ts。task.02（任务拒绝流转）在合并前就已失败，夹具期待从 assigned 到 rejected，现行任务拒绝后进入 awaiting_reassignment，旧跳转返回 TASK_TRANSITION_NOT_ALLOWED。

not_run: 完整 integration 对照、生产文件上传及下载、云安全中心实际扫描、队列多进程端到端、真实结案。  
risks_or_stop_conditions: 本分支不能作为文件存储已可上线的依据。需要确认香港扫描地域、准确版本的检测凭据并完成生产访问链路的离线验证。
