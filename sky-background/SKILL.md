---
name: sky-background
description: >
  Set a sky scene background with SkyBackground.
  Use when creating a scene whose background is a procedural sky, reading that sky, or updating it through the background wrapper.
  适用于创建天空背景场景、读取天空组件、或通过背景对象改天空属性时。
---

# SkyBackground

## 何时用

要给场景设置天空背景时，用 `SkyBackground`。

## 最小示例

```ts
import { BackgroundType, Scene } from '@vista3d/core';
const scene = new Scene(engine, {
    background: { type: BackgroundType.SKY }
});
```

## 限制

- 由 `Scene` 按 `SceneParams.background` 的 `type = BackgroundType.SKY` 创建；`SkyBackgroundParams` 字段与 `type` 写在同一对象上。
- 构造把 `ProceduralSky` 挂到 `scene.rootEntity`。`dispose` 卸掉。
- `setProperties` 转到天空组件。字段与 `ProceduralSkyParams` 相同。
- `dispose` 之后 `getSky` 返回 `undefined`，`setProperties` 不做事。
- 云只有 `enabled` 且 `diffuseMap` 有效才画。`enabled` 在漫反射图未绑定时被忽略。
- 月亮方向和相位从外部写。
- `sunSizeConvergence` 在 `SunMode.SIMPLE` 和 `SunMode.NONE` 下无效。
- `colorBoost`、`normalStrength` 没有法线图时无效果。
