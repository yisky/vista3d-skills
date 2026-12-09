---
name: sea
description: >
  Add a WebGPU sea surface with Sea.
  Use when attaching ocean, seafloor shore, or sky-view reflections on an entity.
  适用于挂海面、岸线或天空表反射时。
---

# Sea

## 何时用

要在 WebGPU 场景里给实体挂海面时，用 `Sea`。

## 最小示例

```ts
import { Sea } from '@vista3d/core';
const entity = scene.rootEntity.createChild();
entity.addComponent(Sea);
entity.removeComponent(Sea);
```

## 限制

- 只支持 WebGPU。构造时引擎不是 WebGPU 会抛 `Sea only supports WebGPU engine.`。默认 `renderOrder` 是 `RenderOrder.OVERLAY`。静水位默认 `0`。
- GPU 位移海面不可 CPU 拾取；`raycast` 恒返回 `undefined`。
- 没绑海床高度图就没有岸线。`shoreAmplitude` / `shorePeriod` / `shoreGamma` / `shoreCurl` 只在绑了海床图时使用。写 `seafloorBounds` 按字段拷贝 `x`、`z`、`width`、`depth`；读到的是内部对象。写 `seafloorHeightMap` 时若已设 bounds 会重建旅行时场。
- `travelTimeMap` 可覆盖内部烘焙，`undefined` 从高度图烘焙；没绑海床图时读到 `undefined`。`breakerStations` 可覆盖内部描线，`undefined` 从高度图描。打包布局是 `(x, z, nx, nz)`，或 CPU 浮点像素贴图；只在 GPU 上的站点贴图会被忽略。
- 没绑天空视图表时反射用纯色 `horizonColor`。采样 UV 需要 `skyViewHeightKm`（默认 `6360.002`）和 `sunDirection`。
- 写 `sunDirection` / `moonDirection` / `keyLightDirection` 会 copy 并归一化；读到的是内部向量。
- 写 `horizonColor` / `skyIrradiance` / `sunColor` 会 copy；读每次从内部 RGB 拷到 Color 视图。`sunColor` 绑大气太阳色。
- 没绑云全景就不合成云。不改调用方 wrap；U/V wrap 不是 repeat/clamp 时会 clone。不拥有也不释放调用方贴图。
- `starIntensity` 默认 `0`，小于等于 `0.001` 跳过星星项。
- `ssr` 默认 `true`；关掉后只保留天空表或纯色。
- 折射要同时给颜色图和深度图，颜色图 alpha 是覆盖率；两个都省略则不做折射。这一对用带保护边的视图：NDC 左右各多 `0.15`，下方多 `0.6`，上方 `0`。
- 写 `clarity` 会重写吸收和散射。白帽泡沫的生成和衰减跟风速走。
- `update` 在 WebGPU 渲染器未初始化前跳过 GPU 工作。
- `beforeCameraRender` 保持网格矩阵为单位，父级旋转和缩放不带动海面。
