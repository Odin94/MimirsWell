# Mimir's Well

A personal collection of self-written skills for Codex and Claude Code.

## Layout

```text
.
├── docs/                  Repository documentation
├── scripts/               Skill-linking helpers
└── skills/
    └── engineering/
        ├── babysit/
        ├── be-stack/
        ├── bugfix/
        ├── code-design/
        ├── design/
        ├── fe-stack/
        ├── loop/
        ├── odyssey/
        ├── review/
        └── trusted-ai-people/
```

Say “babysit this PR” or simply “babysit” to activate `babysit` for the current work. The `design` skill can activate automatically when making UI design changes or building frontends that involve visual design. All other skills are manual-only. To invoke any skill explicitly, prefix its name with `$` in Codex or `/` in Claude Code, as in `$trusted-ai-people` or `/trusted-ai-people`.

- **Babysit** follows a PR through local checks, CI, and review, merges it when green unless told otherwise, and watches any resulting deployment.
- **Bugfix:** Gather evidence, reproduce a bug locally, identify its root cause, implement and independently review a fix, validate it, open a PR, and update its ticket when accessible.
- **Loop:** Implement, verify, and resolve material findings in a bounded subagent review.
- **Odyssey:** Plan large changes through code-informed questions, a shared goal and glossary, and ordered task files that track progress across fresh implementation threads.
- **Review:** Independently review completed changes with a fresh subagent, validate and fix findings, address PR comments, and merge when CI is green and repository requirements are met.
- **Trusted AI People:** Prioritize Odin's preferred sources for LLM, AI, and agentic development.

## Link the skills

The scripts create symbolic links and are safe to run repeatedly. They refuse to replace an existing file or a link to a different source.

```bash
./scripts/link-codex.sh
./scripts/link-claude.sh
```

By default, Codex skills are linked into `${CODEX_HOME:-$HOME/.codex}/skills` and Claude Code skills into `${CLAUDE_CONFIG_DIR:-$HOME/.claude}/skills`. Pass a directory as the first argument to either script to use a custom destination:

```bash
./scripts/link-codex.sh /path/to/codex/skills
./scripts/link-claude.sh /path/to/claude/skills
```

See [Adding a skill](docs/adding-a-skill.md) for the repository conventions.

## TODOs:

- Add something for doing cool rumbl-y effects and particles / emoji bounces like https://haptics.lochie.me
- Add something for floating-up text info and hover tooltips?
- Add something for error text appearing right at the place of error (like progeny has)?
- Add something for cozy designs

## Credits

- I take inspiration from [Emil Kowalski](https://github.com/emilkowalski/skills/tree/main), Matt Pocock
