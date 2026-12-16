---
name: ssf-node
description: >
  Add screen-space height fog with SSFNode.
  Use when blending exponential height fog and directional scattering into a WebGPU scene color using depth.
  适用于在 WebGPU 管线中按深度把指数高度雾与方向散射混入场景颜色时。
---

# SSFNode

## 何时用

要把指数高度雾叠进场景颜色时，用 `SSFNode`。

## 最小示例

```ts
import { SSFNode } from '@vista3d/core';
const node = new SSFNode(colorNode, depthNode, camera);
```

## 限制

- 是 TSL `Node`。接到 `ScriptableSceneRenderer` 的 `output`。需要 WebGPU 引擎。本身不创建 scene pass。
- 颜色和深度由调用方提供。
- `camera` 必须是场景相机；全屏 pass 的正交相机无法重建世界位置。运行时改引用。
- `enabled` 默认 `true`，关闭时输出颜色 node。
- `fogColor` 是线性工作色，默认 `(1, 1, 1)`。`fogMaxOpacity` 默认 `1`，透射率不低于 `1 - fogMaxOpacity`。`fogDensity` 默认 `0.02`。`fogHeight` 默认 `10`。`fogHeightFalloff` 默认 `0.25`，`0` 是均匀雾。`fogStartDistance` 默认 `0`。
- `noiseStrength` 默认 `0.1`。`noiseScale` 默认 `0.01`。`noiseSpeed` 默认 `(0, 0)`。
- `inscatteringLightDirection` 默认 `(0, 0, 0)`，直射向下为 `(0, -1, 0)`。`directionalInscatteringColor` 默认 `(1, 1, 1)`。`directionalInscatteringExponent` 默认 `8`。`directionalInscatteringStartDistance` 默认 `0`。
- `setup` 按渲染器对数深度标志展开深度；颜色或深度 node 变了才需要重建，矩阵 uniform 只更新值。`updateBefore` 由 node system 每帧在渲染前调用，不读传入 frame 的字段。
