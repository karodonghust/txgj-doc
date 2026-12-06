# 学校爬虫大模型设置 · 本机交接

status: partial  
owner: backend  
scope: BR-051（学校目录与数据变更）v74、Schools 契约第 9.2 节，ERP 与 school-tracker 配置读取。  
changed: 应用与爬虫各自的 codex/crawler-llm-settings 分支已推送。  
evidence: 真实 PostgreSQL 17、浏览器、HTTP、爬虫 dry-run 和本机假模型服务。  
not_run: 真实大模型、生产环境和部署。  
risks_or_stop_conditions: 审计页资源名称缺中文词条，留给前端核对。生产入口反向代理对内部路径的封锁未验证。

## 合并与功能提交

|仓库|目标|固定提交|已推送的合并提交|
|---|---|---|---|
|文档|main|680c9c7|841513d|
|应用|rebuild/schools|9cbd417|91c8cd7|

应用实现 499fadb；爬虫实现 5adb269。两笔均在功能分支。应用迁移 086（爬虫大模型设置）追加到一次性基线，验证得到 85 个来源、86 个生成文件。本机临时空库实际完成安装。本次未执行生产构建或迁移；应用 main 自动部署及线上构建会否执行迁移均未能确认。

## 联调

|检查|本次观察|
|---|---|
|页面保存与读取|独立空库中的合成 Founder 在「爬蟲 AI 設定」点击确认保存。PUT 及随后 GET 均为 200，阅读态只显示末四位。[设置截图](crawler-llm-settings.2026-12-06/settings.png)|
|权限|前端提交把能力同时授予旧 Admin，本次按 M3（谁能看、谁能改）收紧。合成 Admin 的 GET、PUT、测试连线三个真实请求均为 403。|
|测试连线|直接填回环地址，页面提示无法连接。正向测试使用独立服务进程，在仅用于验收的传输层将合成域名的请求导向回环上的假服务；假服务收到一次符合模型、密钥与路径的请求，页面显示成功。未使用真实模型账号或公网出口。|
|爬虫设置与回退|内部 HTTP 返回 200 和 no-store。新进程 dry-run 显示 ERP 所存的 synthetic-model，关闭测试 ERP 后再启动爬虫显示本地 synthetic-fallback，新增一条不含密钥的警告。模拟 404 和 503 时，并发四次读取只访问一次 ERP。|
|数据库与日志|密钥、版本、审计、幂等均在真实数据库路径核验。空白 Key 保留原值，旧版本被拒绝，重复保存回执一致。扫描 ERP 服务器、假服务及爬虫警告日志，临时模型密钥与专用令牌明文命中均为 0。|
|审计中文|实际显示「學校」「修改」「成功」，资源列原样显示 crawler_llm_settings。复现为保存后打开审计记录，查看该事件；components/audit/AuditWorkspace.tsx 第 93 行使用资源类型查语言词条。本票未改前端。[审计截图](crawler-llm-settings.2026-12-06/audit.png)|

## 测试数字

|范围|通过|失败|跳过|
|---|---:|---:|---:|
|合并后核心|1055|0|1|
|实现后核心|1059|0|1|
|合并后及实现后渲染（每次）|20|0|0|
|目录维护、内部邮件、重设密码 PostgreSQL 集成合跑|15|0|0|
|Python 配置与流式响应测试|16|0|0|

两个版本类型检查均通过。核心含架构、契约、迁移与单元测试；渲染单独使用普通 Node 环境。新增安全检查覆盖邮件和爬虫密文交叉解密失败、内网与元数据拒绝、内部接口错误令牌 401 和未设置令牌 404。数据库组也核验第七次测试请求被限流、非 Founder 被拒绝。额外尝试收集 Python 的 test_timeout_transport.py 时因当前解释器缺 Scrapy 未能收集，不计入 16 个通过项。没有以真实抓取替代 dry-run。

验证命令（应用核心的比较起点为 91c8cd7）：

```sh
node --conditions=react-server --test --test-concurrency=1 $(rg --files tests/{architecture,contract,migration,unit} | rg '\.test\.ts$' | rg -v '^tests/unit/ui/(case-subpages|standard)\.test\.ts$' |sort)
node --test tests/unit/ui/{case-subpages,standard}.test.ts
pnpm typecheck
node --conditions=react-server --test --test-concurrency=1 tests/integration/{school-directory-maintenance-postgresql,internal-email-postgresql,password-reset-postgresql}.test.ts
node scripts/db/generate-one-role-baseline.ts --check
python -m pytest -q tools/test_erp_llm_config.py tools/test_llm_stream_completion.py
```
