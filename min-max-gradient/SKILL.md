---
name: min-max-gradient
description: >
  Generate random colors and alpha values using MinMaxGradient.
  Use when creating a color or alpha gradient for particle or effect systems.
  适用于在粒子或特效系统中创建颜色或 alpha 渐变时。
---

# MinMaxGradient

## 何时用

要在粒子或特效系统中创建颜色或 alpha 渐变时，用 `MinMaxGradient`。

## 最小示例

```ts
import { MinMaxGradient } from '@vista3d/core';
const gradient = new MinMaxGradient(0xffffff);
const color = gradient.evaluateColor(0.5);
```

## 限制

- 生成颜色或 alpha 渐变。
- 构造参数：`color` 固定颜色；`colorMin` / `colorMax` 颜色范围；`gradient` 颜色渐变；`gradientMin` / `gradientMax` 渐变范围。
- `mode` 决定生成方式：`COLOR`、`GRADIENT`、`TWO_COLORS`、`TWO_GRADIENTS`、`RANDOM_COLOR`。
- `evaluate(time, randomBetween0And1 = random())` 生成颜色或 alpha。
- `toJSON` / `fromJSON` 序列化。
