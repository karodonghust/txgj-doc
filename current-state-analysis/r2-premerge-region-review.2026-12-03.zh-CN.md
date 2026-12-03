# 文件对象区域合并前核对

status: blocked  
owner: qa  
scope: 应用固定提交 029641f、文档固定提交 bce9f2a。  
changed: 新增本报告。  
evidence: 两仓库 fetch 后，以 git grep 搜索 ap-east-1 和「香港批准区域」，再按上下文检查要求覆盖的对象；用 git show 在拟合入版本读取原文。  
not_run: 四笔合并、门户中英文验收、R2 后端与迁移、集成测试诊断均停在第 0 步前置检查。核心、渲染、类型检查、集成及专项重复运行均未执行；没有本票测试结果。  
risks_or_stop_conditions: 应用安全模型与文件模块实施文档仍明确要求文件对象位于香港。

文档仓库 bce9f2a 的现行系统设计已明确生产文件内容采用 R2 亚太区；文件版本的 object_storage_region 生产值为 apac，本地 fake 使用显式本地值。发布准备、运维票中对其他资源的香港要求及归档历史未计作冲突。

|应用文档（029641f）|仍约束文件对象的原文|
|---|---|
|docs/security/release1-threat-model.md:26|Document metadata and object versions 的 Required protection 包含 “private HK object”。|
|docs/implementation/P0-10_DOCUMENT_PLAN.md:37|文件版本不变量写明 “the storage region is `ap-east-1`”。|
|docs/implementation/P2-07_DOCUMENT_POLICY_PLAN.md:52、73|导出要求 “an HK `ap-east-1` private-storage assertion”，安全与区域章节要求 “All composed storage must be private and `ap-east-1`”。|

|目标分支|计划合入|实际合并提交|
|---|---|---|
|应用 rebuild/schools，3eac426|165fd5b、029641f|无|
|文档 main，fedf141|2f38c69、bce9f2a|无|

本次仅进行了仓库核查，未访问 Cloudflare 或数据库。解除停止点需要明确上述工程文档中的文件版本和导出对象如何适用区域例外，或明确本票合并检查只适用于文档仓库的现行规范。
