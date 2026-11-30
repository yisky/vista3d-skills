---
name: point-light
description: >
  Add a light that radiates uniformly from a point with PointLight.
  Use when lighting a scene from a point source with distance/decay attenuation, or configuring its shadows.
  适用于点光源照明、设置距离衰减与衰减指数、配置阴影时。
---

# PointLight

## 何时用

要从一个点向四周均匀发光、并按距离或衰减指数衰减时，用 `PointLight`。

## 最小示例

```ts
import { PointLight } from '@vista3d/core';
const entity = scene.rootEntity.createChild();
entity.addComponent(PointLight, {
    color: '#ffffff',
    intensity: 1.0
});
entity.removeComponent(PointLight);
```

## 限制

- 从一个点向四周均匀发光，支持 `distance` / `decay` 衰减与阴影。
- `intensity` 单位是坎德拉；`power` 是流明（`lumen = 4 * PI * intensity`）；`watts` 是瓦特（`intensity = (watt * 683) / (4 * PI)`）。
- `power` 与 `watts` 在意图上互斥，不要同时设置。
- 默认 `color` 为 `'#ffffff'`、`intensity` 为 `1.0`、`distance` 为 `0.0`（0 表示不衰减）、`decay` 为 `2.0`。
- `position` 是本地空间位置；getter 返回实时引用，原地写入会标脏；setter 会写值并标记世界矩阵待更新。
- `castShadow` 默认 `false`；`shadow` 选项只在它为 `true` 时生效。
- 阴影选项 `shadow` 接受 `intensity`、`bias`、`normalBias`、`radius`、`autoUpdate`、`mapSize` 与 `camera`（`near`、`far`）；`bias` 约 `0.0001` 可减轻阴影痤疮。
- `updateShadow()`：当 `shadow.autoUpdate` 为 `false` 且需要刷新阴影时调用。
- `updateWorldMatrix(matrixAutoUpdate = true)`：世界矩阵脏时更新原生灯的世界矩阵。
- `shadowBias` 与 `shadowNormalBias` 分别控制阴影深度偏移与沿法线的采样偏移。
- `light` 是底层 three.js PointLight 实例，只读。

开启阴影并手动刷新：

```ts
const light = entity.addComponent(PointLight, {
    castShadow: true,
    shadow: { autoUpdate: false, bias: 0.0001 }
});
light.updateShadow();
```
