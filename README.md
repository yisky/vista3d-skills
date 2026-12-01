# vista3d skills

[中文](./README.zh-CN.md)

Agent Skills for the vista3d SDK. One skill per public type that has an article. Each skill must stand alone for usage.

## Layout

```text
skills/<skill-name>/SKILL.md
```

- Directory name equals the skill `name` in frontmatter
- Do not put a lone `SKILL.md` at the `skills/` root

Load this directory as the agent's skill root (for example Cursor pointing at `skills/`).
