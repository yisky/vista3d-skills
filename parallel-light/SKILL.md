---
name: parallel-light
description: >
  Add parallel light from infinity that points toward the origin with ParallelLight.
  Use when lighting a scene with a SunLight-based parallel light, or configuring its shadows.
  适用于添加朝原点照射的平行光、配置其阴影时。
---

# ParallelLight

## 何时用

要模拟来自无穷远的平行光、且照射方向固定指向原点（没有单独 target）时，用 `ParallelLight`。

## 最小示例

```ts
import { ParallelLight } from '@vista3d/core';
const entity = scene.rootEntity.createChild();
entity.addComponent(ParallelLight, {
    color: '#ffffff',
    intensity: 1
});
entity.removeComponent(ParallelLight);
```

## 限制

- 照射方向从 `position` 指向原点，没有单独的 `target`。
- 启用时，原生灯会挂到实体 `Transform` 下。
- 首次构造会为 `WebGPURenderer` 注册 `SunLightNode`。
- 颜色默认 `'#ffffff'`，强度默认 `1`，位置默认 `Vector3(0, 1, 0)`。
- `castShadow` 默认 `false`；`shadow` 选项只在它为 `true` 时生效。
- 阴影选项 `shadow` 接受 `intensity`、`bias`、`normalBias`、`radius`、`autoUpdate`、`mapSize` 与 `camera`（`near`、`far`、`frustumSize`）；`bias` 约 `0.0001` 可减轻阴影痤疮。
- 级联拟合会忽略 `camera.frustumSize` 对投影的影响，但 `camera.near` / `camera.far` 仍然生效。
- `position` 的 getter 返回实时引用，原地写入会标脏；setter 会写值并标记世界矩阵待更新。
- `updateShadow()`：当 `shadow.autoUpdate` 为 `false` 且需要刷新阴影时调用。
- `updateWorldMatrix(matrixAutoUpdate = true)`：世界矩阵脏时更新原生灯的世界矩阵。
- `shadowBias` 与 `shadowNormalBias` 分别控制阴影深度偏移与沿法线的采样偏移。
- `light` 是底层 three.js SunLight 实例，只读。

开启阴影并手动刷新：

```ts
const light = entity.addComponent(ParallelLight, {
    castShadow: true,
    shadow: { autoUpdate: false }
});
light.updateShadow();
```
