---
name: lut-resource
description: >
  Access a LUT 3D texture loaded for color grading with LUTResource.
  Use when loading .cube, Hald CLUT .png, or .3dl files, or reading the underlying Data3DTexture.
  适用于加载 .cube、Hald CLUT png 或 .3dl 文件，或读取底层 Data3DTexture 时。
---

# LUTResource

## 何时用

要加载用于调色或色调映射的 LUT，并访问底层 3D 纹理时，用 `LUTResource`。

## 最小示例

```ts
import { LUTResource } from '@vista3d/core';
const lutRef = await engine.resourceManager.loadLUT(url);
```

## 限制

- LUT（Look-Up Table）3D 纹理资源，用于调色与色调映射。
- 包装 three.js 的 `Data3DTexture`。
- 由 `ResourceManager.loadLUT()` 在加载 `.cube`、`.png`（Hald CLUT）或 `.3dl` 文件后创建。
- 加载时 `ResourceManager` 会按文件扩展名选择对应的 three.js LUT loader。
- `nativeObject` 返回底层的 `lut`。
- 构造参数里的 `lut` 是公开只读字段，直接指向该 `Data3DTexture`。
