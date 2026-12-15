---
name: light-shaft-node
description: >
  Composite volumetric light shafts with LightShaftNode.
  Use when ray-marching a directional shadow map into scene color, binding a shadow, or assigning the node as ScriptableSceneRenderer output.
  适用于按阴影图给场景颜色叠体积光柱、绑定阴影、或接到 ScriptableSceneRenderer 输出时。
---

# LightShaftNode

## 何时用

要把方向光阴影叠进场景颜色、做成体积光柱时，用 `LightShaftNode`。

## 最小示例

```ts
import { LightShaftNode } from '@vista3d/core';
const node = new LightShaftNode(colorNode, depthNode);
node.dispose();
```

## 限制

- 是 TSL `Node`。接到 `ScriptableSceneRenderer` 的 `output`。需要 WebGPU 引擎。本身不创建 scene pass。
- 颜色和深度由调用方提供。不接收灯光组件。阴影深度和世界到阴影矩阵用 `bindShadow`。
- 相机矩阵必须绑场景相机；全屏 pass 的正交相机无法重建世界位置。`cameraWorldMatrix` 按引用绑到相机 `matrixWorld`；`cameraProjectionMatrixInverse` 按引用绑到 `projectionMatrixInverse`。
- `toLightDirection` 指向光源（与照射方向相反），每帧写 `.value`。默认 `(0, 1, 0)`。`lightColor` 是线性光色，每帧写 `.value`。默认 `(1, 1, 1)`。散射不乘单独的灯光 intensity。
- `enabled` 默认 `true`，关闭时输出颜色 node。`density` 默认 `0.15`。`scatterGain` 默认 `1`，乘在散射项上，不乘单独的灯光 intensity。`volumeMin` / `volumeMax` 是世界空间 AABB，默认 `(0, 0, 0)`。退化 AABB（min equals max）跳过步进。
- `cameraNear` 用于正交射线原点和对数深度转换，默认 `0.1`。`cameraFar` 用于对数深度转换，默认 `1000`。`isOrthographic` 选择射线原点和对数深度转换，默认 `false`。
- `bindShadow`：深度必须是 comparison 深度纹理；矩阵按引用保留，每帧 copy；阴影视锥外未受光。`unbindShadow` 后步进跳过，直到再次 `bindShadow`。
- `setup` 按渲染器对数深度标志展开深度；颜色或深度 node 变了才需要重建，矩阵 uniform 只更新值。`updateBefore` 由 node system 每帧在渲染前调用。
- `dispose()` 释放内部 dummy 阴影深度纹理。
