# agent-skills

Agent skills I use day to day. Plain [Agent Skills](https://agentskills.io) (`skills/<name>/SKILL.md`), nothing harness-specific.

## Install

[Pi](https://pi.dev):

```bash
pi install git:github.com/grammeaway/agent-skills
```

Other agents (Claude Code, Codex, Cursor, ...), via the [`skills`](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills add grammeaway/agent-skills
```

## Skills

| Skill | What |
|---|---|
| [`quiz-me`](skills/quiz-me/SKILL.md) | Quizzes you on a codebase or a change, to check and ensure your understanding, and surface where your expectations and the code disagree |

Skills are user-invoked only (`disable-model-invocation: true`), so they cost no context until you call them, e.g. `/skill:quiz-me src/billing` in Pi.

## quiz-me

Point it at a scope and it quizzes you, a few free-text questions per round:

- **Learn**: a path or module. Questions on how the system hangs together.
- **Review**: a commit, range, plan directory, or "this session". Questions on the change, plus the decisions it made that nobody stated.

Add intent docs (a spec, plan, or issue) to the scope and it checks the code against them too. A plan directory that records a baseline commit, such as a [pi-saga](https://github.com/grammeaway/pi-saga) directory, supplies both the range and the intent.

A wrong answer is either a gap in your understanding or a divergence from the code, and the code is as likely to be wrong as you. Divergences you stand by are logged as findings. It ends with a ledger: findings to fix, what you learned, and knowledge missing from the repo's docs.

## License

MIT
