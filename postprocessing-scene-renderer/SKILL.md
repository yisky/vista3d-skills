---
name: postprocessing-scene-renderer
description: >
  Render WebGL post-processing effects with PostprocessingSceneRenderer.
  Use when adding effects or passes to a scene renderer, enabling a normal pass, or resizing the effect composer.
  适用于给场景渲染器添加后处理 effect 或 pass、启用 normal pass、调整 composer 尺寸时。
---

# PostprocessingSceneRenderer

## 何时用

要在 WebGL 引擎里给场景加后处理效果（如模糊、锐化、抗锯齿）时，用 `PostprocessingSceneRenderer`。

## 最小示例

```ts
import { PostprocessingSceneRenderer } from '@vista3d/postprocessing';

const renderer = new PostprocessingSceneRenderer(engine, { multisampling: 4 });
scene.sceneRenderer = renderer;

renderer.addEffect(effect);
```

## 限制

- WebGL 后处理场景渲染器；不支持 WebGPU 引擎，构造时会抛错。
- `composer` 是公开只读的 `EffectComposer`，渲染器内部用它组织 pass。
- 构造参数与默认值：`depthBuffer` 为 `true`、`stencilBuffer` 为 `false`、`multisampling` 为 `4`、`frameBufferType` 为 `HalfFloatType`、`normalPass` 为 `false`。
- `addEffect(effect | effect[], dithering = false)` 为每个 effect 创建 `EffectPass`；相邻且不支持 convolution 的 effect 会合并到同一个 pass。
- 某个 effect 需要 NormalPass 时，必须先开启 `normalPass`，否则 `addEffect` 抛错。
- `addPass(pass | pass[])` 会把当前的 `mainScene` / `mainCamera` 写到每个 pass 上；首次合成前它们仍是 `null`，所以最好在场景至少渲染过一次后再加 pass，或接受 pass 初始拿到 `null`。
- `setSize(width, height)` 会同时更新基类尺寸与 composer 尺寸。
- `dispose()` 会释放基类资源、composer 与 offscreen pass，并清空内部引用。
