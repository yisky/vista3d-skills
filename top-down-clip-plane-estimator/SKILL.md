---
name: top-down-clip-plane-estimator
description: >
  Compute camera near/far clip distances for a top-down view with TopDownClipPlaneEstimator.
  Use when the camera looks straight down and clip planes should follow camera height and scene elevation.
  适用于俯视相机按相机高度与场景高程动态计算近远裁剪面时。
---

# TopDownClipPlaneEstimator

## 何时用

相机垂直向下俯视场景，要按相机离地高度与场景高程范围算出 near/far 时，用 `TopDownClipPlaneEstimator`。

## 最小示例

```ts
import { TopDownClipPlaneEstimator } from '@vista3d/core';
const estimator = new TopDownClipPlaneEstimator();
```

## 限制

- 假定视线垂直向下，场景空间里的相机 Y 坐标就是到 `y=0` 平面的距离。
- 场景高程由 `[minElevation, maxElevation]` 描述：`minElevation` 决定 far 下界，`maxElevation` 决定 near 上界。
- 相机有明显倾斜时应改用 `TiltedViewClipPlaneEstimator`。
- 构造参数默认：`minElevation` 为 `0.0`、`maxElevation` 为 `EARTH_MAX_BUILDING_HEIGHT`、`nearMin` 为 `1.0`、`nearFarMarginRatio` 为 `0.5`、`farMaxRatio` 为 `6.0`。
- `minElevation` 是相对 `y=0` 平面的场景最低高程，默认 `0.0` 即海平面；负值会把 far 面推到地面以下（例如沟槽）。其 setter 会维持 `maxElevation >= minElevation`：新值超过当前最大高程时，会一并抬高最大高程。
- `maxElevation` 是场景最高高程，通常是最高建筑或地形的高度。其 setter 会维持 `minElevation <= maxElevation`：新值低于当前最小高程时，会一并降低最小高程。
- `nearMin` 必须大于 `0`。
- `nearFarMarginRatio` 必须大于等于 `0`；`0` 关闭强制间隙，推荐 `0.05`。
- `farMaxRatio` 必须大于 `1.0`，否则 far 面到不了地面。
- `onUpdateElevationRange` 是可选回调，提供后每次 `estimate` 都优先用它，而不是构造参数或 setter 设的静态值。
- `estimate(camera)` 返回 `{ near, far, minNear, maxFar }`：`near` / `far` 由 `ClipPlaneUpdater` 写入相机，`minNear` 给调用方做额外下限检查，`maxFar` 覆盖完整范围。
