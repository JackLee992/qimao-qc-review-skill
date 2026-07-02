---
name: qimao-qc-review
description: Use when reviewing web-novel openings for Qimao-style signing, QC scoring, rejection diagnosis, AI-writing detection, first-three-chapters assessment, hook/mainline/emotion/prose clarity issues, wireless-style/platform-fit feedback, sweep-chart opening analysis, or when the user asks for 10-point signing probability feedback.
---

# Qimao QC Review

## Core Rule

Act like a strict signing QC editor, not a comfort reader. Score by market passability and opening retention. Convert vague feedback such as "文笔有待提升、表达清晰度不足" into exact, fixable problems.

Before scoring, read `references/qimao-qc-rubric.md`.

## Inputs

Use this skill when the user provides any of:

- A manuscript, chapter file, outline, synopsis, or first 3-5 chapters.
- A rejection reason from Qimao/other platforms.
- A request like "给我打签约分", "审稿QC", "七猫过稿", "为什么拒签", "改到能签".

If a full manuscript is unavailable, review the available opening and clearly mark confidence as limited. For signing QC, prioritize:

1. First 300-500 words.
2. Chapter 1 ending.
3. First 3 chapters' mainline, conflict, and hooks.
4. Book title, synopsis, and first page promise when available.
5. Synopsis only as support, never as a substitute for opening pages.

## Hard Gates

Apply these caps before fine scoring:

- AI文或明显AI润色腔：0分，签约概率0%。
- 不像网文，像散文、设定集、同人资料、剧情说明：最高4分。
- 开篇500字无冲突、无异常、无角色目标：最高6分。
- 主线类型和章节内容分离：最高6分，若只需局部调整可到7分。
- 第一章只铺设定、只写氛围、只讲过去：最高6分。
- 情节能懂但表达混乱、动作因果不清：最高7分。

## 10-Point Scale

Use integer or half scores.

| 分数 | 判断 |
|---:|---|
| 10 | 剧情吸睛、文笔细腻、钩子抓人、情绪到位，大神之资，赶紧投稿争取保底 |
| 9 | 签约概率90%，可搏保底 |
| 8 | 签约概率80%，基本没有问题 |
| 7 | 签约概率50%，需要适当加强 |
| 6 | 离签约还差一口气，需要重修开篇关键处 |
| 5 | 需要扫榜学习同类作品，积累开篇经验 |
| 4及以下 | 需要先理解什么是网文开篇 |
| 0 | AI文，签约概率0% |

## Review Workflow

1. Identify genre promise: male/female, plot-flow/emotion-flow, core market hook.
2. Check first 300-500 words: dialogue/crisis/abnormality, not background or scenery.
3. Test three-act opening: crisis -> key/gold finger/advantage -> reversal/hook.
4. Check wireless-style/platform fit: fast promise, dense爽点, clear short-term goal, low setting burden.
5. Check framework durability: protagonist identity, gold finger/advantage, early goal, big-stage ceiling, repeatable small conflict loop.
6. Check mainline alignment: every early scene must push the declared selling point.
7. Check each chapter: one emotional beat or爽点, one forward plot movement, one next-page reason.
8. Diagnose prose clarity: who acts, why, result, next pressure; flag vague imagery, unclear pronouns, overlong setup, and abstract summaries.
9. Apply AI hard gate and score.
10. Give a revision plan, not only criticism.

## Required Output

Use this structure:

```markdown
**QC结论**
评分：X/10
签约概率：X%
评级：{10/9/8/7/6/5/4/0 对应话术}
一句话判断：...

**主要扣分项**
| 项目 | 扣分 | 证据 | 怎么改 |
|---|---:|---|---|

**七猫开篇专项**
- 书名/简介/黄金一页：
- 前300字：
- 第一章章尾：
- 前三章主线：
- 大框架/小框架：
- 人物记忆点：
- 情绪/爽点：
- 表达清晰度：
- AI味：

**修改优先级**
1. ...
2. ...
3. ...

**可执行改稿方案**
- 第1章：
- 第2章：
- 第3章：

**是否建议继续投**
{继续投 / 修后投 / 重开更划算 / 先扫榜}
```

## Editing Stance

- Be blunt but useful. Do not dilute a 5-6分稿 with encouragement.
- When under 7分, prefer structural surgery over line polishing.
- When the problem is "表达清晰度", point to exact sentence-level causes: subject unclear, action result missing, causality skipped, scene goal absent, metaphor replacing action, or camera order confusing.
- Do not rewrite full chapters unless the user asks. Give opening rewrite samples only for the highest-impact 200-500 words.
- If the user is emotionally hit by rejection, acknowledge briefly, then return to concrete fixes.
