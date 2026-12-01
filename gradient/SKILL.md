---
name: gradient
description: >
  Generate color and alpha gradients with Gradient.
  Use when creating a color or alpha gradient for particle systems or effects, or evaluating the gradient at a given time.
  适用于在粒子或特效系统中创建颜色或 alpha 渐变、或在给定时间评估渐变时。
---

# Gradient

## 何时用

要在粒子或特效系统中创建颜色或 alpha 渐变、或在给定时间评估渐变时，用 `Gradient`。

## 最小示例

```ts
import { Gradient } from '@vista3d/core';
const gradient = new Gradient();
gradient.addColorKey(0, 0xffffff);
gradient.addColorKey(1, 0xff0000);
const color = gradient.evaluateColor(0.5);
```

## 限制

- 颜色和 alpha 渐变，管理颜色和 alpha 关键帧，并能在给定时间评估颜色和 alpha。
- 插值模式：`BLEND`（线性插值）、`FIXED`（固定下一个关键帧的值）。
- `colorKeys` / `alphaKeys` 只读数组；`setKeys` / `setColorKeys` / `setAlphaKeys` 替换所有关键帧。
- `addColorKey` / `addAlphaKey` 按时间排序插入；`removeColorKey` / `removeAlphaKey` 按索引删除；`clearColorKeys` / `clearAlphaKeys` 清空。
- `clear` 同时清空颜色和 alpha。
- `evaluateColor(time)` 返回给定时间的颜色；`evaluateAlpha(time)` 返回给定时间的 alpha；`evaluate(time)` 同时返回颜色和 alpha。
- `randomColor` / `randomAlpha` / `random` 从关键帧中随机选择。
