---
name: directional-light
description: >
  Add parallel light from infinity, such as sunlight, with DirectionalLight.
  Use when lighting a scene with a directional light, aiming it at a target, or configuring its shadows.
  适用于添加平行光、调整照射目标、配置其阴影时。
---

# DirectionalLight

## 何时用

要模拟来自无穷远的平行光（例如太阳），或调整它的方向与阴影时，用 `DirectionalLight`。

## 最小示例

```ts
import { DirectionalLight } from '@vista3d/core';
const entity = scene.rootEntity.createChild();
entity.addComponent(DirectionalLight, {
    color: '#ffffff',
    intensity: 1
});
entity.removeComponent(DirectionalLight);
```

## 限制

- 模拟平行光，照射方向从 `position` 指向 `target`。
- 开启时，灯与它的 `target` 都会挂到实体 `Transform` 的 `object3D` 下。
- 颜色默认 `'#ffffff'`，强度默认 `1`。
- `castShadow` 默认 `false`；`shadow` 选项只在它为 `true` 时生效。
- 阴影选项 `shadow` 接受 `intensity`、`bias`、`normalBias`、`radius`、`autoUpdate`、`mapSize` 与 `camera`（`near`、`far`、`frustumSize`）；`bias` 约 `0.0001` 可减轻阴影痤疮。
- `position` / `target` 的 getter 返回实时引用，原地写入会标脏；setter 会写值并标记世界矩阵待更新。
- `direction` 是局部空间单位向量，设置时会保持 `target` 到灯的距离不变。
- `setTarget(target, worldSpace = true)`：默认把传入的世界坐标转成实体局部坐标再写入。
- `translateTargetOnAxis(axis, distance)`：沿局部轴平移 `target`，`axis` 假定已归一化。
- `updateShadow()`：当 `shadow.autoUpdate` 为 `false` 且需要刷新阴影时调用。
- `updateWorldMatrix(matrixAutoUpdate = true)`：世界矩阵脏时更新灯与 `target` 的世界矩阵。
- `shadowBias` 与 `shadowNormalBias` 分别控制阴影深度偏移与沿法线的采样偏移。
- `light` 是底层 three.js DirectionalLight 实例，只读。

开启阴影并手动刷新：

```ts
const light = entity.addComponent(DirectionalLight, {
    castShadow: true,
    shadow: { autoUpdate: false }
});
light.updateShadow();
```
