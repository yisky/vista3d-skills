---
name: value-noise
description: >
  Sample deterministic 3D value noise with ValueNoise.
  Use when generating smooth noise for particle or effect motion, or reproducing the same noise field from a seed.
  适用于为粒子或特效运动生成平滑噪声、或通过种子复现同一噪声场时。
---

# ValueNoise

## 何时用

要生成确定性的 3D value noise，并按 1D / 2D / 3D 采样时，用 `ValueNoise`。

## 最小示例

```ts
import { ValueNoise } from '@vista3d/core';
const noise = new ValueNoise(seed);
const value = noise.noise3D(x, y, z);
```

## 限制

- 确定性 3D value noise，使用三线性插值，特性与 Unity 粒子系统的噪声模块一致。
- lattice 中存放均匀分布在 `[-1, 1]` 的随机值，插值结果也落在 `[-1, 1]`。
- 1D / 2D 是同一 3D 场的切片：`noise1D(x)` 等价于 `noise3D(x, 0, 0)`，`noise2D(x, y)` 等价于 `noise3D(x, y, 0)`。
- lattice 是 `Float32Array` 表，每个实例约 `32³ = 128 KB`，用位掩码索引。
- lattice 在每个轴上每 `32` 单位重复一次；长时间运行的坐标应由调用方自行 wrap，避免出现可见重复。
- 固定 `seed` 会得到确定性、可复现的噪声场；默认种子是 `Math.random()`，初始化随机、不可复现。
- `noise1D` / `noise2D` / `noise3D` 都返回 `[-1, 1]` 区间的数值。
