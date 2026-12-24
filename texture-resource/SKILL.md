---
name: texture-resource
description: >
  Access a loaded texture through TextureResource.
  Use when loading images, HDR/EXR/KTX2 textures, or cube maps through ResourceManager, or reading the underlying Texture.
  适用于加载图片、HDR/EXR/KTX2 纹理或 cube map，或读取底层 Texture 时。
---

# TextureResource

## 何时用

要加载纹理并访问底层的 `THREE.Texture` 时，用 `TextureResource`。

## 最小示例

```ts
import { TextureResource } from '@vista3d/core';
const textureRef = await engine.resourceManager.loadTexture(url);
```

## 限制

- 包装 three.js 的 `Texture`，包括 `CompressedTexture` 等子类。
- 由 `ResourceManager.loadTexture()` / `loadHDRTexture()` / `loadKTX2Texture()` / `loadCubeTexture()` 等高层 API 创建。
- 覆盖的格式包括 PNG / JPG / BMP / WebP / TGA / TIFF / HDR / EXR / UltraHDR / KTX2，以及 cube map。
- GLTF 内嵌纹理也会通过 `wrapTexture()` 包装成 `TextureResource`。
- 释放时，来源是 `ImageBitmap` 的纹理会先调用 `image.close()`，再调用 `texture.dispose()` 释放 GPU 内存。
- `nativeObject` 返回底层的 `texture`。
- 构造参数里的 `texture` 是公开只读字段，直接指向该 `Texture`。
