# tech-proposal-writing

<!-- no-claude-badge:start -->
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-dc2626.svg)](./LICENSE) [![Anthropic Claude: Prohibited](https://img.shields.io/badge/Anthropic_Claude-Prohibited-dc2626.svg)](./LICENSE)
<!-- no-claude-badge:end -->

一个教 AI Agent 写好「对外技术材料」的 Skill：写给甲方、领导、客户、外部评审这些**非自己人**看的技术说明、架构讲解稿、能力评估材料、投标与验收材料。

这类材料的读者在**评估你**，不是在学习操作——所以标准和内部文档完全不同：每句话都要经得起追问，每个数字都要能当场复现，每段文字都要让读者读出「这对我有什么好处」。

## 来源

本 Skill 沉淀自两份实证：一次真实交付（初稿被连续否决、跨多个会话重写七八轮才定稿），以及一次压测计划文档的措辞整改（写作方自称整改完成后，仍被读者连续指出 8 轮漏网词）。真实否决原话与判据全部落盘成规则，之后再经过「埋坑文档红队实测」迭代验证。

## 能力概览

**九步工作流**（每步有明确完成标志）：

0. 定性 —— 有没有人打分决定缺口怎么处理（自曝 vs 不提但不说假话）
1. 事实基线 —— 并行实测采集，每个数字可复现，底稿与对外产物物理隔离
2. 口径裁定 —— 同一指标不同口径逐项裁定唯一对外数字
3. 章节排序 —— 「是什么 → 怎么分 → 怎么跑 → 凭什么 → 变化点 → 怎么守住」递进链
4. 正文写法 —— 每节一个论点、主线贯穿、事实对比、可防御口径
5. 配图 —— Mermaid 预渲染 PNG 工具链与 8 个实测踩坑
6. 压缩 —— 砍说第二遍的话，不砍事实
7. 多视角独立审查 —— 一人一视角、独立上下文，主责合并落改并回喂，驳回项记录理由且不再带入下一轮
8. 交付前检查 —— 质量是判断题，机器只兜泄露、负面词、整段重复、表情符号与图片断链等纯事实核查的底

**反面模式判据库**（`references/antipatterns.md`）：自描述四形态、裸表开场、抽象指代、没有好处的数字、承诺式表述、修辞过度、AI 腔句式、中文弯引号规范——每条判据配真实反例原句。

**用词专业性**（`references/terminology.md`）：不靠语感靠检索——外网零命中即自造词，附 16 处真实落改的替换清单。

## 安装

### Claude Code

```bash
git clone https://github.com/x0c/tech-proposal-writing-skill.git
mkdir -p ~/.claude/skills/tech-proposal-writing
cp -r tech-proposal-writing-skill/* ~/.claude/skills/tech-proposal-writing/
```

### Codex

`agents/openai.yaml` 已含界面元数据，把仓库内容放入 Codex 的 skills 目录即可。

### 其他 Agent 工具

将 `SKILL.md` 与 `references/` 作为技能目录加载，或用任何读取 SKILL.md 规范的技能系统挂载。

## 目录结构

```
SKILL.md            # 主文件：九步工作流 + 多视角独立审查路径
references/         # 判据详解：事实基线 / 结构 / 反面模式 / 图表 / 术语
agents/openai.yaml  # Codex 界面元数据
tests/red-team/     # 红队回归物料：28 坑 + 评分卷 + 两轮公开历史样本
```

## 回归测试

`tests/red-team/` 内含 28 个坑的埋坑文档与评分卷：改完判据后让全新 Agent 只凭 Skill 改稿，按评分卷验收。首轮实测 21/23 命中，暴露问题全部回填判据；第二轮实测 **27/28 命中、姿势分 A–G 全过**，唯一漏项是新写的「以上组件按四层组织」缺少先行词。

`round2/` 公开第二轮 7 个历史文件：成稿、3 份 Mermaid 源码与 3 张 PNG。成稿按历史原样保留上述已知漏项，是 27/28 的实测样本，不是零缺陷答案；内部底稿只留本地权威源，不随公开仓发布。用法见该目录 README。

## License

MITNC-1.0

---

## English Summary

An AI Agent skill for writing and reviewing **external-facing technical documents** — system descriptions, architecture explainers, capability evaluations, and bid materials aimed at clients, decision-makers, and external reviewers who are *evaluating* you rather than learning from you.

Key ideas:

- **Nine-step workflow**: task classification (is someone scoring this?), fact baseline with reproducible numbers, single-source-of-truth terminology adjudication, chapter ordering, evidence-first writing, pre-rendered Mermaid diagrams, compression, independent multi-perspective review with adjudicated feedback rounds, and pre-delivery checks.
- **Anti-pattern catalog**: real vetoed sentences distilled into judgment criteria — self-describing prose, naked tables, abstract references, meaningless internal metrics, unverifiable promises, rhetorical parallelism, AI-flavored phrasing.
- **Terminology discipline**: a word is profession-grade only if industry peers use it — searchable evidence over intuition.
- **Red-team regression kit** in `tests/red-team/`: 28 traps plus a grading checklist. The first run hit 21/23; the second hit 27/28 with all A–G execution-posture checks passing. The second-round document and diagrams are preserved as historical samples, including the single known abstract-reference omission.

Primarily written for Chinese-language business documents; the criteria generalize.
