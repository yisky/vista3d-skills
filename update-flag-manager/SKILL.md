---
name: update-flag-manager
description: >
  Manage update flags and dispatch listeners with UpdateFlagManager.
  Use when grouping dirty flags, notifying listeners, or dispatching one update to many consumers.
  适用于管理一组更新标记、通知监听器、或把一次更新分发给多个消费方时。
---

# UpdateFlagManager

## 何时用

要持有一组 `UpdateFlag` 和监听器，并在一次 dispatch 中通知它们时，用 `UpdateFlagManager`。

## 最小示例

```ts
import { BoolUpdateFlag, UpdateFlagManager } from '@vista3d/core';
const manager = new UpdateFlagManager();
const flag = manager.createFlag(BoolUpdateFlag);
manager.dispatch();
```

## 限制

- 持有 `UpdateFlag` 集合与可选监听器，dispatch 时向两者发送 dirty 通知。
- `updateFlags` 是公开数组，保存当前管理的 flag。
- `createFlag(type)` 创建给定类型的 flag、注册到管理器并返回。
- `addFlag(flag)` 注册 flag，并把管理器写入 `flag.flagManagers`。
- `removeFlag(flag)` 从管理器中移除，并删除 `flag.flagManagers` 里的反向链接。
- `addListener(listener)` / `removeListener(listener)` 增删 dispatch 监听器。
- `dispatch(type?, message?)` 先按逆序调用所有 flag 的 `dispatch`，再按逆序调用所有监听器。
- `clear()` 对每个 flag 调用 `clearFromManager()`，并清空 flag 数组与监听器数组。
