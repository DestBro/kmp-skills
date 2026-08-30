# KMP Skills

A public collection of reusable agent skills for Kotlin Multiplatform projects. Each skill is self-contained in its own directory beneath `skills/` and can be installed or reused independently.

## Available Skills

| Skill | Purpose | Platforms |
| --- | --- | --- |
| [`mr-ui-evidence`](skills/mr-ui-evidence/SKILL.md) | Reviews local UI changes, groups them into user-visible journeys, captures focused evidence screenshots, and can post a concise evidence comment to a GitHub pull request. | Android by default; iOS Simulator only when explicitly requested. |

## Repository Layout

```text
skills/
└── <skill-name>/
    └── SKILL.md
```

Keep each skill package independent. Place only skill-specific resources in its directory, using `scripts/`, `references/`, or `templates/` only when they are genuinely needed.

## Adding a Skill

Create a kebab-case directory under `skills/`. Include a `SKILL.md` with YAML frontmatter declaring a clear `name` and a trigger-focused `description`. Validate the package before committing, and avoid adding generated artifacts or credentials.

For changes to existing skills, keep instructions concise, preserve platform-specific safety boundaries, and validate the updated package before publishing.
