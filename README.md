# coding-agent-playbook — 团队 Coding Agent 协作实战手册

本仓库是团队跨项目共享的 Coding Agent 协作打法与起手模板库，覆盖从项目立项冷启动、业务研发闭环、界面展示体验、工程质量与数据迁移验证、安全与等保合规、构建与容器化部署交付到中文文档写作与 PPT 制作验收的完整全生命周期标准，并在真实项目实践中持续迭代。所有规范均坚持“以原则定底线、以经典成熟做法作推荐、不锁死具体技术栈”；业务项目通过 `git subtree` 将本仓库整体同步到自身的 `.agents/` 目录中，实现“一处维护、多项目一键同步、项目个性化扩展零冲突”，新成员只需正常 `git clone` 或 `git pull` 业务仓库即可自动生效，无需额外配置。

> **给 AI Agent 的执行提示**：当用户把本仓库地址发给你并要求“给当前项目接入团队规范”或“将 `.agents/` 升级到某版本”时，请严格按本文第三节与第四节的步骤和防呆红线执行。若本仓库位于私有/内网 Git 服务器，请通过本机已鉴权的 `git` 命令（而非网页抓取）拉取读取；操作前务必确认当前业务项目的工作区干净，严禁在接入老项目时覆盖已有的 `README.md`、`AGENTS.md`、`docs/` 或已存在的 `.agents/` 自建技能。

## 一、仓库结构与设计边界

为了彻底解决“统一升级规范”与“项目保留个性化规则”之间的冲突，这套体系把规范资产和项目资产物理隔离在两个互不干扰的区域。规范仓发布分支内严格只包含以下四类内容（且故意不存放任何名为 `AGENTS.md` 的文件，避免同步进入业务仓 `.agents/` 后干扰 Agent 的子目录规则自动发现机制）：

| 路径 | 职责说明 | 在业务项目中的落位 |
| --- | --- | --- |
| `skills/` | 团队八项全生命周期跨项目技能（`project-bootstrap`、`dev-workflow`、`ui-ux-standard`、`engineering-quality-standard`、`security-compliance-standard`、`deployment-delivery-standard`、`doc-writing-standard`、`ppt-delivery-standard`） | 同步至 `.agents/skills/`，支持该约定的 Agent 按需自动加载，其余客户端通过根目录 `AGENTS.md` 路由表显式按需读取 |
| `templates/` | 业务项目起手模板（`AGENTS.template.md`、`README.md` 与 `docs/` 三分骨架：底座与规范 / 业务 / 交付与运维） | 仅在首次接入时拷贝一次到业务项目根目录，此后归项目自主维护 |
| `README.md` | 本规范仓说明书，同时作为 AI 与人类执行接入、升级与贡献的标准手册 | 同步至 `.agents/README.md`，方便业务项目随时查阅 |
| `CHANGELOG.md` | 规范仓发版日志，记录每个语义化版本的核心变更与模板同步提示 | 同步至 `.agents/CHANGELOG.md` |

在任何业务项目中，**`.agents/` 属于上游只读同步区**，严禁直接在业务项目内私自修改；而业务项目根目录的 `AGENTS.md`（第三节项目专属约束）、`README.md`、`docs/` 以及子目录 `AGENTS.md` 属于**项目自主维护区**，升级规范仓版本时永远不会被覆盖。

## 二、全生命周期视角与八项核心通用技能

规范仓采用“薄入口路由 + 独立技能按需加载”的架构：平时开发单个业务功能，只需加载业务闭环与工程质量两项技能（涉及前端界面时再按需加载体验规范），不让安全合规或部署运维的细节污染日常上下文；而从立项冷启动到生产上线交付的每一个阶段，均有明确归口的专项技能与唯一文档资产承接，全项目始终只维护一套活文档（`README.md` + `docs/底座与规范/` + `docs/业务/` + `docs/交付与运维/`），严禁另立与业务文档及源码平行维护的“详细设计文档”。下表列出全生命周期八项核心通用技能的职责与入口：

| 技能名称 | 路径 | 适用阶段与核心解决的问题 |
| --- | --- | --- |
| `project-bootstrap` | `skills/project-bootstrap/SKILL.md` | **立项与冷启动**：对齐四维交付画像（形态/部署/安全等级 `L1`–`L4`/验收）、确立唯一活文档体系、完成三层代码骨架与最小底座初始化 |
| `dev-workflow` | `skills/dev-workflow/SKILL.md` | **业务设计与迭代闭环**：命名与文档架构、业务详设深度底线、代码三层物理隔离、任务分流与逐域垂直闭环、以图达成共识与双源联动同步 |
| `ui-ux-standard` | `skills/ui-ux-standard/SKILL.md` | **界面展示与交互体验**：项目级视觉与交互基线、信息层级克制、八类非正常路径体验底线、高危操作阻力与交付前真实浏览器视觉自检 |
| `engineering-quality-standard` | `skills/engineering-quality-standard/SKILL.md` | **编码与质量验证**：先查根因与 L1 防泄密兜底、外科手术式改动、拒绝折中代码、分层真实验证（含新鲜证据铁律与数据迁移升级）、Fail loud 与有序本地提交 |
| `security-compliance-standard` | `skills/security-compliance-standard/SKILL.md` | **安全与合规（含等保）**：`L1`–`L4` 分级安全模型与 L1 文档豁免、六条通用安全底线、等保二级/三级核心落地点与交付前安全自检 |
| `deployment-delivery-standard` | `skills/deployment-delivery-standard/SKILL.md` | **构建、部署与运维交付**：五条应用层通用交付原则、托管 CI/CD 平台与独立容器化交付解耦、备份回退预案、轻量工具豁免与部署运维手册 |
| `doc-writing-standard` | `skills/doc-writing-standard/SKILL.md` | **人类可读文档写作**：面向人类阅读的中文写作标准（层层总分、连贯自然段、克制散乱无序列表、表前必有引导句、终态快照陈述） |
| `ppt-delivery-standard` | `skills/ppt-delivery-standard/SKILL.md` | **对外汇报与 PPT 交付**：PPT Master 转换与桌面 PowerPoint 验收底线（自然段自动重排、原生图表编辑数据联动、真实样稿先行） |

## 三、业务项目首次接入步骤（人机通用）

接入前请先确认待接入的业务项目处于**工作区干净**状态（`git status` 无未提交修改），并通过 `git ls-remote --tags <团队公共规范仓Git地址>` 确认最新目标规范版本 tag（建议锁定最新明确版本号如 `v1.5.0`，无 tag 时可使用主分支名如 `main` 或 `master`）。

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
git subtree add --prefix=.agents team-spec <目标版本tag，如 v1.5.0，或 main> --squash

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
2. **绑定规范仓并执行同步**：执行 `git remote get-url team-spec >/dev/null 2>&1 || git remote add team-spec <团队公共规范仓Git地址>` 与 `git fetch team-spec --tags`，随后执行 `git subtree add --prefix=.agents team-spec <目标版本tag，如 v1.5.0，或 main> --squash`。
3. **补齐或融合 `AGENTS.md`**：若根目录尚无 `AGENTS.md`，拷贝 `.agents/templates/AGENTS.template.md` 为 `./AGENTS.md`；若已有 `AGENTS.md`，将模板第一节的四条保底红线与第二节路由表合并进去，原有项目专属规则完整保留至第三节。
4. **补齐或增强 `README.md`**：若根目录尚无 `README.md`，拷贝 `.agents/templates/README.md`；若已有 `README.md`，保留原文件并按需增补「业务能力全景与关联地图」章节。
5. **渐进补齐 `docs/` 骨架**：仅补齐缺失的 `docs/底座与规范/`（`公共组件台账.md`、`跨模块通用规范.md`）、`docs/业务/_模板.md` 以及按项目交付画像启用的 `docs/交付与运维/` 单例文档（`部署与运维手册.md`、`安全与合规说明.md`），切勿覆盖老项目原有文档，也禁止一次性全量补写历史业务文档（遵循 `dev-workflow` 第二节的老项目渐进接入原则，改到哪个模块再补齐哪个模块）。
6. **提交变更**：核对 `git status` 与 `git diff` 无误后，提交进业务仓库。

## 四、业务项目升级到新版规范

当团队公共规范仓发布了新版本（例如 `v1.5.0`），业务项目可按自身迭代节奏择机升级，**切勿在发版冲刺期静默强制覆盖**。升级前同样确认工作区干净，随后只需在业务项目根目录执行以下命令：

```bash
# 若本机克隆的该业务仓此前未绑定过 team-spec 别名，先执行一次：
git remote get-url team-spec >/dev/null 2>&1 || git remote add team-spec <团队公共规范仓Git地址>

git fetch team-spec --tags
git subtree pull --prefix=.agents team-spec <目标版本tag，如 v1.5.0> --squash
```

执行完成后，Git 会自动生成一条干净的合并提交，且变更严格局限在 `.agents/` 目录内，不会触碰业务项目的 `AGENTS.md`、`README.md`、`docs/` 或源码。升级后请顺手查看 `.agents/CHANGELOG.md` 中该版本是否标注**“需业务项目手工对照同步根目录 `AGENTS.md`”**（例如保底红线或路由表有更新），如有则按提示增量合并；最后核对 `git show --stat` 并推送至远端，团队其余成员只需常规 `git pull` 即可全员同步，无需各自操作 `subtree`。

## 五、项目个性化扩展与向规范仓贡献修订

不同业务项目难免存在特有技术栈要求、组织内部平台接入规则或流程例外，团队通过“清晰分工 + PR 评审”同时兼顾灵活性与规范纯净度。对于**只适用于当前项目或特定组织的个性化内容**（例如特定框架禁令、受限环境验证例外、本项目特有的公共组件与业务约定，以及需要配合使用的外部工具或托管平台自带的独立技能），一律直接写入业务项目自己的根目录 `AGENTS.md` 第三节、子目录 `AGENTS.md` 或 `docs/底座与规范/`，外部独立技能应放置在用户级技能目录或业务仓自建独立目录中并通过 `AGENTS.md` 第三节显式路由，**严禁直接拷贝进 `.agents/skills/` 或改动 `.agents/` 目录**，以免后续 `git subtree pull` 升级规范仓时产生冲突。

当任何团队成员在真实开发中发现**通用规范存在漏洞、歧义或值得全团队推广的新经验**时，欢迎通过 PR / MR 向本规范仓提交修订，由规范维护人评审合并并发版。建议在 Git 平台对本仓主分支开启分支保护，所有改动均须经过 Review 后合入。推荐的贡献流程是直接在本规范仓拉出特性分支修改 `skills/` 或 `templates/` 并提 PR；仅在极少数紧急情况下，才在业务项目内临时改动 `.agents/` 后通过 `git subtree push --prefix=.agents team-spec <新分支名>` 反推分支提 PR（注意若 PR 被打回或修改，业务仓下次 `subtree pull` 时需手动解冲突）。

为了防止本规范仓随时间重新膨胀或变味，所有向本仓提交的 PR 与发版维护均按以下四条准绳把关：第一，**只收跨项目共性**，仅在单个项目或单一技术栈成立的约束退回对应业务仓自行维护；第二，**不为偶发编码失误打零碎补丁**，单个模型偶发 Bug 靠项目 Code Review 与 Linter 解决，只有反复出现或原表述说虚了导致系统性误解的问题才修订规范；第三，**严格自洽可读**，本仓内所有规范与模板正文自身都必须遵守 `skills/doc-writing-standard/SKILL.md`（层层总分、连贯成文、表前有引导句、克制散乱列表）；第四，**版本与模板同步可追溯**，涉及规范语义变化时须同步更新根目录 `CHANGELOG.md`（若改动了 `templates/AGENTS.template.md` 的保底红线或路由表，必须在 `CHANGELOG.md` 显式标注“需业务项目手工对照同步根目录 `AGENTS.md`”），各 `SKILL.md` 正文保持纯净终态、不再重复维护演进历史表，并按 `engineering-quality-standard` 撰写结构化 Commit Message、发版时打语义化版本 tag。
