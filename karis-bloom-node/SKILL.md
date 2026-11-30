---
name: karis-bloom-node
description: >
  Build a Karis-averaged bloom with KarisBloomNode.
  Use when adding bloom to a WebGPU scene color texture, compositing it with scene color, or providing a metering texture for auto exposure.
  适用于在 WebGPU 管线中给场景颜色添加 bloom、与场景色合成、为自动曝光提供测光纹理时。
---

# KarisBloomNode

## 何时用

要从场景颜色纹理生成 bloom，并合成回画面或为自动曝光提供测光纹理时，用 `KarisBloomNode`。

## 最小示例

```ts
import { pass } from 'three/tsl';
import { karisBloom, ScriptableSceneRenderer } from '@vista3d/core';

const scenePass = pass(scene.native, camera.native);
const color = scenePass.getTextureNode();
const bloom = karisBloom(color);
const output = color.add(bloom);

scene.sceneRenderer = new ScriptableSceneRenderer(engine, { output });

// 不再使用时
bloom.dispose();
```

## 限制

- 是 TSL `Node`，作为 `ScriptableSceneRenderer` 的 `output` 使用；需要 WebGPU 引擎，且本身不创建 scene pass。
- 输入 `inputNode` 是调用方提供的场景颜色纹理节点，通常来自 `pass(scene.native, camera.native).getTextureNode()`。
- 采用 Jimenez 2014 的做法：从半分辨率开始做五级降采样，再逐级上采样并加回。
- 第一级使用 Karis 平均，避免单个亮点造成闪烁。
- `setup()` 只输出 bloom 乘以 `bloom` 强度，不含场景颜色；必须先用 `color.add(bloom)` 等方式合成，再作为 `output`。
- `bloom` 默认 `0.05`，通过 `.value` 在运行期修改。
- `meter` 是 1/16 分辨率的等级纹理，供 `AutoExposureNode` 测光使用。
- `updateBefore` 负责执行五级降采样与逐级上采样。
- `setup` 与 `updateBefore` 由 TSL node system 调用，不要手动调。
- 不再使用时调用 `dispose()`，释放内部 RenderTarget 与 pass 材质。
