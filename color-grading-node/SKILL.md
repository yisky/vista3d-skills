---
name: color-grading-node
description: >
  Grade color with warmth, saturation, contrast, and vignette using ColorGradingNode.
  Use when applying a final linear-HDR color grade and mounting it as the WebGPU scene renderer output.
  适用于在 WebGPU 管线中做线性 HDR 调色，并作为场景渲染器输出时。
---

# ColorGradingNode

## 何时用

要在 WebGPU 管线里对场景颜色做暖色、饱和度、对比度与暗角调色时，用 `ColorGradingNode`。

## 最小示例

```ts
import { pass } from 'three/tsl';
import { colorGrading, ScriptableSceneRenderer } from '@vista3d/core';

const scenePass = pass(scene.native, camera.native);
const node = colorGrading(scenePass.getTextureNode());

node.warmth.value = 0.02;
node.saturation.value = 1.06;
node.contrast.value = 1.04;
node.vignette.value = 0.28;

scene.sceneRenderer = new ScriptableSceneRenderer(engine, { output: node });
```

## 限制

- 是 TSL `Node`，作为 `ScriptableSceneRenderer` 的 `output` 使用；需要 WebGPU 引擎，且本身不创建 scene pass。
- `colorNode` 由调用方提供，通常来自 `pass(scene.native, camera.native).getTextureNode()`。
- 输入、输出都在线性 HDR，放在 tone mapping 之前；`outputColorTransform` 默认 `true`，由管线完成后续色调映射与编码。
- `warmth` 默认 `0.02`：大于 `0` 抬高红色、压低蓝色；小于 `0` 偏冷。
- `saturation` 默认 `1.06`，`1` 表示原始饱和度。
- `contrast` 默认 `1.04`，围绕中灰 `0.18` 做幂曲线。
- `vignette` 默认 `0.28`，`0` 关闭暗角。
- 每个参数都通过 `UniformNode` 的 `.value` 在运行期修改。
- `setup` 由 TSL node system 调用，不要手动调；输出保留 alpha。
