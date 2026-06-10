# Publishing Checklist

## Before Publishing

- Review `README.md`.
- Review `docs/SPEC.md`.
- Confirm all examples are fictional.
- Confirm no real dossiers are included.
- Confirm `duxinshu-dossiers/` is ignored by `.gitignore`.
- Confirm `.DS_Store` and local editor files are not included.

## Suggested GitHub Setup

```bash
cd duxinshu-skill
git init
git add .
git commit -m "Initial release of duxinshu skill"
git branch -M main
git remote add origin git@github.com:<your-name>/duxinshu-skill.git
git push -u origin main
```

## Release Notes

Suggested release tag:

```text
v0.4.0
```

Suggested release title:

```text
读心术 Skill v0.4.0
```

Suggested release description:

```markdown
First public release of 读心术, an evidence-based relationship intent and risk analysis skill for Codex, Claude Code, and Trae.

Includes:
- Short default output and expanded evidence-chain mode
- Image/OCR fallback
- Optional person dossiers with explicit user confirmation
- Qualitative relationship trend tags for dossier updates
- Codex, Claude Code, and Trae adapters
- Fictional examples
```

## Sharing Copy

Short Chinese description:

```text
读心术是一个面向 Codex / Claude Code / Trae 的 Agent Skill，用于基于聊天、邮件、图片和行为时间线分析关系意图与风险信号。它不是玄学读心，而是证据分层、风险判断、验证动作和边界保护。
```

Short English description:

```text
Duxinshu is an Agent Skill for Codex, Claude Code, and Trae. It performs evidence-based relationship intent and risk analysis from chats, emails, screenshots, behavior descriptions, and timelines, with short default output, expanded evidence-chain mode, and optional long-term dossiers with qualitative trend tags.
```
