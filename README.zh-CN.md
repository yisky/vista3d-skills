# vista3d skills

[English](./README.md)

vista3d SDK 的 Agent Skill。有篇的公开类型一篇一个目录。Skill 被载入后必须能独立回答用法。

## 布局

```text
skills/<skill-name>/SKILL.md
```

- 目录名与 frontmatter 里的 `name` 一致
- 不要在 `skills/` 根目录放单文件 `SKILL.md`

把本目录当作 Agent 的 skill 根（例如 Cursor 指向 `skills/`）。
