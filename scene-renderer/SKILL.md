---
name: scene-renderer
description: >
  Render a scene's active cameras through the engine backend with SceneRenderer.
  Use when attaching a renderer to Scene.sceneRenderer.
  适用于给 Scene 挂载 SceneRenderer 时。
---

# SceneRenderer

## 何时用

要让引擎把场景画到后端时，用 `SceneRenderer`。

## 最小示例

```ts
import { SceneRenderer } from '@vista3d/core';
const sceneRenderer = new SceneRenderer(engine);
```

## 限制

- 只需要把实例赋给 `Scene.sceneRenderer`：引擎在帧循环里对每个激活场景调用 `Scene.render`，会自动走这个渲染器，不需要调用方手动调。
- 构造时会把自身注册到引擎，`dispose()` 时从引擎注销。
- `renderCameraCore`：`protected renderCameraCore(scene: Scene, camera: Camera, params: RenderParams): void` —— 用引擎渲染器绘制；子类覆盖它以注入后处理或多 pass 路径。
