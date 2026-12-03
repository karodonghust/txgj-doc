# 文件内容的亚太区存储与扫描排队设计

status: partial  
owner: backend  
scope: 设计评审。负责人指定的 6bb865b 只放宽文件内容的存储位置。  
changed: 设计说明。  
evidence: 固定提交中的安全控制第 10 节与以下条文逐项对照。  
not_run: 适配器实现、队列迁移、云账号访问、真实对象上传及生产配置验证。  
risks_or_stop_conditions: 按本票第 0 步保留文档合并，待现行生产模式条文统一后放行实现。

## 需要统一的原文

|固定版本中的位置|现行要求|冲突范围|
|---|---|---|
|system-design/10-module-contracts/110-shared-entry-adapters.zh-CN.md:302|批准的香港 AWS/Cognito/RDS/S3/Queue adapter|将生产对象存储限定为香港 AWS S3|
|system-design/30-business-flows/70-shared-entry-adapters.zh-CN.md:192|生产部署采用同一组香港适配器|同一限制仍存在于业务流程|
|system-design/40-permissions-security/20-security-controls.zh-CN.md:154|生产模式只允许批准的香港生产适配器|模式表没有引用本节上方的亚太区文件例外|
|应用 AGENTS.md 第 6 节|生产只允许生产 AWS 适配器|实施时需要明确文件存储例外|

发布准备中仍使用的 Queue 一词不能据此解读为所有其他业务队列都要退出。例外只涉及文件内容及文档点明的文件内容备份，数据库、文件元资料、审计、日志、扫描临时副本仍受香港边界约束。

## 存储与授权

建议以现有 S3 客户端接入私有 R2 bucket。生产启动校验服务器专用的 R2_ENDPOINT、R2_BUCKET、R2_ACCESS_KEY_ID、R2_SECRET_ACCESS_KEY，使用 region=auto。逐项缺失即拒绝启动；禁止自动采用开发凭据或本地存储。端点限定为已批准的 HTTPS 服务端配置；APAC 是 bucket 的位置提示，不能由 region=auto 证明。对象 key 沿用不含个人资料的内部不透明标识。现有文件授权、版本范围和短时签名流程先完成资源检查，才允许上传或下载。待扫描文件留在隔离区；通过扫描并成功记录相应事件后才进入可下载范围。服务器凭据、签名地址和文件内容不进入日志或审计。可参考 modules/documents/infrastructure/local-object-store.ts 的客户端与签名用法。

## 扫描队列与恢复

建议上传完成与写入唯一文件版本扫描任务共用数据库事务。worker 在短事务内用 SKIP LOCKED 领取到期任务、记录租约和领取标识，然后在事务外读取隔离对象并扫描。续租或回写只接受当前领取标识与匹配的文件版本。worker 中途退出后，租约到期可重新领取；过期执行者不得覆盖后来结果。保存扫描结果、版本状态、审计与后续事件须有一致的提交边界。保留现有重试和死信判定，只在一处累计尝试次数；队列中不存凭据、姓名或文件内容。当前 worker 入口及现有重试逻辑分别见 workers/document-worker.ts:52、modules/documents/infrastructure/postgresql-scan-repository.ts:515。

后续本地验收应覆盖缺配置拒绝启动、签名有效期、越权下载拒绝、未扫描与感染文件隔离、两 worker 并发领取、超时重领、旧 worker 晚到、重复投递及死信审计。适配器用本地兼容服务或 fake，队列用一次性 PostgreSQL。云端私有性、位置提示及地区边界需另行授权后取得运行证据。
