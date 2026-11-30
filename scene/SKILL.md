---
name: scene
description: >
  Create a scene that owns a root entity, cameras, background, environment, fog, and command history.
  Use when constructing a Scene, assigning a SceneRenderer, loading glTF models, or picking entities.
  适用于创建 Scene、挂载 SceneRenderer、加载 glTF 模型、拾取实体时。
---

# Scene

## 何时用

要建立场景容器、管理相机与背景、加载 glTF 模型，或用 `pick` / `boxSelect` 拾取实体时，用 `Scene`。

## 最小示例

```ts
import { Scene } from '@vista3d/core';
const scene = new Scene(engine);
```

## 限制

- 渲染需要 `sceneRenderer` 已赋值：`render()` 只在 assigned 时通过它渲染一帧。赋值后引擎会在帧循环里对激活场景自动调用 `render()`，不需要调用方手动调。
- `setBackground` 只在不同类型之间切换；同类型调用是 no-op，改参数要直接改 `background` 上的属性。
- `loadInstancedGLTF` 在资源含动画、骨骼或已有 `InstancedMesh` 时抛错。
- 未指定主相机时，`mainCamera` 返回第一个激活相机。
- `autoUpdateRelativeCenter` 只在 `coordinateSystem` 有有效的相对中心时才生效。
- `addPicker` 对同一构造函数重复注册会抛错。
- 拾取只覆盖 `queryMask` 不是 `QueryMask.NONE` 的渲染器；`pick` / `boxSelect` 都要求有相机（参数或 `mainCamera`）。
- `dispose()` 会停用场景并释放自有资源，包括命令历史。