---
name: vfx-block-registry
description: >
  Register or look up a VFX block constructor with VFXBlockRegistry.
  Use when adding a custom block type, checking registration, or resolving a
  registered type id to its constructor for restore.
  适用于注册自定义 VFX 块构造函数、查询是否已注册，或按类型 id 取回已注册构造函数时。
---

## 何时用

要注册自定义 VFX 块构造函数，查询某 `type` 是否已注册，或按类型 id 取回已注册构造函数以便还原时，使用 `VFXBlockRegistry`。

## 最小示例

```ts
import { VFXBlockRegistry } from '@vista3d/particlesystem';

VFXBlockRegistry.register(ctor);
```

按类型 id 取回构造函数时：

```ts
import { VFXBlockRegistry } from '@vista3d/particlesystem';

const ctor = VFXBlockRegistry.get(type);
```

## 限制

- 按 `VFXBlock.type` 登记构造函数。还原时先查构造函数，再调用 `paramsFromJSON`，然后由 `VFXContext.addBlock` 挂上。内置构造函数在系统组装时登记。本表不构造块，也不触碰 atlas。
- `register` 要求 `type` 为非空且尚未注册的字符串。若内置尚未登记，会先幂等地登记全部内置，因此第一次调用也会让每个内置 `type` 可经本表解析。
- `registerBuiltIns` 登记内置块构造函数；已登记过则为空操作。
- `unregister` 可移除已登记的 `type`，内置类型也可移除；移除后，还原含该类型的模板会抛 `VFXBlockTypeNotFoundError`。移除未登记的 `type` 为空操作。
- `get` 在缺少对应条目时抛 `VFXBlockTypeNotFoundError`；调用方随后使用 `ctor.paramsFromJSON(json)` 与 `VFXContext.addBlock`。
