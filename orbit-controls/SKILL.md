---
name: orbit-controls
description: >
  Orbit a camera around a world-space target with mouse, touch, and arrow keys using OrbitControls.
  Use when adding orbit interaction to an orthographic or perspective camera, or when controlling the orbit target and zoom programmatically.
  适用于给正交或透视相机加轨道交互，或程序化控制环绕目标与缩放时。
---

# OrbitControls

## 何时用

要让用户绕某个世界坐标点旋转、平移、推拉相机时，用 `OrbitControls`。

## 最小示例

```ts
import { OrbitControls } from '@vista3d/core';
const camera = scene.createPerspectiveCamera({});
camera.entity.addComponent(OrbitControls, {
    enableDamping: false,
    autoRotate: false
});
```

## 限制

- 必须挂在已有相机的实体上：`OrbitControls` 依赖 `OrthographicCamera` 或 `PerspectiveCamera`，二者都没有时 `addComponent` 会抛错。
- 球面轨道围绕世界空间的 `OrbitControls.target`，支持平移与推拉。
- 指针、滚轮与方向键来自 `Controls`；单指触摸旋转（或平移），双指触摸推拉与平移。
- 正交相机推拉的是 `OrthographicCamera.frustumSize`。
- 相对中心平移会带动 `target` 一起移动。
- `focus` 是保留方法，当前为空操作。
- `enableDamping` 需要每帧的 `OrbitControls.onUpdate` 才能生效。
- `dampingFactor` 仅在 `enableDamping` 为 true 时使用，取值 `(0, 1]`，默认 `0.05`。
- `autoRotateSpeed` 为 `2` 时，60 fps 下 30 秒转一圈。
- `target` 是世界坐标点，构造时会被拷贝。
- `minPolarAngle` / `maxPolarAngle` 以弧度计，取值 `[0, π]`，默认 `0` 与 `Math.PI`。
- 透视相机的距离范围用 `minDistance`（默认 `0`）/ `maxDistance`（默认 `Infinity`）；正交相机用 `minFrustumSize`（默认 `0`）/ `maxFrustumSize`（默认 `Infinity`）。
- `screenSpacePanning` 为 `true` 时在相机屏幕空间平移，否则沿世界上平面平移，默认 `true`。
- `keyPanSpeed` 是每次按键的平移像素，默认 `7`。
