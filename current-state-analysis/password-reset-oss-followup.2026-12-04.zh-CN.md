# 密码重设与文件扫描续票

status: blocked  
owner: backend  
scope: 第 0 步固定提交合并。

| 目标分支 | 起点 | 固定提交 | 结果 |
| --- | --- | --- | --- |
| 文档 main | 3338f8f | 7e0240f | 3cb0fc3，已推送 |
| 应用 rebuild/schools | 63c7993 | 4f5c50b | 邮件专项测试发生内容冲突，本地合并暂停，远程仍为 63c7993 |

evidence: 已 fetch，核对两个固定提交均在指定来源分支历史内，并分别执行 git merge --no-ff --no-edit。唯一冲突位于 tests/integration/internal-email-postgresql.test.ts 第 412 行。集成分支等待「使用者註冊邀請」标题并点击「編輯資料」，来源提交等待「郵件範本」标题。建议保留新标题检查，并在编辑模板前明确点击编辑入口，再执行原有业务断言。

changed: 文档合并及本报告。两个后端分支保持原样。  
not_run: 第 1 至 5 步及全部测试。通过 0、失败 0、跳过 0，运行总数 0。  
risks_or_stop_conditions: 依据应用 AGENTS.md 第 9 节，合并冲突须停止。需负责人明确授权处理上述测试冲突，才能完成应用合并。
