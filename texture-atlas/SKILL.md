---
name: texture-atlas
description: >
  On-demand texture atlas with TextureAtlas.
  Use when packing multiple textures into one atlas page, or getting UV coordinates for a packed texture.
  适用于在粒子或特效系统中打包多个纹理到一张 atlas 时。
---

# TextureAtlas

## 何时用

要在粒子或特效系统中打包多个纹理到一张 atlas 时，用 `TextureAtlas`。

## 最小示例

```ts
import { TextureAtlas } from '@vista3d/core';
const atlas = new TextureAtlas({ width: 1024, height: 1024 });
const block = await atlas.addTexture(texture, 'icon.png');
```

## 限制

- 按需纹理 atlas，使用二分拆分 packing 算法。
- 不同字体独立 page；同一字体已打包的纹理直接返回之前结果。
- `getTextureBlock(id)` 返回已打包块；不存在时返回 `undefined`。
- `addTexture(texture, id)` 打包纹理；已打包的返回之前结果；本页放不下时返回 `undefined`（调用方应打开新页）。
- `dispose()` 释放所有 page 纹理；packing 之后不可用。
- 构造参数 `width` / `height` / `borderWidth` 默认 `1024` / `1024` / `1`。
- `texture` 是公开只读字段；`dispose` 之后不可用。
