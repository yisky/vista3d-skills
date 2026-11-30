---
name: command-group
description: >
  Treat several commands as one undoable entry with CommandGroup.
  Use when grouping edits into one history step, or rolling back a partially applied group on failure.
  适用于把多个编辑合并成一条历史记录、或在组内失败时回滚已完成步骤时。
---

# CommandGroup

## 何时用

要把多个命令当作一条历史记录执行与撤销时，用 `CommandGroup`。

## 最小示例

```ts
import { CommandGroup } from '@vista3d/core';
const group = new CommandGroup();
group.add(cmdA);
group.add(cmdB);
group.redo();
```

## 限制

- `redo` 按添加顺序执行子命令；`undo` 按相反顺序撤销。
- 子命令抛错时，本组已完成的步骤会先回滚，然后重新抛出该错误。
- 构造时可以传初始子命令数组 `new CommandGroup([cmdA, cmdB])`，之后再 `add` 追加。
- `add` 应在 `execute` / `record` 之前完成，组应当在交给历史栈前组装好。
- 继承 `Command`，因此可以被 `CommandHistory` 当作单个命令处理。
