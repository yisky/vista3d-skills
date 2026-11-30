---
name: controls
description: >
  Build a camera controller by subclassing Controls, which dispatches scene pointer, wheel, and keyboard events to protected handlers.
  Use when writing a custom camera controller or overriding an interaction hook.
  适用于自定义相机控制器、覆盖交互钩子时。
---

# Controls

## 何时用

要写自己的相机控制器、按指针或键盘驱动相机时，继承 `Controls`。

## 最小示例

```ts
import { Controls } from '@vista3d/core';
class MyControls extends Controls {
    protected onWheel(event: WheelEvent): boolean {
        // 处理滚轮交互
        return true;
    }
}
entity.addComponent(MyControls);
```

## 限制

- 抽象基类，用继承而不是 `new` / `addComponent(Controls)`。
- 启用与禁用时会自动订阅、退订场景的指针、滚轮与键盘事件，并按受控的优先级分发给对应的 protected 处理器。
- 子类覆盖 `onEnable` / `onDisable` 时必须调用 `super.onEnable()` / `super.onDisable()`。
- 事件处理器是 protected 钩子：`onPointerDown`、`onPointerUp`、`onPointerMove`、`onPointerCancel`、`onWheel`、`onClick`、`onDblClick`、`onKeyDown`、`onKeyUp`、`onContextmenu`。
- 每个处理器返回布尔值，表示是否捕获该事件；基类实现一律返回 `false`（不捕获）。
- `onContextmenu` 会调用 `preventDefault()` 阻止浏览器默认菜单，但仍返回 `false`。
- 事件订阅优先级来自 `ControlsParams.priority`，默认 `Priority.NORMAL`。
