---
name: event-spawn-context
description: >
  Drive GPU event-based particle spawning with EventSpawnContext.
  Use when capping per-event spawn count or attaching initialize blocks
  on the event-spawn path.
  适用于走事件生成粒子、设置每事件上限，或给事件生成路径挂初始化块时。
---

## 何时用

要走 GPU 事件生成粒子、设置每事件生成上限，或把初始化块挂到事件生成路径时，使用 `EventSpawnContext`。

## 最小示例

```ts
import { VFXSystem } from '@vista3d/particlesystem';

entity.addComponent(VFXSystem, {
    maxSpawnPerEvent: 100
});
```

## 限制

- `tid` 解码为 `eventIdx = tid / M`、`subIdx = tid % M`；`M` 为构造时传入的系统 `maxSpawnPerEvent`。粒子从 `deadList` 弹出；Strip 在 CPU `stripIndex` 条带上申领 `stripData` 的 NEXT（事件没有源 strip id）。两者都写入源位置 / 速度 / 颜色。
- 事件来自 `VFXSystem.sendEvent`：CPU 入队，下一次 `update` 上传缓冲。缓冲有 `MAX_EVENTS` 个槽；超出后静默丢弃。每事件产出受 `maxSpawnPerEvent` 限制，且不受 `VFXSystemParams.maxEmitPerFrame` 约束。
- 本上下文自有块列表，与 `SpawnContext` 分离。挂在普通 spawn 上的初始化块不会在此运行，需把本路径要用的块直接挂到本上下文。
- `compile`：槽位复位与 `SpawnContext` 一致。源位置写入 `position.xyz` 与 `inheritPosition.xyz`；种子留在 `inherit.w`。Strip 编译另一套着色器（不绑 `deadList`）。
