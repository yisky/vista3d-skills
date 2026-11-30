---
name: spot-light
description: >
  Add a conical beam from a point toward a target with SpotLight.
  Use when lighting a scene with a spotlight, setting cone angle/penumbra, or configuring its shadows.
  适用于聚光灯照明、设置锥角与半影、配置阴影时。
---

# SpotLight

## 何时用

要从一个点朝目标方向发射锥形光束，并控制锥角、半影与衰减时，用 `SpotLight`。

## 最小示例

```ts
import { SpotLight } from '@vista3d/core';
const entity = scene.rootEntity.createChild();
entity.addComponent(SpotLight, {
    color: '#ffffff',
    intensity: 1.0
});
entity.removeComponent(SpotLight);
```

## 限制

- 从 `position` 朝 `target` 发射锥形光束，支持 `angle`、`penumbra`、`distance` / `decay` 衰减与阴影。
- `intensity` 单位是坎德拉；`power` 是流明（`lumen = PI * intensity`）；`watts` 是瓦特（`intensity = (watt * 683) / PI`）。
- 默认 `color` 为 `'#ffffff'`、`intensity` 为 `1.0`、`distance` 为 `0.0`（0 表示不衰减）、`angle` 为 `PI/6`、`penumbra` 为 `0.0`、`decay` 为 `2.0`。
- `angle` 单位是弧度；`penumbra` 的取值在 `[0, 1]`。
- `position` / `target` 是本地空间位置；getter 返回实时引用，原地写入会标脏；setter 会写值并标记世界矩阵待更新。
- `direction` 是局部空间单位向量，设置时会保持 `target` 到灯的距离不变。
- `setTarget(target, worldSpace = true)`：默认把传入的世界坐标转成实体局部坐标再写入。
- `translateTargetOnAxis(axis, distance)`：沿局部轴平移 `target`，`axis` 假定已归一化。
- `castShadow` 默认 `false`；`shadow` 选项只在它为 `true` 时生效。
- 阴影选项 `shadow` 接受 `intensity`、`bias`、`normalBias`、`radius`、`autoUpdate`、`mapSize` 与 `camera`（`near`、`far`）；`bias` 约 `0.0001` 可减轻阴影痤疮。
- `updateShadow()`：当 `shadow.autoUpdate` 为 `false` 且需要刷新阴影时调用。
- `updateWorldMatrix(matrixAutoUpdate = true)`：世界矩阵脏时更新灯与 `target` 的世界矩阵。
- `shadowBias` 与 `shadowNormalBias` 分别控制阴影深度偏移与沿法线的采样偏移。
- `light` 是底层 three.js SpotLight 实例，只读。

开启阴影并手动刷新：

```ts
const light = entity.addComponent(SpotLight, {
    castShadow: true,
    shadow: { autoUpdate: false, bias: 0.0001 }
});
light.updateShadow();
```
