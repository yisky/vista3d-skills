---
name: min-max-curve
description: >
  Generate random values within a range using MinMaxCurve.
  Use when varying a value randomly within a minimum-max range in particle or effect systems.
  适用于在粒子或特效系统中随机生成一个在最小-最大范围内的值时。
---

# MinMaxCurve

## 何时用

要在粒子或特效系统中生成一个在最小-最大范围内的随机值时，用 `MinMaxCurve`。

## 最小示例

```ts
import { MinMaxCurve } from '@vista3d/core';
const curve = new MinMaxCurve(0, 10);
const value = curve.evaluate(0.5);
```

## 限制

- 生成一个在最小-最大范围内的随机值。
- 构造参数：`constant` 固定值；`constantMin` / `constantMax` 随机范围；`curve` 动画曲线；`curveMin` / `curveMax` 曲线范围。
- `curveMultiplier` 默认 `1.0`，在曲线模式下对曲线输出做统一缩放。
- `mode` 决定生成方式：`CONSTANT`、`CURVE`、`TWO_CONSTANTS`、`TWO_CURVES`。
- `evaluate(time, randomBetween0And1 = random())` 生成值。
- `toJSON` / `fromJSON` 序列化。
