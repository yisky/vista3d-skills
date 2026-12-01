---
name: bool-update-flag
description: >
  Track a pending update with BoolUpdateFlag.
  Use when a boolean flag is enough to signal that a consumer should refresh on the next pass.
  适用于只需要一个布尔标记来通知消费方下次刷新时。
---

# BoolUpdateFlag

## 何时用

要一个在 dispatch 后置为 true 的布尔更新标记时，用 `BoolUpdateFlag`。

## 最小示例

```ts
import { BoolUpdateFlag } from '@vista3d/core';
const flag = new BoolUpdateFlag();
flag.dispatch();
const pending = flag.flag;
```

## 限制

- 布尔更新标记，dispatch 后 `flag` 变为 `true`。
- `flag` 默认就是 `true`。
- `dispatch(bit?, message?)` 只把 `flag` 置为 `true`；`bit` 与 `message` 不参与逻辑。
- 继承 `UpdateFlag`：`flagManagers` 是当前持有它的管理器数组。
- `clearFromManager()` 从所有管理器解绑并清空管理器列表；`destroy()` 解绑并释放列表引用。
