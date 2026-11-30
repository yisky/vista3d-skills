---
name: texture-background
description: >
  Set an equirectangular or cube-map scene background with TextureBackground.
  Use when creating a scene with an image background, loading a background from a URL, or adjusting its blurriness and intensity.
  适用于创建图片背景场景、从 URL 加载背景、调整背景模糊度与强度时。
---

# TextureBackground

## 何时用

要给场景设置 equirectangular 或 cube-map 图片背景时，用 `TextureBackground`。

## 最小示例

```ts
import { BackgroundType, Scene } from '@vista3d/core';
const scene = new Scene(engine, {
    background: {
        type: BackgroundType.TEXTURE,
        params: { map: { url } }
    }
});
```

## 限制

- 支持 equirectangular 纹理与 cube map，通过 three.js 的 `Scene.background` 生效。
- 由 `Scene` 按 `SceneParams.background` 的 `type = BackgroundType.TEXTURE` 创建，`params` 是 `TextureBackgroundParams`。
- `map` 支持三种形式：`Texture` / `CubeTexture` 实例直接使用；`{ url: string, decode?, mapping? }` 异步加载 equirectangular；`{ url: string[] }`（6 面）异步加载 cube map，此时 `mapping` 被忽略。
- URL 形式异步加载，没有完成回调。
- `decode` 默认 `'LDR'`；`mapping` 默认 `EquirectangularReflectionMapping`。
- `blurriness` 默认 `0.0`，越大背景越模糊；`intensity` 默认 `1.0`，越大背景越亮。
- `blurriness` / `intensity` 的 setter 分别映射到 `THREE.Scene.backgroundBlurriness` / `backgroundIntensity`。
- `map` 的 setter 在值为 `defined` 时调用 `updateBackgroundMap`，否则执行 `dispose()`。
- 异步 URL 模式下，纹理由 `ResourceManager` 管理并用 `ResourceRef` 跟踪，`dispose` 时释放。
- `dispose()` 在持有 `mapRef` 时经 `ResourceRef` 释放，否则释放原生背景对象，最后清空 `scene.background`。
