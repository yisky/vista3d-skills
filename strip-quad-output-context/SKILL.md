---
name: strip-quad-output-context
description: >
  Rasterize strip particles as ribbon quads with StripQuadOutputContext.
  Use when drawing the default Strip system output, or setting ribbon
  tint, maps, UV, soft fade, and framebuffer blending on a VFX system.
  适用于绘制 Strip 系统的缎带四边形输出，或设置缎带的颜色、贴图、UV、软粒子与帧缓冲混合时。
---

## 何时用

要按四顶点缎带段栅格化粒子（Strip 系统的主输出；默认朝向为相机 × 切线，Orient 块可覆盖轴向），或设置缎带输出的颜色、贴图、UV、软粒子与帧缓冲混合时，使用 `StripQuadOutputContext`。

## 最小示例

```ts
import { Vector2 } from 'three/webgpu';
import {
    QuadBlendingMode,
    QuadColorCombineMode,
    StripQuadOutputContext,
    StripQuadUvMode,
    VFXDataType,
    VFXSystem
} from '@vista3d/particlesystem';

entity.addComponent(VFXSystem, {
    dataType: VFXDataType.STRIP,
    output: (system, curveAtlas) => new StripQuadOutputContext(system, curveAtlas, {
        lights: false,
        tint: '#ffffff',
        tintIntensity: 0.0,
        emissive: '#000000',
        emissiveIntensity: 0.0,
        uvMode: StripQuadUvMode.STRETCH,
        uvScale: new Vector2(1, 1),
        uvBias: new Vector2(0, 0),
        invertY: true,
        normalDirection: 1.0,
        normalScale: new Vector2(1, 1),
        soft: false,
        softNearFade: 0.0,
        softFarFade: 1.0,
        blendingMode: QuadBlendingMode.NORMAL,
        colorCombineMode: QuadColorCombineMode.MULTIPLY
    })
});
```

## 限制

- Strip 系统的主输出。四顶点缎带段。默认朝向为相机 × 切线；Orient 块可覆盖轴向。
- `tintIntensity`、`emissiveIntensity` 是 2 的幂指数。
- `uvScale`、`uvBias` 仅在 `StripQuadUvMode.CUSTOM` 下使用。
- `invertY` 表示把 V 翻转，使第 0 行对应贴图顶部。
- `map`、`emissiveMap` 可传 Texture 对象或 URL。
- `normalMap`、`normalDirection`、`normalScale` 仅在 lit 时有效。
- `blendingOptions` 仅在 `QuadBlendingMode.CUSTOM` 模式下使用。
- 本类没有翻页图集；`flipbookSizeNode` 返回 `null`。
- 本上下文做栅格化，不编译 compute；调用 `compile` 总会抛错。
- `compileNodeGraph` 按当前块列表重建材质节点图，不重建 mesh。
- `dispose` 释放几何、贴图与材质。
- `toJSON` 序列化 Strip Quad 字段，以及存在时的 map URL。
- `paramsFromJSON` 还原构造参数。Vector2 字段从数组还原。
