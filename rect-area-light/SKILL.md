---
name: rect-area-light
description: >
  Add a light that emits uniformly from a rectangular plane with RectAreaLight.
  Use when simulating windows or light boxes, or setting rectangle width/height and orientation.
  适用于模拟窗户、灯箱等矩形面光源，或设置矩形尺寸与朝向时。
---

# RectAreaLight

## 何时用

要从一个矩形平面均匀发光、模拟窗户或灯箱一类光源时，用 `RectAreaLight`。

## 最小示例

```ts
import { RectAreaLight } from '@vista3d/core';
const entity = scene.rootEntity.createChild();
entity.addComponent(RectAreaLight, {
    color: '#ffffff',
    intensity: 1.0,
    width: 10.0,
    height: 10.0
});
entity.removeComponent(RectAreaLight);
```

## 限制

- 从矩形平面均匀发光，适合窗户、灯箱这类光源。
- 构造时会通过 `UniformsLib` 初始化共享的 rect-area 着色器 uniforms。
- 默认 `color` 为 `'#ffffff'`、`intensity` 为 `1.0`、`width` / `height` 为 `10.0`。
- `intensity` 单位是坎德拉；`power` 是流明（`lumen = PI * width * height * intensity`）；`watts` 是瓦特（`intensity = (watt * 683) / (PI * width * height)`）。
- 同时提供 `rotation` 与 `quaternion` 时，`quaternion` 后应用。
- `position` / `rotation` / `quaternion` 都是本地空间；getter 返回实时引用，原地写入会标脏；setter 会写值并标记世界矩阵待更新。
- 不支持阴影：three.js 的 RectAreaLight 没有阴影支持，本组件也没有 `castShadow` / `shadow` 成员。
- `updateWorldMatrix(matrixAutoUpdate = true)`：世界矩阵脏时更新原生灯的世界矩阵。
- `light` 是底层 three.js RectAreaLight 实例，只读。
