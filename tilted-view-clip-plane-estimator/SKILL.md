---
name: tilted-view-clip-plane-estimator
description: >
  Compute camera near/far clip distances for a tilted view with TiltedViewClipPlaneEstimator.
  Use when a perspective camera has a non-zero pitch and clip planes should account for the tilted frustum and scene pick distance.
  适用于透视相机存在明显俯仰、需要按倾斜视锥与场景拾取距离计算近远裁剪面时。
---

# TiltedViewClipPlaneEstimator

## 何时用

相机不再垂直向下、存在非零俯仰角，要按倾斜视锥算出 near/far 时，用 `TiltedViewClipPlaneEstimator`。

## 最小示例

```ts
import { TiltedViewClipPlaneEstimator } from '@vista3d/core';
const estimator = new TiltedViewClipPlaneEstimator();
```

## 限制

- 必须配 `PerspectiveCamera`：内部依赖 `native.fov`，传 `OrthographicCamera` 会抛错。
- 用于非零倾斜视角，例如矿区斜拍、GIS 斜视漫游。
- near/far 的计算方式是先把视锥上下边缘投到地面、求斜距，再投影回视线方向；不是 TopDown 的垂直高程偏移。
- far 的上限取自场景拾取距离乘 `farMaxRatio`，不是相机高度乘 `farMaxRatio`。
- `queryMask` 控制参与场景拾取的对象，默认 `QueryMask.EVERYTHING`。
- 渲染器自身的 `Renderer.queryMask` 必须非零且与 `queryMask` 相交；`Renderer.queryMask` 的默认值是 `QueryMask.NONE`，未设置时不会参与拾取。
- 继承的高程参数：`minElevation` 是相对 `y=0` 平面的场景最低高程，默认 `0.0` 即海平面，负值会把 far 推到地面以下；`maxElevation` 是场景最高高程，通常是最高建筑或地形。
- 高程参数的 setter 会维持 `minElevation <= maxElevation`：改 `minElevation` 超过当前最大值会一并抬高它，改 `maxElevation` 低于当前最小值会一并降低它。
- 继承的约束参数：`nearMin` 默认 `1.0`，必须大于 `0`；`nearFarMarginRatio` 默认 `0.5`，必须大于等于 `0`，`0` 关闭强制间隙，推荐 `0.05`；`farMaxRatio` 默认 `6.0`，必须大于 `1.0`。
- `onUpdateElevationRange` 是可选回调，提供后每次 `estimate` 都优先用它，而不是构造参数或 setter 设的静态高程。
- 视锥边缘角会钳制在 `[-π/2+ε, π/2-ε]`，避免视线与地面平行时除零。
- `estimate(camera)` 返回 `{ near, far, minNear, maxFar }`。
