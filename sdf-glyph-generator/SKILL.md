---
name: sdf-glyph-generator
description: >
  Generate single-channel SDF glyphs on demand with SDFGlyphGenerator.
  Use when baking glyph bitmaps from a font URL, reading font metrics, or sharing one generator across an engine.
  适用于按字体 URL 烘焙字形位图、读取字体 metrics、或在引擎内共享生成器时。
---

# SDFGlyphGenerator

## 何时用

要从字体 URL 按需生成单通道 SDF 字形（位图与布局 metrics）时，用 `SDFGlyphGenerator`。

## 最小示例

```ts
import { SDFGlyphGenerator } from '@vista3d/core';
const generator = new SDFGlyphGenerator({ sdfGlyphSize: 64, radius: 8 });
const glyphs = await generator.generate(fontUrl, 'Hello');
```

## 限制

- 按需生成单通道 SDF 字形；相同的 `(fontUrl, char, sdfGlyphSize, radius)` 只烘焙一次。
- 同一引擎内共享一个实例；单个组件卸载时不要调用 `dispose()`。
- `sdfGlyphSize` 是每个字形的位图边长，必须是 2 的幂，默认 `64`。
- `radius` 是距离场半径（texel），必须大于 `0` 且小于 `sdfGlyphSize / 2`，默认 `8`。
- `loadFont(fontUrl)` 加载并解析字体；已加载过的 URL 直接返回缓存；URL 为空或请求失败时抛错，不会回退到拉丁字体或 CDN。
- `getFont(fontUrl)` 返回已解析的字体 metrics，没加载过时返回 `undefined`。
- `generate(fontUrl, chars)` 复用已缓存字形，只把未缓存的字符发给 Worker；返回去重后按首次出现顺序排列的 `SDFGlyph[]`。
- `dispose()` 终止 Worker 并清空全部缓存；只在引擎销毁时调用。
