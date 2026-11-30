---
name: auto-exposure-node
description: >
  Adapt frame exposure to a target luminance with AutoExposureNode.
  Use when adding automatic eye adaptation in a WebGPU scene renderer, tuning exposure bounds or speeds, and metering with a bloom texture.
  适用于在 WebGPU 管线中做自动曝光、调整曝光上下限与适应速度、用 bloom 纹理测光时。
---

# AutoExposureNode

## 何时用

要按画面测光结果自动调整整帧曝光时，用 `AutoExposureNode`。

## 最小示例

```ts
import { pass } from 'three/tsl';
import { autoExposure, karisBloom, ScriptableSceneRenderer } from '@vista3d/core';

const scenePass = pass(scene.native, camera.native);
const color = scenePass.getTextureNode();
const bloom = karisBloom(color);
const node = autoExposure(color.add(bloom), bloom.meter);

scene.sceneRenderer = new ScriptableSceneRenderer(engine, {
    output: node,
    afterRender: () => node.computeAdapt(engine.renderer)
});
```

## 限制

- 是 TSL `Node`，作为 `ScriptableSceneRenderer` 的 `output` 使用；需要 WebGPU 引擎，且本身不创建 scene pass。
- `colorNode` 由调用方提供，通常是场景颜色节点；`meter` 是测光颜色纹理，优先用 `KarisBloomNode.meter`。
- 用一个因子缩放整帧，使中心加权的对数平均测光亮度逼近 `targetLuminance`。
- 因子晚一帧生效：`updateBefore` 在着色前写时间步；渲染后必须调用 `computeAdapt(renderer)`，例如放在 `ScriptableSceneRenderer` 的 `afterRender` 里。
- 不调用 `computeAdapt` 时因子保持初始值 `1`。
- `enabled` 默认 `1`；只有大于 `0.5` 才运行适应，否则因子保持 `1`。
- `targetLuminance` 默认 `0.25`。
- `minExposure` 默认 `0.6`；`maxExposure` 默认 `6`；太阳在地平线以下时上限额外压到 `2`。
- `brightenSpeed` 默认 `1.6`、`darkenSpeed` 默认 `1.1`，单位是 1/秒。
- `sunDirection` 默认 `(0, 1, 0)`，是世界空间朝向太阳的方向，用来判断夜间。
- 所有效果节点都继承 `Node` 的 `dispose()`；示例里的 `KarisBloomNode` 不再使用时调用 `bloom.dispose()`，它会额外释放自己的 RenderTarget 与 pass 材质。
- `setup` 与 `updateBefore` 由 TSL node system 调用，不要手动调；`updateBefore` 把 `frame.deltaTime` 限制到 `[0, 0.1]` 秒。
