---
name: vfx-system-factory
description: >
  Create or restore a VFXSystem from a template with VFXSystemFactory.
  Use when attaching a system from a JSON file or an in-memory
  VFXSystem.toJSON template, or when starting from the billboard Quad
  template.
  适用于按 JSON 文件或内存中的 VFXSystem.toJSON 模板挂接系统，或先取广告牌 Quad 起始模板时。
---

## 何时用

要把模板挂成 `VFXSystem`，或取一份广告牌 Quad 起始模板时，使用 `VFXSystemFactory`。

## 最小示例

```ts
import { VFXSystemFactory } from '@vista3d/particlesystem';

VFXSystemFactory.billboardTemplate();
VFXSystemFactory.create(entity, template);
VFXSystemFactory.load(entity, templateUrl);
```

## 限制

- 只用静态的 `create` / `load`。不要构造这个类。
- `billboardTemplate` 返回广告牌 Quad 模板，含 Orient Face Camera Position、lifetime、size、integrate 和 kill-by-age。曲线字段来自 `MinMaxCurve.toJSON`。返回模板中的具体值：`maxParticles` `10000`，`dataType` Particle，`maxSpawnPerEvent` `100`，`maxEmitPerFrame` `256`，`simulationSpace` Local，`sortMode` None，`loopDuration` `10`，`loopCount` `-1`，无延迟，`rateOverTime` `10`，`rateOverDistance` `0`，`seed` `0`，且无 burst。Spawn 块把 lifetime 设为 `5`、size 设为 `1`；position 和 velocity 块按各自默认值运行。用作可编辑的起点，不是调好的效果。
- `load` 拉取 JSON 模板，并把 `VFXSystem` 挂到 `entity` 上。
- `create` 按内存中的模板把 `VFXSystem` 挂到 `entity` 上。模板形状与 `VFXSystem.toJSON` 一致。缺段可容忍：没有 `output` 时回退为 Quad 输出；缺少 `emit` / `spawn` / `eventSpawn` / `update` 段则跳过；没有 `count` 的 burst 条目也跳过。块的 `type` 和输出的 `outputType` 经注册表解析，未登记的会抛错，调用前须先登记自定义类。返回的系统不会自行开始模拟。
