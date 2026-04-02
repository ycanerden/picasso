# Picasso Skill

`picasso-skill` is a hardline simplification review for bloated products and codebases.

It helps an agent:

- identify the true core product
- inventory feature creep and surface area
- decide what to keep, cut, or consolidate
- produce a decision-complete simplification plan

The source of truth is [SKILL.md](./SKILL.md).

## What it is for

Use Picasso Skill when a repo has grown sideways and needs to get smaller without losing the core.

Typical prompts:

- `picasso mode`
- `simplify this repo`
- `what should we cut`
- `find feature creep`
- `reduce this to the core`

## Package contents

```text
.
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── examples.md
    ├── output-template.md
    └── rubric.md
```

## Install

### Codex

Copy or symlink this folder into your skills directory:

```bash
ln -s /path/to/picasso-skill "${CODEX_HOME:-$HOME/.codex}/skills/picasso-skill"
```

### Claude Code

Put the same folder wherever your Claude Code setup expects reusable skills, then invoke it by name from that environment.

The package is Markdown-first and portable on purpose.

## Notes

- Plan-only in v1. It reviews and writes the cut plan, it does not execute code changes.
- General-purpose. It is not tied to Mesh or any single repo.
- Default stance: if a feature is not clearly core and evidence is weak, cut it.

## License

MIT
