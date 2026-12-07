---
name: update-context
description: >
  Drive living particle updates with UpdateContext.
  Use when advancing age on the update path, running Update blocks,
  or compiling the UpdateStrips pass.
  适用于推进存活粒子年龄、跑 Update 路径，或编译 UpdateStrips 时。
---

## 何时用

要推进存活粒子年龄、跑 Update 路径上的块，或编译 UpdateStrips 通道时，使用 `UpdateContext`。

## 最小示例

```ts
import { VFXSystem } from '@vista3d/particlesystem';

entity.addComponent(VFXSystem);
```

## 限制

- 从上一帧 `aliveList` 更新存活粒子。间接寻址：`aliveList[instanceIndex]`。推进年龄、清零 `size.w`，再跑 Update 块。Strip 还会在仍存活的槽位写 MIN/MAX。线程数来自上一帧 `updateArgs`。
- `compile`：工作组大小为 `SORT_WORKGROUP_SIZE`。填充线程须在 `updateArgs[3]` 上提前退出。Strip 绑定 `stripData` 并在块之后写 MIN/MAX；Particle 不绑 `stripData`。
- `compileUpdateStrips`：每条带一个线程。滑动 FIRST，把 NEXT 与 PREV_NEXT 改写为窗口长度，并重置 MIN/MAX。只绑定 `stripData`。
