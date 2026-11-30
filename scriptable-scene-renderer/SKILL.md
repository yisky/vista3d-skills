---
name: scriptable-scene-renderer
description: >
  Render a scene through a caller-supplied RenderPipeline output node with ScriptableSceneRenderer.
  Use when owning the output node graph, wiring before/after camera callbacks, or running on WebGPU.
  适用于自己掌管输出节点图、挂前后置相机回调、在 WebGPU 上渲染时。
---

# ScriptableSceneRenderer

## 何时用

要自己掌管输出节点图、或用 `beforeRender` / `afterRender` 在每次相机绘制前后插入逻辑时，用 `ScriptableSceneRenderer`。

## 最小示例

```ts
import { ScriptableSceneRenderer } from '@vista3d/core';
const sceneRenderer = new ScriptableSceneRenderer(engine);
```

## 限制

- 需要 WebGPU 引擎。
- 渲染图由调用方提供，这个渲染器不创建 pass：输出节点通过 `params.output` 传入（对应 `RenderPipeline.outputNode`），省略时 `RenderPipeline` 使用它自己的默认输出节点。
- `outputColorTransform` 默认 `true`，表示管线应用默认的色调映射与颜色空间转换；设为 `false` 用于让节点在色调映射之后运行并自行处理颜色变换。
- `output` 与 `outputColorTransform` 是只写 setter，没有对应 getter；要改值直接赋值。
- `beforeRender` 在每次相机绘制前调用，`afterRender` 在之后调用；两者都接收当前 three.js 场景与相机。`beforeRender` 只在场景或相机会在运行时变化时才需要。
- 每个激活相机运行一次管线。
- `dispose()` 会释放渲染管线并从引擎注销。