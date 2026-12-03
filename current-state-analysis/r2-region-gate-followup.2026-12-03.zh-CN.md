# 固定提交合并前的文件区域复查

status: blocked  
owner: qa  
scope: 应用 4e5694a、文档 bce9f2a 的版本化 Markdown。  
changed: 新增本报告。  
evidence: 两仓库 fetch 后，在拟合入的树中以 git grep 忽略大小写搜索 ap-east-1、香港、HK，再读取命中位置所在章节与文件开头。  
not_run: 第 1–3 步。无浏览器截图或测试运行记录。  
risks_or_stop_conditions: 文件上传计划仍固定本地文件对象区域，与票据明确要求的本地 fake 区域直接冲突。

## 仍需处理的文字

- 应用 docs/implementation/DOC-02_DOCUMENT_UPLOAD_SCAN_DOWNLOAD_PLAN.md:96，文件上传、扫描与下载计划第 3 节 Frozen Local Policy 中写明 “Object region | ap-east-1”。该项直接指定对象区域。第 3–9 行的说明日期为 2026-08-26，只交代运行方式与历史执行步骤；文首没有本票指定的 2026-12-03 R2 例外。这一行单独触发停止条件。
- 另见应用 docs/implementation/P3-18_EMPTY_BASELINE_RESTORE_PLAN.md:10。空基线恢复记录把恢复目标写成 “isolated/private ap-east-1 targets”，同一行同时列出数据库和文件恢复指标；第 7 行亦将两种恢复目标都纳入范围。它没有分别写出文件对象的恢复位置。该项按涉及恢复的歧义列出，未作为独立停止依据。

应用此前指出的文件版本、导出与威胁模型条文已按本票的例外口径复查。文档仓库现行系统设计中，发布与运维要求已区分文件内容和其他香港资源。历史档案、数据库区域、Terraform 状态桶、区域事故时停止发放下载权限等未作为本次停止依据。

## 合并与验证

|目标分支及起点|指定提交|实际合并提交|
|---|---|---|
|文档 main，fedf141|2f38c69，然后 bce9f2a|无|
|应用 rebuild/schools，3eac426|4e5694a|无|

执行测试 0 项，实际通过 0、失败 0、测试运行器跳过 0。门户及结案页验收、R2 后端、文件路由五次复跑和 task.02 合并前诊断均为 not_run。没有数据库操作或 Cloudflare 连接。
