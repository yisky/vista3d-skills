---
name: physical-sky
description: >
  Add a WebGPU physical sky with PhysicalSky.
  Use when attaching a unit-box atmosphere that follows the camera, or assigning an external volume-cloud field.
  适用于挂物理天空、跟随相机的天穹、或绑定外部体积云时。
---

# PhysicalSky

## 何时用

要在 WebGPU 场景里画跟随相机的物理天空时，用 `PhysicalSky`。

## 最小示例

```ts
import { PhysicalSky } from '@vista3d/core';
entity.addComponent(PhysicalSky);
```

## 限制

- 只支持 WebGPU。构造时引擎不是 WebGPU 会抛错。默认 `renderOrder` 是 `RenderOrder.BACKGROUND`。
- `clouds` 在组件外创建；`null` 画晴空。本组件不创建也不释放该实例。
- `coverage`、`windSpeed`、`evolutionSpeed` 先存在本组件，绑上云场后再传过去。
- 写 `sunDirection` / `moonDirection` 会 copy 并归一化；读到的是内部向量。
- `altitude` 是地面以上观察高度（米）。天空视图表用量化的地心距离，不是相机位置。
- 采样天空视图表必须用 `viewHeight` / `viewHeightKm`，不要用相机位置，也不要从 `altitude` 重算。
- `cloudsPanorama` 未绑 `clouds` 时为空。
- `skyIrradiance` 第一次回读前是淡蓝。`sunColor` 第一次辐照回读前是白。
- `starIntensity` 只读；要锁夜晚改 `sunDirection`。
- 不可拾取；`raycast` 恒返回 `undefined`。
- `update` 每 0.25 s 积分辐照；WebGPU 渲染器未初始化前跳过 GPU 工作。
- `beforeCameraRender` 把单位盒子对齐相机，并缩放到远平面的 0.8。
