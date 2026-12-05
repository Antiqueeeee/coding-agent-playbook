# 变更日志（CHANGELOG）

本文件记录 `coding-agent-playbook`（团队 Coding Agent 协作实战手册）的语义化版本演进，便于各业务项目在执行 `git subtree pull` 升级 `.agents/` 前快速评估变更影响。日常错别字与细微措辞调整交由 Git 提交历史追溯，本日志聚焦发版级别的结构与语义变更；凡涉及业务项目根目录 `AGENTS.md` 保底红线或路由表调整的版本，均会在此显式标注同步提示。

## v1.0.0（2026-12-05）

首个正式可多项目复用的团队公共规范仓基线，经多轮真实业务案例端到端实测与独立评审后定型发布。在仓库架构上，正式将规范资产抽离为 `skills/` 与 `templates/`，通过 `git subtree` 同步至各业务项目的 `.agents/` 目录，实现通用规范统一演进与各项目个性化规则零冲突并存；分发包内不存放任何 `AGENTS.md` 文件，避免干扰业务仓 Agent 的子目录规则发现。

在四项核心技能方面，`dev-workflow` 固化命名与 `docs/` 业务域归档、源码三层物理隔离、任务分流与大改四阶段门禁（含自动权限模式隔离）、宁少勿滥的五种按需选图闭环以及双源联动同步判定；`engineering-quality-standard` 固化编码纪律、职责隔离、分层真实验证、与文档验收项逐条对账的 Fail loud 清单及结构化提交规范；`doc-writing-standard` 固化层层总分与连贯自然段的中文写作标准；`ppt-delivery-standard` 固化 PPT Master 转换原生段落自动重排、原生图表编辑数据联动与真实样稿实测验收底线。

在起手模板方面，`templates/` 提供极简保底入口 `AGENTS.template.md`、唯一业务总览 `README.md`、按横向能力单元准入的 `docs/底座与规范/公共组件台账.md`、两段式 `docs/底座与规范/跨模块通用规范.md` 与唯一业务功能模板 `docs/业务/_模板.md`。
