---
name: quad-output-context
description: >
  Rasterize particles as quads with QuadOutputContext.
  Use when drawing the default particle quad output, or setting quad
  tint, maps, UV atlas, soft fade, and framebuffer blending on a VFX system.
  适用于绘制粒子四边形输出，或设置四边形的颜色、贴图、UV 图集、软粒子与帧缓冲混合时。
---

## 何时用

要按四顶点几何体栅格化粒子，或设置四边形输出的颜色、贴图、UV 图集、软粒子与帧缓冲混合时，使用 `QuadOutputContext`。

## 最小示例

```ts
import { Vector2 } from 'three/webgpu';
import {
    QuadBlendingMode,
    QuadColorCombineMode,
    QuadOutputContext,
    QuadUvMode,
    VFXSystem
} from '@vista3d/particlesystem';

entity.addComponent(VFXSystem, {
    output: (system, curveAtlas) => new QuadOutputContext(system, curveAtlas, {
        lights: false,
        tint: '#ffffff',
        tintIntensity: 0.0,
        emissive: '#000000',
        emissiveIntensity: 0.0,
        uvMode: QuadUvMode.DEFAULT,
        uvScale: new Vector2(1, 1),
        uvBias: new Vector2(0, 0),
        flipbookSize: new Vector2(1, 1),
        invertY: true,
        normalDirection: 1.0,
        normalScale: new Vector2(1, 1),
        motionVectorScale: 1.0,
        pivot: new Vector2(0.5, 0.5),
        soft: false,
        softNearFade: 0.0,
        softFarFade: 1.0,
        blendingMode: QuadBlendingMode.NORMAL,
        colorCombineMode: QuadColorCombineMode.MULTIPLY,
        clampBlend: false
    })
});
```

## 限制

- 持有四边形材质和四顶点几何体。运行时字段写入材质，不写场景 mesh。朝向需要 Orient 块；材质没有 Face Camera 默认，没有 Orient 时轴保持单位矩阵，quad 落在局部 XY。
- `tintIntensity`、`emissiveIntensity` 是 2 的幂指数。
- `uvScale`、`uvBias` 仅在 `QuadUvMode.SCALE_AND_BIAS` 下使用。
- `flipbookSize` 为图集列数 × 行数；`flipbookSizeNode` 供 `FlipbookPlayerBlock` 读取。
- `invertY` 表示第 0 行对应贴图顶部。
- `map`、`emissiveMap`、`motionVectorMap`、`normalMap` 可传 Texture 对象或 URL；传入 `null` 会清除。`normalMap` 仅在 lit 时有效。
- `motionVectorScale` 仅在 `QuadUvMode.FLIPBOOK_MOTION_BLEND` 下使用。
- `pivot` 范围是 [0, 1]；默认 `(0.5, 0.5)` 为四边形中心。
- `normalDirection`、`normalScale` 仅在 lit 时有效：`normalDirection` 为 0 时朝外、为 1 时朝向相机；unlit 时 `normalDirection` 返回 1，`normalScale` 返回 `(1, 1)`。
- `clampBlend` 仅用于混合模式，不把图集最后一格混入第 0 帧。
- `blendingOptions` 仅在 `QuadBlendingMode.CUSTOM` 模式下使用。
- 本上下文做栅格化，不编译 compute；调用 `compile` 总会抛错。
- `compileNodeGraph` 按当前块列表重建材质节点图，不重建 mesh。`enabled === false` 的静态块会被丢掉；动态块始终编译，并在 `If(enabled)` 上分支。
- `dispose` 释放几何、贴图与材质。
- `toJSON` 序列化四边形输出字段，以及存在时的 map URL。
- `paramsFromJSON` 还原构造参数。Vector2 字段从数组还原。
