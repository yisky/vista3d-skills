---
name: vfx-shape-factory
description: >
  Register shape constructors and restore a VFXShape from JSON with
  VFXShapeFactory.
  Use when registering a custom shape type, removing a registered type,
  or restoring a shape from serialized JSON.
  适用于登记自定义形状、移除已登记类型，或从序列化 JSON 还原形状时。
---

## 何时用

要按 `VFXShape.type` 登记或移除形状构造函数，或从 JSON 还原形状时，使用 `VFXShapeFactory`。

## 最小示例

```ts
import { VFXShapeFactory } from '@vista3d/particlesystem';

VFXShapeFactory.register(ctor);
VFXShapeFactory.create(json);
VFXShapeFactory.unregister(type);
```

## 限制

- 按 `VFXShape.type` 作为键的形状工厂。内置构造函数在第一次调用 `create` 或 `register` 时登记。还原时查找 `json.type`，再调用 `paramsFromJSON`，然后 `new`。不编译内核，也不分配图集行。没有 mesh 形状。
- `register` 登记形状构造函数。`type` 必须是尚未登记的非空字符串。
- `unregister` 移除已登记为 `type` 的构造函数。内置形状类型也可以移除；移除后，还原 `type` 为该值的 JSON 会抛出 `VFXShapeTypeNotFoundError`。移除未登记的 `type` 无操作。下一次 `register` / `create` 调用只会在进程内把内置类型再登记一次，因此已移除的内置类型会一直缺失。
- `create` 从 JSON 还原形状。`json.type` 必须是已登记的非空字符串。类型缺失时抛出 `VFXShapeTypeNotFoundError`。不会猜测或回退。
