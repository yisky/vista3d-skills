---
name: lens-flare-node
description: >
  Add sun ghosts, chromatic rings, and starburst with LensFlareNode.
  Use when rendering lens flare from a WebGPU scene sun, blending it with depth-aware visibility, or including cloud transmittance.
  适用于在 WebGPU 管线中根据场景太阳渲染镜头光晕、按深度可见性混合、计入云层透射率时。
---

# LensFlareNode

## 何时用

要把太阳的鬼影、色环与星芒叠加到场景颜色上时，用 `LensFlareNode`。

## 最小示例

```ts
import { Color, Vector3 } from 'three';
import { pass } from 'three/tsl';
import { lensFlare, ScriptableSceneRenderer } from '@vista3d/core';

const sunDirection = new Vector3(0, 1, 0);
const sunColor = new Color(1, 1, 1);
let sunIntensity = 0; // 每帧按实际太阳亮度更新

const scenePass = pass(scene.native, camera.native);
const node = lensFlare(
    scenePass.getTextureNode(),
    scenePass.getTexture('depth'),
    camera
);

scene.sceneRenderer = new ScriptableSceneRenderer(engine, {
    output: node,
    beforeRender: () => {
        node.sunDirection.value.copy(sunDirection);
        node.sunColor.value.copy(sunColor);
        node.sunIntensity.value = sunIntensity;
    },
    afterRender: () => node.computeVisibility(engine.renderer)
});
```

## 限制

- 是 TSL `Node`，作为 `ScriptableSceneRenderer` 的 `output` 使用；需要 WebGPU 引擎，且本身不创建 scene pass。
- `colorNode` 由调用方提供；`depth` 是场景深度纹理，通常用 `scenePass.getTexture('depth')` 取得。
- `camera` 必须是场景的透视相机；后处理的全屏正交相机无法投影太阳；运行期可以更换这个引用。
- 可见性读取场景深度；存在云层时再乘以云层透射率，`clouds` 缺省时跳过。
- 可见性晚一帧生效：`updateBefore` 在着色前写太阳屏幕位置；渲染后必须调用 `computeVisibility(renderer)`，例如放在 `ScriptableSceneRenderer` 的 `afterRender` 里。
- `strength` 默认 `1`，控制整体强度。
- `sunDirection` 默认 `(0, 1, 0)`、`sunColor` 默认白色、`sunIntensity` 默认 `0`；三者都要每帧写 `.value`，`sunIntensity` 在太阳落到地平线以下时趋近 `0`，光晕随之淡出。
- `setup` 与 `updateBefore` 由 TSL node system 调用，不要手动调。
