# AGENTS.md

## 仓库布局与权威源指向

- 仓库根即 Skill 本体：`SKILL.md` + `references/` + `agents/openai.yaml` 是 Skill 内容；`tests/red-team/` 是回归测试物料；`README.md` / `LICENSE` 为发布配套。
- 本仓库是公开发布副本；维护者的本地权威源在私有同步目录中，对外只看本仓库与修复 PR/直接提交。

## 硬约束

- **身份**：所有 commit 用 `x0c <x0c@users.noreply.github.com>`（author 与 committer 同设置），不得出现真实姓名邮箱。
- **隐私**：禁止出现公司/组织名、内网地址、真实域名、个人标识、手机号（推送前敏感词扫描）。
- **内部底稿**：`tests/red-team/round2/draft/00-事实基线.md` 只保留在本地权威源，禁止进入公开仓；第二轮公开历史样本只含成稿、3 份 Mermaid 源码与 3 张 PNG。
- **语言**：Skill 正文与注释用中文；README 中英双语（中文在前）。
- **验证**：改 `SKILL.md` / `references/` 的判据后，用 `tests/red-team/` 的埋坑物料实测（全新 Agent 只凭 Skill 改稿 + 按评分卷验收），并在 `tests/red-team/README.md` 记录轮次结果；不接受静态通读代替实测。

## 文档导航

| 文档 | 何时读 |
|---|---|
| `SKILL.md` | 使用本 Skill 写作/审查对外技术材料时必读 |
| `references/antipatterns.md` | 写正文、压缩、交付前自查时对照判据 |
| `references/fact-baseline.md` | 需要采集项目事实、裁定数字口径时 |
| `references/structure.md` | 需要排章节、判断内容归属或补桥接句时 |
| `references/diagrams.md` | 需要给材料配图时 |
| `references/terminology.md` | 做术语专业性审查/替换时 |
| `tests/red-team/README.md` | 修改本 Skill 后做回归实测时 |
