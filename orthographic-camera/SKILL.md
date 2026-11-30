---
name: orthographic-camera
description: >
  Create an orthographic camera whose object size does not change with distance, using OrthographicCamera.
  Use when building CAD, 2D, or measurement views, setting frustumSize / near / far, or unprojecting screen points to world space.
  适用于 CAD / 2D / 测量视图、设置 frustumSize / near / far、把屏幕点反投影到世界空间时。
---

# OrthographicCamera

## 何时用

要平行投影、物体大小不随距离变化时，或做 CAD、2D、测量类场景时，用 `OrthographicCamera`。

## 最小示例

```ts
import { OrthographicCamera } from '@vista3d/core';
const camera: OrthographicCamera = scene.createOrthographicCamera({});
```

## 限制

- 平行投影，物体大小不随距离变化；常用于 CAD、2D 或测量场景。
- 视锥由 `frustumSize` 与视口宽高比决定。
- `frustumSize` 是正交视锥在世界单位下的宽度。
- `near` 默认 `0.1`，`far` 默认 `2000`，二者都是裁剪面距离。
- `screenToWorldPoint(point, out)` 把屏幕空间点反投影到世界空间：`point.z` 是 `[near, far]` 内的深度，结果写入 `out` 并返回它。
- `resize(width, height)` 在画布尺寸变化后刷新像素视口。
- `updateWorldMatrix()` 更新 Three.js 相机的世界矩阵，并通知 transform 监听者。
- `updateProjectionMatrix()` 重建投影矩阵，并通知投影监听者。
- `isOrthographicCamera` 是标记字段，值为 `true`。
