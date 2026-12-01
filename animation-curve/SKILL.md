---
name: animation-curve
description: >
  Map time to value with keyframes using AnimationCurve.
  Use when building a keyframe animation curve, choosing interpolation or wrap modes, or serializing the curve.
  适用于构建关键帧动画曲线、选择插值或环绕模式、序列化曲线时。
---

# AnimationCurve

## 何时用

要用关键帧描述时间到数值的映射，并按线性、常量或立方插值求值时，用 `AnimationCurve`。

## 最小示例

```ts
import { AnimationCurve } from '@vista3d/core';
const curve = new AnimationCurve();
curve.addKey({ time: 0, value: 0 });
curve.addKey({ time: 1, value: 1 });
const value = curve.evaluate(0.5);
```

## 限制

- 关键帧按 `time` 排序；每个关键帧包含值、切线、权重与缓动函数。
- 插值模式 `interpolationMode` 支持 `LINEAR` / `CONSTANT` / `CUBIC`；`CUBIC` 为三次 Hermite，可选加权 Bezier。
- `preWrapMode` / `postWrapMode` 默认都是 `WrapMode.CLAMP`，另有 `LOOP` / `PING_PONG`。
- `keys` 是只读数组；不要修改数组或关键帧的 `time`，否则会破坏排序，`evaluate` 结果会错。改用 `addKey` / `removeKey` / `clearKeys`。
- `addKey` 接收部分关键帧属性，未提供的字段使用默认值；插入时保持按时间排序，同一时间会替换已有帧。
- `removeKey(index)` 按当前数组顺序删除；`clearKeys()` 清空全部帧。
- `evaluate(time)` 在没有关键帧时返回 `0`；越界时只有 `CLAMP` / `LOOP` / `PING_PONG` 会重映射时间，`ONCE` / `DEFAULT` 保持原时间。
- `CONSTANT` 模式返回第一个关键帧的值。
- `toJSON()` 序列化全部公开属性与关键帧；`fromJSON(json)` 恢复曲线，`json.keys` 必须是数组，缺失会抛错。
