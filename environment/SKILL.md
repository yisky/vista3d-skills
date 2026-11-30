---
name: environment
description: >
  Configure image-based lighting through the scene environment with Environment.
  Use when setting an IBL environment map, adjusting environment intensity or rotation, or replacing the map at runtime.
  适用于设置 IBL 环境贴图、调整环境强度或旋转、运行期替换环境贴图时。
---

# Environment

## 何时用

要给场景设置基于图像的光照（IBL）环境贴图，或调整环境强度与旋转时，用 `Environment`。

## 最小示例

```ts
import { Scene } from '@vista3d/core';
const scene = new Scene(engine, {
    environment: { map: { url } }
});
```

## 限制

- 管理 three.js 的 `scene.environment` 及相关参数。
- `Scene` 会构造它并以 `scene.environment` 暴露；不要自己构造。
- 设置 HDR 环境贴图会为 PBR 材质启用 IBL（环境反射与漫反射光照）。
- `intensity`、`rotation` 与 `map` 都可以在运行期修改。
- `map` 支持三种形式：`Texture` / `CubeTexture` 实例直接使用；`{ url: string, decode?, mapping? }` 异步加载 equirectangular；`{ url: string[] }`（6 面）异步加载 cube map，此时 `mapping` 被忽略。
- `decode` 默认 `'HDR'`；`mapping` 默认 `EquirectangularReflectionMapping`。
- `intensity` 默认 `1.0`，`rotation` 默认 `Euler(0, 0, 0)`。
- `intensity` / `rotation` 的 setter 分别映射到 `THREE.Scene.environmentIntensity` / `environmentRotation`。
- `map` 的 setter 在值为 `defined` 时调用 `updateEnvironmentMap`，否则执行 `dispose()`。
- `dispose()` 在持有 `mapRef` 时经 `ResourceRef` 释放，否则释放原生环境贴图，最后把 `scene.environment` 置为 `null`。
