# Leo's Agent Skills

Personal agent skills packaged for the `skills` CLI.

## Install

List available skills:

```bash
npx skills@latest add strutter0816/skills --list
```

Install all compatible skills for Codex:

```bash
npx skills@latest add strutter0816/skills -a codex -g
```

Install one skill:

```bash
npx skills@latest add strutter0816/skills --skill tdd -a codex -g
```

## Contents

Skills live under `skills/<skill-name>/SKILL.md`.

This repository excludes local/system-bound skills such as Chronicle and bundled system skills.

## License

Some skills include their own license files. If a skill folder has a license, that license applies to that skill. Other skills are published here as personal skill material unless a license is added later.
