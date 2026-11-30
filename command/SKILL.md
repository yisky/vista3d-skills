---
name: command
description: >
  Define an undoable operation by subclassing Command.
  Use when implementing a redo / undo pair for an edit, or preparing a command for CommandHistory or CommandGroup.
  适用于实现可撤销操作、为重做/撤销写一对逆操作、或把命令交给历史栈与命令组时。
---

# Command

## 何时用

要把一次可撤销的编辑封装成命令、并提供重做与撤销两个方向时，继承 `Command`。

## 最小示例

```ts
import { Command } from '@vista3d/core';
class MoveCommand extends Command {
    redo() {
        // 应用变更
    }
    undo() {
        // 恢复到 redo 之前的状态
    }
}
```

## 限制

- 可撤销命令的抽象基类。
- 子类必须实现一对逆操作：`redo` 应用命令，`undo` 恢复 `redo` 之前的状态。
- 首次执行与后续重新应用都调用 `redo`。
- 抽象类，用继承而不是 `new Command`。
- 通常交给 `CommandHistory` 的 `execute` / `record` 管理，或用 `CommandGroup` 组合成一条历史记录。
