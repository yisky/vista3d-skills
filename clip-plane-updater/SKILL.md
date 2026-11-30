---
name: clip-plane-updater
description: >
  Keep a camera's near/far clip planes in sync with a pluggable estimator using ClipPlaneUpdater.
  Use when a camera must recompute its clip planes as it moves, with a TopDown or TiltedView estimator.
  适用于相机移动时需要动态重算近远裁剪面、搭配 TopDown 或 TiltedView 估计器时。
---

# ClipPlaneUpdater

## 何时用

要让相机在移动或投影变化后自动重算 near/far 时，把 `ClipPlaneUpdater` 挂到已经有相机的实体上。

## 最小示例

`estimator` 必须由调用方预先创建并传入，类型为 `IClipPlaneEstimator`；内置实现如何选型见下方「限制」。

```ts
import { ClipPlaneUpdater } from '@vista3d/core';
const camera = scene.createPerspectiveCamera({});
// estimator 由调用方创建并传入
camera.entity.addComponent(ClipPlaneUpdater, { estimator });
```

## 限制

- 是 ECS `Script`，必须挂在已经有 `Camera` 的实体上。
- `estimator` 必填，负责计算 near/far：俯视用 `TopDownClipPlaneEstimator`，斜视用 `TiltedViewClipPlaneEstimator`。
- 运行期替换 `estimator` 不会标记相机为脏；下一次相机 transform 或 projection 变化才会触发重新估计。
- 相机事件只置脏标记，真正的一次估算放在 `BEFORE_CAMERA_RENDER` 执行；更新器初始就是脏的，所以首帧会估算一次。
- `eventPriority` 默认 `Priority.NORMAL`（=50），高于 LOD 等下游系统的 `Priority.LOW`（=0），因此裁剪面会在这些系统消费投影矩阵之前更新。
- 移除相机之前要先移除更新器。
- `onEnable` 会订阅相机的 `CAMERA_TRANSFORM_CHANGED`、`CAMERA_PROJECTION_CHANGED` 与 `BEFORE_CAMERA_RENDER`；`onDisable` 会全部退订。
