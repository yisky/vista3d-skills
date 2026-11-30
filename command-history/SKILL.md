---
name: command-history
description: >
  Track undo and redo stacks with CommandHistory.
  Use when executing or recording commands, undoing or redoing the latest edit, or listening to history events.
  适用于执行或记录命令、撤销与重做最近一次编辑、监听历史事件时。
---

# CommandHistory

## 何时用

要维护撤销 / 重做历史，并按栈行为执行命令时，用 `CommandHistory`。

## 最小示例

```ts
import { CommandHistory } from '@vista3d/core';
const history = new CommandHistory({ limit: 100 });

history.execute(command);
history.undo();
history.redo();
```

## 限制

- 维护 undo 与 redo 两个栈，继承 `EventDispatcher`。
- `execute` / `record` / `undo` / `redo` / `clear` 成功后都会发出同名事件，载荷是 `CommandHistoryEvent`。
- `limit` 是撤销栈容量，默认 `100`；setter 会把它钳制到至少 `1`，缩小时立即丢弃最旧的溢出条目。
- `canUndo` / `canRedo` 分别表示两个栈是否非空。
- `execute(cmd)` 先调用 `cmd.redo()`，再入撤销栈并清空重做栈；`redo` 抛错时不会入栈。适用于命令尚未改变场景的情况。
- `record(cmd)` 只入栈、不调用 `redo`，并清空重做栈；适用于调用方已经改变了场景、避免重复应用的情况。
- `undo()` 撤销最近一条命令；撤销栈为空时 no-op；`undo` 抛错时两个栈保持原样。
- `redo()` 重做最近一条被撤销的命令；重做栈为空时 no-op；`redo` 抛错时两个栈保持原样。
- `clear()` 清空两个栈并发出 `clear` 事件。
- `dispose()` 丢弃全部记录并清空事件订阅者，但不会发出 `clear` 事件。
