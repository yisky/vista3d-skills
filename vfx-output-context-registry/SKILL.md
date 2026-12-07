---
name: vfx-output-context-registry
description: >
  Look up and register VFX output context constructors with
  VFXOutputContextRegistry.
  Use when registering a custom output type, checking whether a type is
  registered, or restoring an output constructor by outputType.
  适用于登记自定义输出上下文、查询类型是否已登记，或按 outputType 还原构造函数时。
---

## 何时用

要按 `ctor.outputType` 登记、查询或取回输出上下文构造函数时，使用 `VFXOutputContextRegistry`。

## 最小示例

```ts
import { VFXOutputContextRegistry } from '@vista3d/particlesystem';

VFXOutputContextRegistry.registerBuiltIns();
VFXOutputContextRegistry.register(ctor);
VFXOutputContextRegistry.has(type);
VFXOutputContextRegistry.get(type);
VFXOutputContextRegistry.unregister(type);
```

## 限制

- 按 `ctor.outputType` 登记输出上下文构造函数。还原时先查找构造函数，再调用 `paramsFromJSON`，然后 `new ctor(system, curveAtlas, params)`。内置构造函数在系统组装时登记。本表不负责构造上下文。
- `register` 的 `outputType` 必须是尚未登记的非空字符串。若内置构造函数尚未登记，会先幂等地登记，因此第一次调用也会让所有内置 `outputType` 可在本表中解析。
- `registerBuiltIns` 登记内置的 Quad 和 Mesh 输出构造函数。已登记过则不再操作。
- `unregister` 可移除内置输出类型；移除后，还原使用它们的模板会抛出 `VFXOutputContextTypeNotFoundError`。移除未登记的 `type` 无操作。
- `get` 在类型缺失时抛出 `VFXOutputContextTypeNotFoundError`。调用方随后使用 `ctor.paramsFromJSON(json)` 和 `new ctor(system, curveAtlas, params)`。
