---
name: emit-context
description: >
  Configure particle emission looping, rates, and bursts with EmitContext.
  Use when setting loop duration, emit rates, delays, per-frame caps, or burst
  rules through a VFX system.
  适用于配置发射循环、速率、延迟、每帧上限或 burst 规则时。
---

## 何时用

要配置粒子系统的发射循环、速率、延迟与每帧上限，或替换 burst 规则时，使用 `EmitContext`。

## 最小示例

```ts
import { MinMaxCurve } from '@vista3d/core';
import { VFXSystem } from '@vista3d/particlesystem';

entity.addComponent(VFXSystem, {
    loopDuration: new MinMaxCurve(10),
    loopCount: -1,
    delayBefore: 0,
    delayAfter: 0,
    rateOverTime: new MinMaxCurve(10),
    rateOverDistance: new MinMaxCurve(0),
    maxEmitPerFrame: 256
});
```

## 限制

- 单线程发射，在 Rebuild 之后运行。读取本帧 alive / dead 计数，写入 `spawnArgs`、`eventSpawnArgs` 与 `drawArgs[1]`；`updateArgs` 由 `compileFinalizeUpdateArgs` 稍后写入。CPU / GPU 事件走 `EventSpawnContext`，本内核只读 `eventCount`。
- Burst 时钟使用本轮 `loopTime`；进入 looping 会重置 burst 状态；延迟帧不更新上一帧世界位置。
- `loopDuration`、`rateOverTime`、`rateOverDistance` 为构造时固定的只读引用，经 `VFXSystemParams` 对应字段设置，之后不可替换。就地改 `rateOverTime` 曲线需 `VFXSystem.markNeedsBake`。`rateOverDistance` 仅世界空间，且只在系统以世界空间模拟时采样。
- `loopCount`：`< 0` 无限，`0` 跳过循环机，`> 0` 有限轮次。
- `maxEmitPerFrame` 是 rate、burst 与 distance 的每帧上限；事件生成另计。
- `setBursts` 替换列表并上传规则与时间线状态；至多 `MAX_BURSTS` 条。
- `uploadBurstRule`：空槽 `cycleCount = 0`；计数曲线直接写入 atlas 行 `0..MAX_BURSTS-1`，不经 `VFXCurveAtlas`。
- `uploadBurstState`：重置时间线为 `nextBurstTime = time`、`remainingCount = max(cycleCount, 0)`；耗尽即 `remainingCount = 0`，没有 completed 标志。
- `compile`：先跑 EMIT 块，再推进循环机。仅在 looping 期间累积 rate / burst / distance；越过 `loopDuration` 的那一帧仍发射，随后离开 looping。`delayAfter` / `delayBefore` 为 0 时同帧直通，延迟计时器不会在同一帧推进两次。写入 spawn / event-spawn / draw 参数；`drawArgs[1]` 为 Rebuild 的 `aliveCount`。
- `compileFinalizeUpdateArgs`：从 `counter[0]` 写 `updateArgs`，不改 `drawArgs`；本内核是 `updateArgs` 的唯一写入者，供下一帧 Update 看见本帧出生。
