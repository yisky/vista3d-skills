---
name: perspective-camera
description: >
  Create a perspective camera for near-large / far-small 3D views with PerspectiveCamera.
  Use when adding a perspective camera to a scene, setting fov / near / far, or unprojecting screen points to world space.
  适用于创建透视相机、设置 fov / near / far、把屏幕点反投影到世界空间时。
---

# PerspectiveCamera

## 何时用

要用近大远小的透视投影看场景，或调整视角范围、把屏幕坐标换算到世界坐标时，用 `PerspectiveCamera`。

## 最小示例

```ts
import { PerspectiveCamera } from '@vista3d/core';
const camera: PerspectiveCamera = scene.createPerspectiveCamera({});
```

## 限制

- 透视投影模拟近大远小，是多数 3D 场景的默认相机。
- 视锥由垂直 FOV、宽高比与 near/far 裁剪面定义。
- `fov` 是垂直视场角，单位为度，默认 `45`。
- `near` 默认 `0.1`，`far` 默认 `2000`，二者都是裁剪面距离。
- `aspect` 是只读的宽高比（宽 / 高）。
- `screenToWorldPoint(point, out)` 把一个屏幕空间点反投影到世界空间：`point.z` 是 `[near, far]` 内的深度，结果写入 `out` 并返回它。
- `resize(width, height)` 在画布尺寸变化后刷新像素视口。
- `updateWorldMatrix()` 更新 Three.js 相机的世界矩阵，并通知 transform 监听者。
- `updateProjectionMatrix()` 重建投影矩阵，并通知投影监听者。
- `isPerspectiveCamera` 是标记字段，值为 `true`。
