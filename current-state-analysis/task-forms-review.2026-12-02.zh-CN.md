# 自动任务表单核对与旧建案选项退出

status: partial  
owner: backend  
scope: 本地合成环境、Claude 分支只读核对、旧建案选项接口及测试夹具。  
changed: 应用集成分支合并 92eb2d2 得 4b60f23，文档 main 合并 e1c92ee 得 ee30f5f，均已推送。后端分支 codex/case-options-and-test-fixtures 提交 dfbd641。  
evidence: Claude 分支 d9a5168 与 4b60f23 在临时工作树合成 5f104cd。L1、L2 国际、L3 登录并查看任务，L2 接受既有合成申请提交任务，展开完成记录。旧协作人员地址返回 404，新建案件页返回 200。中英文各拍桌面 1440×900 和手机 390×844，见[截图目录](task-forms-review.2026-12-02/)。  
not_run: 三个账号的任务列表均未见面试支援任务，缺少面试留空、填写完成的实际结果与截图。未实跑文件上传、检查与下载，未验证新建案件最终提交。未用 Founder 浏览器。  
risks_or_stop_conditions: Claude 分支尚缺上述真实业务验证；本票各新分支未合并。

## 后端与测试

合并版全仓搜索旧案件选项路径，只剩测试。现行新建案件取 intake-options。集成分支上旧的无人使用表单和客户端仍在，须与 Claude 的删除配合。后端删除旧路由、服务方法、仓储查询及其专属类型。协作人员任务读取接口仍有集成和发布测试调用，合并版中未发现前端调用。

DOC-01（案件文件元资料）的应用账号无权在 public 建立测试函数，容器初始化也将 postgres 设为不可登录。改用一次性库表所有者建立只针对故障样本名的检查约束，触发真实插入失败并核对 HTTP 503、无私密回显和计数零变化，随后移除约束。整项原失败转为通过。

CASE-01（案件建立 HTTP 流程）改读现行 intake-options，验证顾问可读、顾问搜索以及历史账号拒绝。通过选项检查后，原用例走到第 423 行，历史 Founder 建案预期成功，实际 403，仍失败。当前 intake-service.ts 的 authorizeAdvisor 对无试用上下文的历史账号要求 Advisor。保留成功断言和失败证据，不能据此声称新建案件已经通过。

## 测试改写清单

| 文件 | 改写及依据 |
|---|---|
| test-database-runtime-boundary.test.ts、p2-be-03-request-access-routes.test.ts | 失效路由从运行时和请求授权检查清单移除 |
| case-01-dev-browser.test.ts | 两个打开建案表单的辅助函数等待现行选项路径 |
| case-create-dev-http.test.ts | 现行接口直接返回学生、顾问及来源；改按该结构验证 |
| case-workspace-service.test.ts | 移除已退役方法的假仓储实现 |
| postgresql-case-flow-contract.test.ts | 保留现行列表及详情的权限锁断言，删除专属旧选项的循环项 |
| doc-01-case-document-dev-http.test.ts | 更换故障注入方法，保留回滚和拒绝断言 |
| trial-member-browser-assertions.ts | 浏览器实测默认下拉框不可见，先在所属卡片点「編輯資料」。原业务断言保留。完整可选浏览器辅助脚本未执行 |

后端删除测试用例 0 项。Claude 移除旧表单的同步防重复提交及无障碍控件两个用例，原因是对应表单整体退役，另调整案件选项读取与旧协作人员页断言。

## 实跑对照

命令沿用上一份报告第五节，integration 在应用主工作目录执行。按总数／通过／失败／跳过记录。

| 组 | 4b60f23 | Claude 本地合并 | 后端 |
|---|---|---|---|
| 核心 | 1009/1008/0/1 | 1010/1009/0/1 | 1009/1008/0/1 |
| 渲染 | 19/19/0/0 | 20/20/0/0 | 19/19/0/0 |
| integration | 284/270/5/9 | not_run | 284/271/4/9 |
| 类型检查 | 通过 | 通过 | 通过 |
| development 构建 | 本轮起点未重跑 | not_run | 通过 |

Claude 变更的 TS/TSX 运行 eslint，standard.test.ts:146 既有 react/no-children-prop 错误，f3-client.ts:3 未使用参数警告。集成测试无新增失败名称。仍失败的是 CASE-01、两处 CRM 建学生 HTTP 包装测试、DOC-02（文件上传扫描与下载）的服务前置检查。未下载镜像。
