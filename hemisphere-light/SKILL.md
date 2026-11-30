---
name: hemisphere-light
description: >
  Add ambient-style sky and ground lighting with HemisphereLight.
  Use when a scene needs soft sky-over-ground lighting without position, direction, or shadows.
  适用于需要天空色与地面色混合的环境式照明、且不需要位置方向阴影时。
---

# HemisphereLight

## 何时用

要用天空色与地面色混合出柔和的环境式照明，且不需要位置、方向或阴影时，用 `HemisphereLight`。

## 最小示例

```ts
import { HemisphereLight } from '@vista3d/core';
const entity = scene.rootEntity.createChild();
entity.addComponent(HemisphereLight, {
    skyColor: '#ffffff',
    groundColor: '#ffffff',
    intensity: 1.0
});
entity.removeComponent(HemisphereLight);
```

## 限制

- 混合天空色（上方）与地面色（下方）做环境式照明，没有位置、方向与阴影。
- `skyColor` 映射到原生灯的 `color`。
- `groundColor` 是地面方向的颜色。
- 默认 `skyColor` / `groundColor` 为 `'#ffffff'`，`intensity` 为 `1.0`。
- `updateWorldMatrix(matrixAutoUpdate = true)`：世界矩阵脏时更新原生灯的世界矩阵。
- `light` 是底层 three.js HemisphereLight 实例，只读。
