# 学生页入口、登出、邮件专项与门户刷新核对

status: partial  
owner: backend  
scope: 本地合成环境。独立 QA 只读核查门户授权与审计。  
changed: 应用集成分支合并固定提交 c51b69c 得 5a8aa11，文档 main 合并 72c7842 得 bf5b67c。均先 fetch、验证来源历史，再执行带合并提交的合并并推送。后端分支 codex/portal-refresh-audit 提交 7acb73b，测试分支 codex/internal-email-heading-tests 续提交 d726b63。前端 dbefd5e 只在临时工作树核对，临时合并号 207b3e7。  
evidence: 真实本机数据库、独立 Chrome、一次性 PostgreSQL 测试，见下。  
not_run: 邮件专项完整链路及后两个标题、远程环境、负责人 Founder 账号、面试支援提交。  
risks_or_stop_conditions: 邮件专项仍受邀请有效期约束阻塞。历史 403 缺少可唯一归因的请求证据。

## 学生与登出

L1 在中文和英文学生名单各看到三个入口，两种语言都实际从页面进入推荐来源和待删除审查。L3 打开学生地址显示访问限制，三个链接均不存在。L1 从学生页登出，L3 从其可用的今日工作页登出，再打开 /today 均回到 /login。1440×900、390×844 两种尺寸均无页面横向滚动。L1 实测顶栏可见控件的边界没有重叠。未使用负责人账号。代码位置为 app/(erp)/students/page.tsx:28、65 和 components/layout/TopBar.tsx:56。

[截图目录](logout-portal-review/) 共 18 张。以 l1 或 l3、语言、宽度命名的 16 张分别为学生页和退出后再次访问的结果。最后两张是修复后的[英文进度](logout-portal-review/portal-en.png)和[中文进度](logout-portal-review/portal-zh-TW.png)。

前端临时合并的核心测试总数净减四项。疑似重复旧组件相关用例净减五项，新增顶栏登出测试一项。实际结果与票中参考总数相差一项，两版核心均无失败。

## 门户

BR-060（Guardian Portal 核心边界）要求每次请求核实授权和会话。已核实刷新 503 源于同一会话的每次读取都为发件箱写入同一个投递编号。本机 PostgreSQL 在上票读取时段记录 audit_outbox_idempotency_key 唯一约束冲突。该约束见迁移 007 的第 268 行；失败时读取事务回滚。

后端只改 modules/external-portal/infrastructure/postgresql-repository.ts 的读取审计。根据已加锁并自增的会话版本区分每次读取及其审计、投递。tests/integration/portal-guardian-label-assertions.ts 用同一会话和相同请求标识执行两次仓储读取，校验进度内容一致且留下两个审计和两个投递编号。一次性真实 PostgreSQL 验证通过。未改签发、授权、失效或门户数据白名单。

修后国际类 L2 主顾问通过正常页面为另一宗合成案件的家长建立查看人、签发密钥。在独立家长浏览器中打开进度页并重新载入，两种语言刷新均返回 200。另一次尝试重新生成前票已有密钥时返回 503，本机记录 portal_sessions_timestamps_check 冲突；与刷新故障是两条不同操作，本票未处理重新生成。

历史 403 仍无法断定是否为预期授权拒绝。服务要求有相应能力、为当前主顾问、试用分类允许且关系有效。内部变更入口另外校验浏览器来源；两种情况都可能返回相同的拒绝。见 modules/external-portal/application/service.ts:337、modules/external-portal/infrastructure/postgresql-repository.ts:75 和 app/api/v1/cases/[caseId]/portal-grants/handler.ts:175。已实证合资格 L2 可以完成签发，旧请求没有留存拒绝分支。

## 邮件专项

仅改 tests/integration/internal-email-postgresql.test.ts。重新登录后进入个人资料页核实保存的完整昵称；管理菜单先展开；重发邀请和轮换邮件密钥按现行确认框操作；设置、模板先进入编辑，密钥区先展开。原有回执、角色与字段值断言保留。

专项用自带的一次性数据库和测试身份。一次运行实际越过登出、重新登录，随后在旧侧栏昵称定位处超时。进一步修改后多次实跑在创建邀请时提前失败，捕获到 PostgreSQL 23514、identity_invites_lifecycle_check。迁移 055 第 55 行限制过期时间不得超过数据库更新时间加 72 小时；服务在应用进程中取当前时间加有效期。诊断时仅让测试内的服务用数据库测得的时间，夹具通过，但实际 HTTP 邀请仍返回 503，断言期望 200。两端时钟差是可能原因，未证实全部失败都由此引起。该诊断时钟未提交。最终测试文件单独运行 1 总、0 通过、1 失败，未放宽 200 断言。身份与权限和 Resend 两个标题未走到；本分支仍待验收。

## 检查与失败名称

|版本|核心 总／过／败／跳|渲染|类型检查|
|---|---|---|---|
|5a8aa11 集成版|1013／1012／0／1|20／20|通过|
|207b3e7 前端临时合并版|1009／1008／0／1|20／20|通过|
|7acb73b 后端|1013／1012／0／1|20／20|通过|

核心命令用 node --conditions=react-server --test --test-concurrency=1 运行排序后的 tests/unit、architecture、contract、migration 全部 *.test.ts，排除 tests/unit/ui/standard.test.ts、tests/unit/ui/case-subpages.test.ts；这两份以普通 node --test 单跑。类型命令为 pnpm typecheck。专项为 node --conditions=react-server --test tests/integration/internal-email-postgresql.test.ts。单独 one-role-baseline-postgresql.test.ts 为 2/2。

后端在应用主目录用上票同一份本机 integration 文件清单串行执行，284 总、271 通过、4 失败、9 跳过。以下四项与已有失败名称一致，其中两个文件产生相同名称：

- case-create-dev-http.test.ts 的 CASE-01 works through PostgreSQL 17 and the real local Next Dev HTTP API。
- crm-05-deletion-probe-dev-http.test.ts 与 crm-student-create-dev-http.test.ts 的 CRM-01 through CRM-06 work through PostgreSQL 17 and the real local Next Dev HTTP API。
- doc-02-document-upload-scan-download-dev-http.test.ts 的 DOC-02 uploads, scans, recovers and downloads through real local HTTP dependencies。

ESLint 检查前端改动的存续 TS/TSX 文件发现 tests/architecture/module-boundaries.test.ts:290 的旧错误，git blame 定位 3dbea753。后端两文件在基线与修后均为 4 个显式 any 错误及 5 个未使用警告，邮件测试文件无错误。业务验收未用 Founder，专项保留其自带的合成身份。
