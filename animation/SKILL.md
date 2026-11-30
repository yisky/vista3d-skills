---
name: animation
description: >
  Drive per-frame animation on an entity with Animation.
  Use when binding an AnimationController to an entity, reading the controller from a loaded glTF, or forwarding frame delta to it.
  适用于给实体绑定动画控制器、从已加载 glTF 读取控制器、把帧间隔转发给它时。
---

# Animation

## 何时用

要把一个 `AnimationController` 绑定到实体，并由引擎每帧驱动它时，用 `Animation`。

## 最小示例

```ts
import { Animation } from '@vista3d/core';
const root = await scene.loadGLTF(url);
const animation = root.getComponent(Animation);
```

glTF 含动画时，`GLTFParser` 会在根实体上自动挂 `Animation`；没有动画片段时不会挂。

## 限制

- 把 `AnimationController` 绑定到实体，并驱动逐帧更新。
- 启用时注册到 `ComponentsManager` 的 animation 更新桶；禁用时注销；销毁时调用 controller 的 `destroy()` 并清空引用。
- `update(deltaTime)` 只在组件启用时把帧间隔转发给 controller。
- `controller` 的 setter 替换绑定时，会先解绑旧 controller，但不会销毁它；旧 controller 的生命周期由调用方负责。
- `controller` 的 getter 返回当前绑定的 controller，没有时返回 `undefined`。
- 构造参数 `controller` 必填；手动挂载用 `entity.addComponent(Animation, { controller })`。
- `worldMatrixNeedsUpdate()` 把实体 transform 的世界矩阵标脏，让蒙皮或层级拾取 mixer 写入的结果。
