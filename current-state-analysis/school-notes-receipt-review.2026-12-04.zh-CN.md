# 学校备注回执、展示与审计核对

status: pass  
owner: backend  
scope: 本地学校目录、备注回执、审计页面只读核对及相邻数据库测试。

## 合并与修订

|目标|来源固定提交|已推送的合并提交|
|---|---|---|
|文档 main|4d46e1b 上线冒烟清单|d1f8ad3|
|应用 rebuild/schools|78412c2 备注列表及审计翻译|6b6cd7e|
|应用 rebuild/schools|c5d0435 备注后端，codex/school-advisor-notes|d88dbf3|

changed: 选用方案 A。新迁移 085 把旧回执的完整结果转换成备注编号，新增操作类型。历史回执不能可靠区分编辑和置顶等动作，统一记为 legacy_write。原有组织、操作人、请求去重信息继续用于匹配。相同请求重放时，在原授权范围读取当前备注；已删除时只返回编号和删除标志。无需等待清理任务。源码与测试见应用提交 c5d0435，包括迁移与生成基线、清单、基线生成器、备注仓储、PostgreSQL 与 HTTP 专项。

## 实跑证据

|提交或检查|通过|失败|跳过|
|---|---:|---:|---:|
|合并文档后，以当前应用运行核心 / 渲染|1050 / 20|0 / 0|1 / 0|
|合并前端后，核心 / 渲染|1050 / 20|0 / 0|1 / 0|
|后端分支核心|1051|0|1|
|备注 PostgreSQL 专项|12|0|0|
|备注真实 HTTP 专项|1|0|0|
|一次性 PostgreSQL 基线|2|0|0|
|后端合并后，核心 / 渲染|1051 / 20|0 / 0|1 / 0|
|修断言前，目录结构专项|13|2|0|
|修断言后，相邻集成组（含结构专项）|34|0|3|

三次合并后的 pnpm typecheck 均通过。数据库专项检查删除后的回执不含正文；真实 HTTP 在删除后重放原新增请求，得到同一个备注编号与 deleted=true。

## 浏览器核对

本机 Chrome 与一次性 PostgreSQL 17。L2 通过真实业务接口写入合成备注，学校页面默认顺序为 2、1、8、7、6，前两条已置顶。实际点击「查看全部」后页面有 8 条。L3 登录也能读到默认 5 条。L1 打开审计页，新增、编辑、置顶、取消置顶、删除均有独立成功记录，原事件代码在对应动作旁。中文模块和资源为「學校」「學校備註」，英文为 Schools、School note。动作分别为建立、修改、置頂、取消置頂、刪除，以及 Create、Edit、Pin、Unpin、Delete。

[默认五条](school-notes-receipt-review/default.png) · [展开八条](school-notes-receipt-review/expanded.png) · [中文审计](school-notes-receipt-review/audit-zh-TW.png) · [英文审计](school-notes-receipt-review/audit-en.png)

## 历史失败

tests/integration/school-directory-structure-postgresql.test.ts 第 257 行要求迁移 080 之后只能有 hardening 文件。081 已新增文件存储区域，082 及后续也有合法业务迁移。因此该断言会在实际执行退役验证前中断，父测试连带报失败。本次在 d88dbf3 上复现。测试修正分支 codex/school-retirement-boundary-test 的 6610435 已推送，待核对。改为验证 080 的直接前序为 079，按历史前缀安装后执行 080。九表退役、额外依赖拒绝、撤回保护及固定引用的原断言均保留。

复跑命令（应用仓库，zsh）：

```sh
node --conditions=react-server --test tests/integration/school-directory-structure-postgresql.test.ts
node --conditions=react-server --test tests/integration/{p3-09-supporting-production-repositories,p1-be-01-postgresql,p3-08-postgresql-live,p3-08-core-postgresql-repositories,outbox-audit,school-directory-structure-postgresql}.test.ts
```

not_run: 相邻组 3 项通过测试自带条件跳过，分别为审计与事务消息联动、退役仓储拒绝写入、行级安全与全局查询；该组运行没有提供各项要求的专用数据库连接。全量构建、远程数据库及部署未执行。  
risks_or_stop_conditions: 本票验证了本地新基线。历史回执转换不可还原原正文。应用 main 自动部署配置未能确认。现有 prebuild 调用两份定向迁移脚本，未包含 085；已安装环境应用 085 仍需独立安排。本机验收容器及临时服务已清理。
