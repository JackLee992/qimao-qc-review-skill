# qimao-qc-review-skill

七猫 QC 审稿 Codex 技能仓库。

这个技能用于按七猫/免费阅读平台的签约口径审读网文开篇，输出 10 分制评分、签约概率、主要扣分项和可执行改稿方案。重点覆盖：

- 黄金书名、简介、第一页
- 前 300-500 字钩子
- 黄金三章主线、冲突、章尾钩子
- 无线风/免费阅读平台适配
- 大框架和小框架循环
- 人物记忆点
- 文笔与表达清晰度问题
- AI 文和 AI 润色腔识别

## Install

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo JackLee992/qimao-qc-review-skill \
  --path skills/qimao-qc-review
```

After installation, restart Codex if the skill list has not refreshed.

## Validate

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" \
  skills/qimao-qc-review
```

Expected output:

```text
Skill is valid!
```

## Update Workflow

1. Update files under `skills/qimao-qc-review/`.
2. Run the validation command above.
3. Commit and push to GitHub.
4. Reinstall or sync the local copy under `/Users/jacklee/.codex/skills/qimao-qc-review` when needed.
