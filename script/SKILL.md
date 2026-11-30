---
name: script
description: >
  Add per-frame and lifecycle logic to an entity by subclassing Script.
  Use when overriding onUpdate or other lifecycle hooks, or registering a script subclass on an entity.
  适用于继承 Script、覆盖 onUpdate 等生命周期钩子、把脚本子类挂到实体上时。
---

# Script

## 何时用

要给实体加按帧逻辑，或在激活、禁用、销毁时做事，就创建一个 `Script` 子类。

## 最小示例

```ts
import { Script } from '@vista3d/core';
class RotateScript extends Script {
    onUpdate(timeSinceLastFrame: number) {
        this.entity.transform.rotateY(timeSinceLastFrame);
    }
}
entity.addComponent(RotateScript);
```

## 限制

- 用法是继承后覆盖公开钩子（`onAwake` / `onStart` / `onUpdate` 等）。
- 只有被覆盖的方法才会注册到 `ComponentsManager`，避免每帧的空调用。
- 生命周期顺序：`onAwake` → `onEnable` → `onStart` → `onUpdate` / `onLateUpdate` / `onPhysicsUpdate` → `onDisable` → `onDestroy`。
- `onAwake` 只在首次激活时调用一次，位于 `onEnable` 之前；此时实体与场景引用已就绪。
- `onEnable` 每次脚本启用都会调用；首次激活时在 `onAwake` 之后，适合注册与 `onDisable` 配对的监听。
- `onStart` 在首次启用之后、第一次 `onUpdate` 之前只调用一次。
- `onBeforeCameraRender` / `onAfterCameraRender` 每个相机会各触发一次。
- `onPhysicsUpdate` 的节奏独立于渲染帧率，且只在 `onStart` 完成后才运行。
- `onDisable` 时实体与场景仍然有效，可用它与 `onEnable` 配对注销监听。
- `onDestroy` 用于最终的资源清理。
