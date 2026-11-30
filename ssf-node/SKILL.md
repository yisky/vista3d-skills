---
name: ssf-node
description: >
  Add screen-space height fog with SSFNode.
  Use when blending exponential height fog and directional scattering into a WebGPU scene color using depth, or binding camera matrices per frame.
  适用于在 WebGPU 管线中按深度把指数高度雾与方向散射混入场景颜色、每帧绑定相机矩阵时。
---

# SSFNode

## 何时用

要在屏幕空间按深度重建世界坐标，并叠加指数高度雾与方向散射时，用 `SSFNode`。

## 最小示例

```ts
import type { PerspectiveCamera } from 'three';
import { pass } from 'three/tsl';
import { ScriptableSceneRenderer, ssf } from '@vista3d/core';

const scenePass = pass(scene.native, camera.native);
const node = ssf(
    scenePass.getTextureNode(),
    scenePass.getTextureNode('depth')
);

scene.sceneRenderer = new ScriptableSceneRenderer(engine, {
    output: node,
    beforeRender: (_, nativeCamera) => {
        node.cameraWorldMatrix.value.copy(nativeCamera.matrixWorld);
        node.cameraProjectionMatrixInverse.value.copy(nativeCamera.projectionMatrixInverse);
        const perspective = nativeCamera as PerspectiveCamera;
        node.cameraNear.value = perspective.near;
        node.cameraFar.value = perspective.far;
    }
});
```

## 限制

- 是 TSL `Node`，作为 `ScriptableSceneRenderer` 的 `output` 使用；需要 WebGPU 引擎，且本身不创建 scene pass。
- `colorNode` 与 `depthNode` 都由调用方提供：颜色用 `scenePass.getTextureNode()`，深度节点用 `scenePass.getTextureNode('depth')`。
- 相机矩阵必须绑定场景相机；全屏 pass 的正交相机无法重建世界坐标。
- 节点不会自己更新相机矩阵，需要在 `beforeRender` 每帧写入 `cameraWorldMatrix`、`cameraProjectionMatrixInverse`、`cameraNear`、`cameraFar`。
- `enabled` 默认 `true`，关闭时直接输出颜色节点。
- 默认值：`fogColor` 为线性工作色彩空间的雾色，`fogMaxOpacity` 为 `1.0`，`fogDensity` 为 `0.02`，`fogHeight` 为 `10.0`，`fogHeightFalloff` 为 `0.25`（`0` 表示均匀雾），`fogStartDistance` 为 `0.0`。
- `noiseStrength` 默认 `0.1`，`noiseScale` 默认 `0.01`，`noiseSpeed` 默认 `(0, 0)`。
- `inscatteringLightDirection` 是方向光传播方向（垂直向下为 `(0, -1, 0)`）；`directionalInscatteringExponent` 默认 `8.0`，`directionalInscatteringStartDistance` 默认 `0.0`。
- `cameraNear` 默认 `0.1`、`cameraFar` 默认 `1000.0`，只在 logarithmic depth buffer 下用于把深度转回透视深度。
- `setup` 由 TSL node system 调用，不要手动调；颜色或深度节点变化时需要重建，矩阵 uniform 只更新值。
