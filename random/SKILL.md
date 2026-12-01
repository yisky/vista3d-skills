---
name: random
description: >
  Generate reproducible pseudorandom numbers with Random.
  Use when a deterministic seedable generator is needed, or when resetting a sequence with new seeds.
  适用于需要可复现的种子随机数、或用新种子重置序列时。
---

# Random

## 何时用

要使用可设种子的 xorshift128+ 伪随机数生成器时，用 `Random`。

## 最小示例

```ts
import { Random } from '@vista3d/core';
const random = new Random(seed0, seed1);
const value = random.random();
```

`seed0` 与 `seed1` 不能同时为 `0`。

## 限制

- 基于 xorshift128+ 算法，用两个 32 位状态字（`seed0`、`seed1`）组成 64 位内部状态，周期为 `2^64−1`。
- 两个种子不能同时为 `0`；全零状态是吸收态，会让所有输出都为 `0`。
- 构造参数为 `seed0` 与 `seed1`。
- `randomInt32()` 返回 `[0, 2^32−1]` 的 32 位无符号整数；每次调用推进一步状态。
- `random()` 返回 `[0, 1]` 的浮点数，用 `randomInt32()` 除以 `2^32−1` 得到。
- `reset(seed0, seed1)` 用新的种子重置内部状态；种子写入前会通过 `>>> 0` 转成无符号 32 位整数，重置后可以复现之前的序列。
