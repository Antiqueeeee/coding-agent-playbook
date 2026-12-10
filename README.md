# coding-agent-playbook — 团队 Coding Agent 协作实战手册

本仓库是团队跨项目共享的 Coding Agent 协作打法与起手模板库，集中维护通用研发闭环、工程质量底线、中文文档写作规范与 PPT 制作验收标准，并在真实项目实践中持续迭代。业务项目通过 `git subtree` 将本仓库整体同步到自身的 `.agents/` 目录中，实现“一处维护、多项目一键同步、项目个性化扩展零冲突”；新成员只需正常 `git clone` 或 `git pull` 业务仓库即可自动生效，无需额外配置。

> **给 AI Agent 的执行提示**：当用户把本仓库地址发给你并要求“给当前项目接入团队规范”或“将 `.agents/` 升级到某版本”时，请严格按本文第三节与第四节的步骤和防呆红线执行。若本仓库位于私有/内网 Git 服务器，请通过本机已鉴权的 `git` 命令（而非网页抓取）拉取读取；操作前务必确认当前业务项目的工作区干净，严禁在接入老项目时覆盖已有的 `README.md`、`AGENTS.md`、`docs/` 或已存在的 `.agents/` 自建技能。

## 一、仓库结构与设计边界

为了彻底解决“统一升级规范”与“项目保留个性化规则”之间的冲突，这套体系把规范资产和项目资产物理隔离在两个互不干扰的区域。规范仓发布分支内严格只包含以下四类内容（且故意不存放任何名为 `AGENTS.md` 的文件，避免同步进入业务仓 `.agents/` 后干扰 Agent 的子目录规则自动发现机制）：

| 路径 | 职责说明 | 在业务项目中的落位 |
| --- | --- | --- |
| `skills/` | 团队四项核心跨项目技能（`dev-workflow`、`engineering-quality-standard`、`doc-writing-standard`、`ppt-delivery-standard`） | 同步至 `.agents/skills/`，支持该约定的 Agent 自动加载，其余客户端通过根目录 `AGENTS.md` 路由表显式按需读取 |
| `templates/` | 业务项目起手模板（`AGENTS.template.md`、`README.md` 与 `docs/` 骨架） | 仅在首次接入时拷贝一次到业务项目根目录，此后归项目自主维护 |
| `README.md` | 本规范仓说明书，同时作为 AI 与人类执行接入、升级与贡献的标准手册 | 同步至 `.agents/README.md`，方便业务项目随时查阅 |
| `CHANGELOG.md` | 规范仓发版日志，记录每个语义化版本的核心变更与模板同步提示 | 同步至 `.agents/CHANGELOG.md` |

在任何业务项目中，**`.agents/` 属于上游只读同步区**，严禁直接在业务项目内私自修改；而业务项目根目录的 `AGENTS.md`（第三节项目专属约束）、`README.md`、`docs/` 以及子目录 `AGENTS.md` 属于**项目自主维护区**，升级规范仓版本时永远不会被覆盖。

## 二、包含的四项核心通用技能

规范仓将过去容易膨胀或跨会话离散的团队要求，收敛为四项彼此解耦、按需触发的核心技能，下表列出各自职责与入口：

| 技能名称 | 路径 | 核心解决的问题 |
| --- | --- | --- |
| `dev-workflow` | `skills/dev-workflow/SKILL.md` | 命名与文档架构、业务详设深度底线、代码三层物理隔离、任务分流与多域垂直闭环、按需选图与双源同步 |
| `engineering-quality-standard` | `skills/engineering-quality-standard/SKILL.md` | 编码前查清事实、外科手术式改动、拒绝折中代码、分层真实验证、Fail loud 对账与有序本地 Commit 规范 |
| `doc-writing-standard` | `skills/doc-writing-standard/SKILL.md` | 面向人类阅读的中文写作标准（层层总分、连贯自然段、克制散乱无序列表、表前必有引导句、终态快照陈述） |
| `ppt-delivery-standard` | `skills/ppt-delivery-standard/SKILL.md` | PPT Master 转换与桌面 PowerPoint 验收底线（自然段自动重排、原生图表编辑数据联动、真实样稿先行） |

## 三、业务项目首次接入步骤（人机通用）

接入前请先确认待接入的业务项目处于**工作区干净**状态（`git status` 无未提交修改），并确认目标规范版本 tag（建议锁定明确版本号如 `v1.0.0`，无 tag 时可使用主分支名如 `main` 或 `master`）。

### 场景 A：接入全新空项目

在空目录初始化项目并接入团队规范时，必须先完成一次初始提交（`git subtree add` 要求目标仓库至少存在一次 commit），再预先拉取 tag、执行同步并拷贝全套起手模板（Windows CMD 请在 Git Bash 中执行或使用对应的系统拷贝命令）：

```bash
# 1. 初始化仓库并做空初始提交
git init
git commit --allow-empty -m "chore: 初始化空仓库"

# 2. 绑定团队公共规范仓地址并拉取版本 tag（别名统一建议用 team-spec）
git remote get-url team-spec >/dev/null 2>&1 || git remote add team-spec <团队公共规范仓Git地址>
git fetch team-spec --tags

# 3. 通过 git subtree 将规范仓同步到 .agents/（务必加 --squash）
git subtree add --prefix=.agents team-spec <版本号或分支，如 v1.0.0> --squash

# 4. 拷贝起手模板到项目根目录（之后这些文件归本项目自己维护）
cp .agents/templates/AGENTS.template.md ./AGENTS.md
cp .agents/templates/README.md ./README.md
cp -r .agents/templates/docs ./docs

# 5. 提交初始化骨架
git add AGENTS.md README.md docs/
git commit -m "chore(规范): 接入团队 AI 协作规范并初始化文档骨架"
```

### 场景 B：接入已有代码的存量老项目

存量老项目接入时，**严禁直接覆盖项目既有的 `README.md`、`AGENTS.md`、`docs/` 或粗暴删除已存在的 `.agents/` 目录**。请按以下六个步骤安全接入：

1. **检查工作区与已有 `.agents/`**：确认 `git status` 干净；若老项目已经存在 `.agents/` 目录（`git subtree add` 要求目标前缀不存在），先核查其内容——若是空目录或纯临时产物则清理提交后再继续；若内含项目自建技能，先将自建技能迁至独立目录并在根目录 `AGENTS.md` 第三节显式路由，提交后再执行下一步。
2. **绑定规范仓并执行同步**：执行 `git remote get-url team-spec >/dev/null 2>&1 || git remote add team-spec <团队公共规范仓Git地址>` 与 `git fetch team-spec --tags`，随后执行 `git subtree add --prefix=.agents team-spec <版本号或分支，如 v1.0.0> --squash`。
3. **补齐或融合 `AGENTS.md`**：若根目录尚无 `AGENTS.md`，拷贝 `.agents/templates/AGENTS.template.md` 为 `./AGENTS.md`；若已有 `AGENTS.md`，将模板第一节的四条保底红线与第二节路由表合并进去，原有项目专属规则完整保留至第三节。
4. **补齐或增强 `README.md`**：若根目录尚无 `README.md`，拷贝 `.agents/templates/README.md`；若已有 `README.md`，保留原文件并按需增补「业务能力全景与关联地图」章节。
5. **渐进补齐 `docs/` 骨架**：仅补齐缺失的 `docs/底座与规范/`（`公共组件台账.md`、`跨模块通用规范.md`）与 `docs/业务/_模板.md`，切勿覆盖老项目原有文档，也禁止一次性全量补写历史业务文档（遵循 `dev-workflow` 第二节的老项目渐进接入原则，改到哪个模块再补齐哪个模块）。
6. **提交变更**：核对 `git status` 与 `git diff` 无误后，提交进业务仓库。

## 四、业务项目升级到新版规范

当团队公共规范仓发布了新版本（例如 `v1.1.0`），业务项目可按自身迭代节奏择机升级，**切勿在发版冲刺期静默强制覆盖**。升级前同样确认工作区干净，随后只需在业务项目根目录执行以下命令：

```bash
# 若本机克隆的该业务仓此前未绑定过 team-spec 别名，先执行一次：
git remote get-url team-spec >/dev/null 2>&1 || git remote add team-spec <团队公共规范仓Git地址>

git fetch team-spec --tags
git subtree pull --prefix=.agents team-spec <目标版本号，如 v1.1.0> --squash
```

执行完成后，Git 会自动生成一条干净的合并提交，且变更严格局限在 `.agents/` 目录内，不会触碰业务项目的 `AGENTS.md`、`README.md`、`docs/` 或源码。升级后请顺手查看 `.agents/CHANGELOG.md` 中该版本是否标注**“需业务项目手工对照同步根目录 `AGENTS.md`”**（例如保底红线或路由表有更新），如有则按提示增量合并；最后核对 `git show --stat` 并推送至远端，团队其余成员只需常规 `git pull` 即可全员同步，无需各自操作 `subtree`。

## 五、项目个性化扩展与向规范仓贡献修订

不同业务项目难免存在特有技术栈要求或流程例外，团队通过“清晰分工 + PR 评审”同时兼顾灵活性与规范纯净度。对于**只适用于当前项目的个性化内容**（例如特定框架禁令、受限环境验证例外、本项目特有的公共组件与业务约定），一律直接写入业务项目自己的根目录 `AGENTS.md` 第三节、子目录 `AGENTS.md` 或 `docs/底座与规范/`，严禁去改动 `.agents/` 目录。

当任何团队成员在真实开发中发现**通用规范存在漏洞、歧义或值得全团队推广的新经验**时，欢迎通过 PR / MR 向本规范仓提交修订，由规范维护人评审合并并发版。建议在 Git 平台对本仓主分支开启分支保护，所有改动均须经过 Review 后合入。推荐的贡献流程是直接在本规范仓拉出特性分支修改 `skills/` 或 `templates/` 并提 PR；仅在极少数紧急情况下，才在业务项目内临时改动 `.agents/` 后通过 `git subtree push --prefix=.agents team-spec <新分支名>` 反推分支提 PR（注意若 PR 被打回或修改，业务仓下次 `subtree pull` 时需手动解冲突）。

为了防止本规范仓随时间重新膨胀或变味，所有向本仓提交的 PR 与发版维护均按以下四条准绳把关：第一，**只收跨项目共性**，仅在单个项目或单一技术栈成立的约束退回对应业务仓自行维护；第二，**不为偶发编码失误打零碎补丁**，单个模型偶发 Bug 靠项目 Code Review 与 Linter 解决，只有反复出现或原表述说虚了导致系统性误解的问题才修订规范；第三，**严格自洽可读**，本仓内所有规范与模板正文自身都必须遵守 `skills/doc-writing-standard/SKILL.md`（层层总分、连贯成文、表前有引导句、克制散乱列表）；第四，**版本与模板同步可追溯**，涉及规范语义变化时须同步更新根目录 `CHANGELOG.md`（涉及技能变更同时更新对应 `SKILL.md` 的演进摘要；若改动了 `templates/AGENTS.template.md` 的保底红线或路由表，必须在 `CHANGELOG.md` 显式标注“需业务项目手工对照同步根目录 `AGENTS.md`”），并按 `engineering-quality-standard` 撰写结构化 Commit Message、发版时打语义化版本 tag。
