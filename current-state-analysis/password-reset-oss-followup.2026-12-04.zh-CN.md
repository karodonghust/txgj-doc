# 密码重设与文件扫描续票

status: partial  
owner: backend  
scope: 两个后端修正分支、本地浏览器与一次性 PostgreSQL。独立 QA 只读核对重派规则。

| 目标 | 起点 | 来源 | 已推送合并提交 |
| --- | --- | --- | --- |
| 文档 main | 3338f8f | 7e0240f | 3cb0fc3 |
| 应用 rebuild/schools | 63c7993 | 4f5c50b | f9a612a |

## 邮件专项与数据库日志

合并现场与 63c7993 各执行一次 node --conditions=react-server --test tests/integration/internal-email-postgresql.test.ts。两次都通过邀请浏览器操作、邀请并发和员工邀请三段检查，随后 pg 客户端抛出 Connection terminated unexpectedly。两次均为 0 通过、1 失败、0 跳过。该现象在合并前复现。新页头定位、点击编辑以及后续模板保存断言位于三段完成标记之前，未出现元素定位失败。

两次开跑前 docker ps 都显示常驻 tianxing-local-postgres-1 健康、连续运行 33 小时，重启计数均为 0；结束时仍为 0。专项另起一次性 PostgreSQL，其启动时重启计数也是 0。两次均在自动清理前持续收集它的日志，并核对最后 50 行。两组尾部均有六条拒绝，涉及 Founder 权限、约束与邀请记录不可变检查。常驻库两份尾部各有 28 行涉及 checkpoint，一条检查约束错误。上述日志没有确认谁关闭了客户端连接。按负责人指定的对照结果提交合并。

## 前端核对

- 本地 Chrome 以模拟模板读取和保存核对三个页签。保存中点击另一页签仍停留在当前模板；缺失模板显示尚未开放的英文提示，英文预览保留中文邮件固定文字。使用真实页面组件和模拟响应。
- 主动触发合成服务器错误后，页面主体显示「頁面出錯了」、重试按钮和错误编号，未显示原始异常。L3 在 404 页点击返回首页后，实际落在 /today，预期为 /tasks。app/not-found.tsx 的链接指向根路径，app/page.tsx 按 today.read 选择目的地。该项未通过。
- L1 合成账号从学生详情失去会话并重新登录后回到同一学生；在本标签页模拟保存时间超过 30 分钟，重新登录后到默认首页。
- 同标签页访问两种可重试错误后均能重填密码。无效链接与成功提示之后再访问重设页，均清除了旧凭证。

## changed

密码分支 codex/password-reset-backend 在 d17db1b 增加短横线路径映射、两入口表单类型与 8 KB 上限、服务器专用 PASSWORD_RESET_HMAC_KEY（至少 32 字节）及带密钥的摘要。请求通过 Next after 在响应之后处理，客户端无需等待邮件或查询账号。后台任务尚无持久投递保证。契约测试核对请求返回时尚未发送、两种短横线路径到模板类型的映射。模拟路由和映射测试均不构成管理员真实邮箱投递验收。

文件分支 codex/oss-hongkong-backend 为 a143f1f。扫描轮询逐步延长，最大等待五分钟；十分钟超期后回收运行记录，重新领取计次，第一次与第二次失败分别等待一分钟、五分钟。静态配置不合法仍拒绝启动；运行期数据库等故障只记录固定错误码并按 5 至 60 秒退避。生产存储桶访问控制、加密及版本状态启动时检查，此后每小时复查；下载强制附件及 nosniff。扫描密钥独立配置，两个签名有效期使用共用常量。以真实 PostgreSQL 和前移的测试时钟核对五分钟不回收、超时可再次领取且计为第二次。未连接云账户。

临时集成 codex/password-reset-oss-integration 为 2a84b31。迁移按 081、082、083 排序，逐一核对源 SQL 摘要，清除重复旧序号的生成副本并重建。82 份源迁移、83 份生成文件校验通过，合并基线在一次性 PostgreSQL 安装验证通过。两个后端分支均待审，未合入 rebuild/schools。

BR-037（任务状态机）见 business-requirements/40-tasks.zh-CN.md 第 37 行，现行重派是从等待重派回到已指派，由新人重新接受。bb1f6f6 只修正 task.04（重新指派）的过时夹具。矩阵随后在 task.05 遇到旧 reassigned 期待值。

## evidence

| 实跑 | 通过 | 失败 | 跳过 |
| --- | ---: | ---: | ---: |
| 前端合并现场核心 | 1035 | 0 | 1 |
| 最终临时集成核心 | 1046 | 0 | 1 |
| 最终临时集成渲染 | 20 | 0 | 0 |
| 前端定向 | 13 | 0 | 0 |
| 密码申请及模板路径契约 | 2 | 0 | 0 |
| 密码 PostgreSQL 与激活表单 | 3 | 0 | 0 |
| 扫描、签名及后台重试专项 | 9 | 0 | 0 |
| 完整基线 PostgreSQL（含超时任务恢复） | 2 | 0 | 0 |
| 发布矩阵 | 1 | 1 | 0 |

核心依次运行 tests/unit、architecture、contract、migration 下所有测试，使用 node --conditions=react-server --test --test-concurrency=1，排除两份客户端渲染测试；后者单用 node --test。临时集成 pnpm typecheck 与 pnpm db:baseline:check 通过。

not_run: 真实阿里云、真实邮件投递、生产部署、全套 integration、首次上线和生产代理配置。  
risks_or_stop_conditions: 邮件专项断连的底层原因尚未定位，L3 返回目的地需前端复核。生产自动部署与远程迁移结果未能确认，本票只验证本地基线。
