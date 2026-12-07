---
name: spawn-context
description: >
  Drive regular emit particle spawning with SpawnContext.
  Use when working with rate or burst birth, or attaching initialize
  blocks on the regular spawn path.
  适用于常规发射生成粒子，或给普通 spawn 路径挂初始化块时。
---

## 何时用

要走常规发射（rate / burst）生成粒子，或给普通 spawn 路径挂初始化块时，使用 `SpawnContext`。

## 最小示例

```ts
import { VFXSystem } from '@vista3d/particlesystem';

entity.addComponent(VFXSystem);
```

## 限制

- 粒子从 `deadList` 弹出；Strip 从 `stripData` 的 NEXT 申领环形槽位，且不绑 `deadList`。两者都复位 SoA、跑初始化块，再把槽位追加到 `aliveList`。池满或条带满时该线程空操作。
- 本路径对应 rate 与 burst 发射。`EventSpawnContext` 是另一上下文，自有块列表；挂在此处的块不会在事件驱动出生时运行，两条路径要共用行为时需分别挂上。
- `compile`：工作组大小为 `SORT_WORKGROUP_SIZE`。填充线程在 `spawnArgs[3]` 上提前退出。世界空间只变换 `position` / `direction` / `velocity` 的 xyz。Strip 编译另一套着色器（不绑 `deadList`）。
