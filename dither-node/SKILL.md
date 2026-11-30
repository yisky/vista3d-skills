---
name: dither-node
description: >
  Break banding with about ±1/255 dither using DitherNode.
  Use when adding dither after tone mapping and encoding, before quantization, in a WebGPU scene renderer output.
  适用于在 WebGPU 管线中、色调映射与编码之后加入抖动，量化前消除渐变条带时。
---

# DitherNode

## 何时用

要在显示编码后的画面上加入约 `±1/255` 的抖动、打散渐变条带时，用 `DitherNode`。

## 最小示例

```ts
import { pass, renderOutput } from 'three/tsl';
import { dither, ScriptableSceneRenderer } from '@vista3d/core';

const scenePass = pass(scene.native, camera.native);
const ldr = renderOutput(scenePass.getTextureNode());
const node = dither(ldr);

scene.sceneRenderer = new ScriptableSceneRenderer(engine, {
    output: node,
    outputColorTransform: false
});
```

## 限制

- 是 TSL `Node`，作为 `ScriptableSceneRenderer` 的 `output` 使用；需要 WebGPU 引擎，且本身不创建 scene pass。
- 输入必须已经完成色调映射并编码到大约 `0..1`；本管线使用 sRGB，通常用 `renderOutput(scenePass.getTextureNode())` 得到。
- 不要把它接在线性 HDR 或 `ColorGradingNode` 之后。
- 独立于调色与输出变换：上游可以是 `renderOutput`、已是 LDR 的图像、已完成 ACES/sRGB 的节点，或 `GrainNode`。
- 通常是 `GrainNode` 之后的最后一步，位于量化之前。
- `outputColorTransform` 要用 `false`；它已经是 LDR，不能再包一层默认输出变换。当该选项为 `true` 时，`renderOutput` 会包住整条效果链，抖动会在编码前应用。
- `setup` 与 `updateBefore` 由 TSL node system 调用，不要手动调；`updateBefore` 每帧递增帧索引，避免抖动冻结。
- 节点只改 `rgb` 并保留 alpha，本身不检查色彩空间。
