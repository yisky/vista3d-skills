---
name: picker
description: >
  Build a custom scene pick backend by subclassing Picker.
  Use when implementing pick / box-select with a spatial index such as a BVH or octree, or registering it on a scene.
  适用于自定义拾取后端、用 BVH 或八叉树加速拾取、并把后端注册到场景时。
---

# Picker

## 何时用

要自己实现场景拾取后端、用空间索引加速 `Scene.pick` / `Scene.boxSelect` 时，继承 `Picker`。

## 最小示例

```ts
import { Picker } from '@vista3d/core';
class MyPicker extends Picker {
    addRenderer(renderer) {}
    removeRenderer(renderer) {}
    pick(raycaster, queryMask) { return []; }
    boxSelect(frustum, queryMask) { return []; }
    dispose() {}
}
scene.addPicker(MyPicker);
```

## 限制

- 抽象场景拾取后端，供 `Scene.pick` 与 `Scene.boxSelect` 使用。
- 一个场景可以通过 `Scene.addPicker` 注册多个 picker；查询会聚合每个已注册后端的结果。
- 子类必须实现 `addRenderer`、`removeRenderer`、`pick`、`boxSelect` 与 `dispose`；可以用空间索引（BVH、octree）加速。
- `pick` 中 renderer 的参与条件是 `(renderer.queryMask & queryMask) !== 0`；`QueryMask.NONE` 不匹配任何查询。
- `boxSelect` 使用同样的掩码规则，返回去重后的 `Entity[]`。
- `dispose` 用于释放后端资源，例如空间索引。
- `scene` 是公开只读字段；构造函数接收 `scene` 与可选的 `params`。
- 抽象类，用继承而不是 `new Picker` / `scene.addPicker(Picker)`。
