# 2026-12-10 上线准备清单

更新：2026-12-04。依据：[总体架构 §9.1 生产托管](../00-overall-architecture.zh-CN.md)、[安全控制 §10](../40-permissions-security/20-security-controls.zh-CN.md#10-香港数据边界与运行模式)、[Identity 契约 §6.1](../10-module-contracts/10-identity.zh-CN.md)。本清单只列准备事项，不授权任何部署；部署另开票。

## 1. 项目负责人需要开通的资源

| # | 资源 | 要求 | 备注 |
| --- | --- | --- | --- |
| 1 | 阿里云香港云服务器（ECS） | 建议 2 核 4GB、40GB 以上云盘，Ubuntu 24.04 LTS。安全组只开放 80、443，SSH 只允许你的固定 IP | 运行应用、后台扫描程序和 Docker PostgreSQL 17。2GB 内存同时跑数据库和应用会很紧 |
| 2 | OSS 存储桶 | 地域选中国香港；读写权限选「私有」；开启服务器端加密；开启版本控制 | 系统启动时会检查这三项，不符合就拒绝上传和下载 |
| 3 | RAM 子账号 A（文件存储） | 只授权这个存储桶：上传、读取、读取指定版本，以及读取存储桶的权限、加密和版本设置 | 生成的 AccessKey 只放在服务器配置里 |
| 4 | RAM 子账号 B（病毒扫描） | 只授权云安全中心的文件检测：创建检测、读取检测结果 | 和子账号 A 分开 |
| 5 | 云安全中心 | 开通 OSS 文件检测，确认收费方式 | 扫描地点可能在上海，需和客户沟通（安全控制 §10） |
| 6 | 域名 | 例如 `erp.公司域名`，A 记录指向服务器公网 IP | 服务器在香港，不需要 ICP 备案。HTTPS 证书由服务器自动申请 |
| 7 | Resend 账号 | 验证发信域名（在 DNS 添加 Resend 提供的 SPF、DKIM 记录），生成 API Key | API Key 上线后在「管理 → 郵件設定」页填写，不放进服务器配置 |
| 8 | 第一个 Founder 账号的邮箱 | 你本人使用的公司邮箱 | 上线后由部署人员发出第一封邀请 |

## 2. 服务器上生成的密钥

以下密钥都在服务器上用随机数生成，**不经过聊天、邮件或代码仓库**，生成后另行离线备份。丢失其中的邮件加密密钥，就需要重新填写 Resend API Key。

| 配置项 | 用途 |
| --- | --- |
| `SESSION_ENCRYPTION_KEY` | 登录会话和文件传输凭证加密（至少 32 字符） |
| `EMAIL_SETTINGS_MASTER_KEY`、`EMAIL_SETTINGS_MASTER_KEY_VERSION` | 加密保存 Resend API Key |
| `IDENTITY_ACTIVATION_COOKIE_KEY` | 邀请激活 |
| `PORTAL_SECRET_PEPPER` | 家长门户访问码 |
| `PASSWORD_RESET_HMAC_KEY` | 忘记密码的限流记录（至少 32 字节） |
| `TIANXING_DUPLICATE_WARNING_SECRET` | 重复学生提示 |
| 数据库密码 | Docker PostgreSQL 的应用账号 `tianxing_app` |

## 3. 其他服务器配置

| 配置项 | 生产取值 |
| --- | --- |
| `APP_ENV` | `production` |
| `APP_RUNTIME_MODE` | `production-aws`（名称沿用旧方案，实际指本机生产模式） |
| `AUTH_MODE` | `internal-email` |
| `APP_BASE_URL` | `https://` 加上第 1 节的域名 |
| `DATABASE_URL` | 本机 PostgreSQL，用户 `tianxing_app` |
| `DOCUMENT_TRANSPORT_MODE` | `production-oss` |
| `OSS_REGION`、`OSS_BUCKET`、`OSS_ACCESS_KEY_ID`、`OSS_ACCESS_KEY_SECRET` | `cn-hongkong`、存储桶名、子账号 A 的密钥 |
| `SAS_ACCESS_KEY_ID`、`SAS_ACCESS_KEY_SECRET` | 子账号 B 的密钥 |
| `EMAIL_TRANSPORT` | `resend` |
| `DOCUMENT_ORGANIZATION_ID`、`DOCUMENT_WORKER_CONTEXT_ID` | 部署时按数据库中的组织生成 |
| `PASSWORD_RESET_TRUST_PROXY` | 只有在前置反向代理会覆盖 `X-Real-IP`、且应用端口不对外开放时才设为 `1` |

## 4. 仍需完成的技术项

| 项目 | 负责 | 状态 |
| --- | --- | --- |
| 部署脚本：Docker Compose（应用、后台程序、PostgreSQL、反向代理）与操作手册 | Codex | 等服务器开通后开票 |
| 数据库每日备份到 OSS 香港，以及一次恢复演练 | Codex | 同上 |
| 第一个 Founder 账号的创建步骤 | Codex | 同上 |
| 学校目录数据导入生产库 | Codex | 同上；需确认使用哪一批已验证快照 |
| 上线冒烟测试：登录、忘记密码、建学生、建案件、上传、扫描、下载、家长门户 | Codex 实测，Claude 写清单 | 部署后 |
| 现有学生、案件等业务数据导入 | — | 2026-12-04 项目负责人决定上线不导入，生产库从空开始（学校目录除外） |
| 两步验证 | — | 上线后 |
| 重设邮件的持久投递 | — | 设计中；现状是进程中断时邮件可能丢失，用户可以重新申请 |

## 5. 建议时间表

| 日期 | 事项 |
| --- | --- |
| 12-05 | 第 1 节资源全部开通；域名解析生效；Resend 发信域名验证完成 |
| 12-06 至 12-07 | 部署到服务器，导入学校数据，创建 Founder 账号 |
| 12-08 | 冒烟测试，修复问题 |
| 12-09 | 客户试用确认 |
| 12-10 | 上线 |

第 1 节任何一项在 12-06 前未就绪，上线日需要顺延或缩小范围（例如先不开放文件上传）。
