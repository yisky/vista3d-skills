---
name: vfx-system
description: >
  Attach a WebGPU GPU particle system with VFXSystem.
  Use when adding GPU compute-driven particles to an entity, controlling
  play/pause/stop/reset, or configuring capacity, simulation space, and sort mode.
  适用于给实体挂 GPU 粒子系统、控制播放，或配置容量、模拟空间与排序时。
---

## 何时用

要在 WebGPU 引擎的实体上挂 GPU 粒子系统，用上下文与块描述发射、生成、更新与输出，并控制播放时，使用 `VFXSystem`。

## 最小示例

```ts
import {
    VFXDataType,
    VFXSimulationSpace,
    VFXSortMode,
    VFXSystem
} from '@vista3d/particlesystem';

const vfx = entity.addComponent(VFXSystem, {
    maxParticles: 10000,
    dataType: VFXDataType.PARTICLE,
    simulationSpace: VFXSimulationSpace.LOCAL,
    sortMode: VFXSortMode.NONE
});
vfx.play();
```

## 限制

- 仅支持 WebGPU；模拟只在调用 `play` 之后运行。
- `maxParticles`、`dataType`、`particlePerStripCount`、`maxSpawnPerEvent` 在构造后只读。
- 本地空间粒子随发射器移动；世界空间粒子在发射器移动时保持世界坐标。
- 非加性透明需要设置 `sortMode`。`DISTANCE` / `CAMERA_DEPTH` 会对每个活动相机增加计算；按年龄排序在模拟后跑一次；`NONE` 跳过额外计算，但排序缓冲仍会分配。
- 粒子位置在 GPU 上，CPU 无法推导包围盒；需调用方通过 `fixedBounds` 提供。本地模拟把盒子当物体空间，世界模拟当绝对世界盒子。赋 `null` 会清除该盒子并清空 `worldBounds`。
- `play` 只置播放标志，不清粒子或时间。`pause` 后存活粒子保留，再次 `play` 会带着它们继续；只有 `reset` 与 `stop` 会清粒子。`stop` 等于先暂停再 `reset`。`reset` 不改变播放标志。
- `update` 在 `play` 之前会直接返回。
- `setBursts` 立即写入 burst 缓冲；最多上传 `MAX_BURSTS` 条规则。超出部分留在 CPU 列表但不进 GPU，不抛错、也不在 CPU 侧截断。
- `sendEvent` 把事件写入本帧事件缓冲；超出容量的调用丢弃。粒子从 `eventSpawnContext` 生成。
- `setSystemSeed` 之后的随机读取才用新种子；已存活粒子保持当前值。
- 改曲线后系统不会自动感知，需 `markNeedsBake`，下次 `update` 才会重烤纹理。`markNeedsCompile` 标记内核脏，下次 `update` 或 `beforeCameraRender` 再编译。
- `getDrawCountAsync` 读的是 `drawArgs[1]`（`instanceCount`）；GPU 回读通常落后于 CPU 帧，本帧新生粒子要到下一次绘制才计入。
