---
name: solid-color-background
description: >
  Set a solid-color scene background with SolidColorBackground.
  Use when creating a scene with a flat background color, or changing that color at runtime.
  适用于创建纯色背景场景、或运行期修改背景颜色时。
---

# SolidColorBackground

## 何时用

要给场景设置纯色背景，或在运行期改背景色时，用 `SolidColorBackground`。

## 最小示例

```ts
import { BackgroundType, Scene } from '@vista3d/core';
const scene = new Scene(engine, {
    background: { type: BackgroundType.SOLID_COLOR, params: 0x000000 }
});
```

## 限制

- 把 `Color` 赋给 `Scene.native.background`。
- 由 `Scene` 按 `SceneParams.background` 的 `type = BackgroundType.SOLID_COLOR` 创建，`params` 直接作为初始颜色。
- 构造参数 `color` 默认 `0x000000`。
- `color` 的 setter 首次使用时创建 `Color`，之后在原地修改。
- `dispose()` 会把 `scene.native.background` 置为 `null`。
