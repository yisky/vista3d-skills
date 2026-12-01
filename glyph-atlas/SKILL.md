---
name: glyph-atlas
description: >
  Pack SDF glyphs into atlas pages with GlyphAtlas.
  Use when baking text glyphs on demand, packing them into a texture atlas, or reading glyph UV rectangles.
  适用于按需烘焙文字字形、打包到纹理 atlas、或读取字形 UV 矩形时。
---

# GlyphAtlas

## 何时用

要把 SDF 字形按需烘焙并打包到纹理 atlas 时，用 `GlyphAtlas`。

## 最小示例

```ts
import { GlyphAtlas } from '@vista3d/core';
const atlas = new GlyphAtlas({ width: 1024, height: 1024 });
const blocks = await atlas.addGlyphs(fontUrl, 'Hello');
```

## 限制

- 按需字形 atlas；页满时会打开新页，不同字体不会共享同一页。
- 只通过 `SDFGlyphGenerator` 打包；页纹理是单通道、线性过滤、无 mipmap。
- 构造参数 `width` / `height` 默认 `1024`，`borderWidth` 默认 `1`；宽高必须大于 `0`，`borderWidth` 不能为负。
- `generator` 可选；省略时 atlas 自己创建，并在 `dispose` 时一起释放。
- `getGlyphBlock(fontUrl, char)` 返回已打包块，还没有打包时返回 `undefined`。
- `addGlyphs(fontUrl, chars)` 按需烘焙并打包，去重后按首次出现顺序返回；已经打包过的返回之前结果。
- 本页放不下时会打开新页；单个字形大于整页时抛错。
- 没有字体时，`addGlyphs` 会原样重新抛出生成器的错误。
- `dispose()` 释放所有页纹理；如果 generator 是 atlas 自己创建的，也会一并释放。
- `GlyphAtlasBlock.coord` 是 UV 矩形：`xy` 为左下角，`zw` 为宽高，均归一化到 `[0, 1]`。
- `width` / `height` 是只读字段。
