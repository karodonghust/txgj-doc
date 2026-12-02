# 登录、启用与家长门户双语核对

status: partial  
owner: qa  
scope: 固定提交合并、两笔界面提交只读验收及内部邮件测试标题定位。  
changed: 应用分支 codex/internal-email-heading-tests 的 ba55679 仅替换三个定位器。  
evidence: 应用 rebuild/schools 合并 3fefec3 得 4f093c3，文档 main 合并 2bd70a6 得 5231eae。fetch 后均验证来源祖先关系，合并无冲突，已推送。7383021、100b8b2 在临时工作树合成为 2ed2f86。  
not_run: 门户进度页、L1 审查决定确认框与取消、面试支援提交、非本地环境。  
risks_or_stop_conditions: 本机授权和删除申请未成功；专项测试在标题检查之前即失败。

## 浏览器

登录页、带 authentication_failed 参数的登录页和门户密钥输入页各有中英文、桌面及手机截图。无效启用链接页与推荐来源详情各有中英文桌面截图。通过浏览器存储设定语言并重新载入。[16 张 PNG](login-portal-review/)

L2 国际账号进入其合成案件的访问权页，授权列表读取 200，选定家长后创建查看人的 POST 返回 403。未取得密钥，进度页未验收。L1 通过推荐来源页面建立「合成推薦來源1202」，接口返回 201；重新打开该来源的独立详情路由，两种语言均显示来源名称。

L2 通过学生页申请待删除审查。已有案件的合成学生提交返回 409。随后建立独立的「合成刪除審查1202」学生与家长，页面提交申请返回 404。L1 读取审查队列成功，但没有可打开的对应决定框。没有批准或驳回操作。以上为合成业务流程实测，拒绝的底层原因未能确认。

## 检查与测试修正

| 检查 | 合并后 4f093c3 | 临时组合 2ed2f86 |
|---|---|---|
| 核心，总／通过／失败／跳过 | 1013／1012／0／1 | 1013／1012／0／1 |
| 渲染 | 20／20 通过 | 20／20 通过 |
| 类型检查 | 通过 | 通过 |

核心和渲染采用前票同组命令，改动的 TS/TSX 运行 eslint 无输出。核心与渲染均无新增失败名称。

internal-email-postgresql.test.ts 属于 package.json 的 test:internal-email 专项，需 Docker PostgreSQL、独立 Next 服务和 Chrome，不在此前不含浏览器的常规 integration 清单内。第 213、237、391 行原先限定 h2.page-title，现行页头为 h1。仅这三处改为 getByRole('heading') 加精确名称和 level: 1。单独执行 node --conditions=react-server --test tests/integration/internal-email-postgresql.test.ts，改前和改后各 1 项均失败。第 284 行对登录跳转位置直接调用 new URL 时抛出 ERR_INVALID_URL，尚未到浏览器断言。因此标题选择器确已过时，但本次首个失败与这三处无关，修后定位器亦未在此流程中执行。
