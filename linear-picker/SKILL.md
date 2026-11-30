---
name: linear-picker
description: >
  Use the default linear scene pick backend LinearPicker.
  Use when picking or box-selecting with the renderer set registered by Scene, or customizing which renderers are pickable.
  适用于使用场景默认注册的线性拾取后端、或自定义哪些渲染器可被拾取时。
---

# LinearPicker

## 何时用

要用场景默认注册的线性拾取后端做 `Scene.pick` / `Scene.boxSelect`，或调整可拾取谓词时，用 `LinearPicker`。

## 最小示例

```ts
import { LinearPicker } from '@vista3d/core';
const picker = scene.getPicker(LinearPicker);
```

## 限制

- 线性拾取后端：用扁平的 `Set` 扫描 renderer，没有空间索引。
- 适合 renderer 数量不大的场景；数量变大时改用带索引的 picker 后端。
- `Scene` 在构造时默认注册这个 picker。
- `isPickable` 是公开谓词，默认要求 `renderer.entity.visible && renderer.visible`。
- `addRenderer` / `removeRenderer` 增删内部 renderer 集合。
- `pick(raycaster, queryMask = QueryMask.EVERYTHING)` 扫描所有可拾取且掩码匹配的 renderer，调用各自的 `raycast`，返回 `PickResult[]`。
- renderer 的参与条件是 `(renderer.queryMask & queryMask) !== 0`；`QueryMask.NONE`（`Renderer.queryMask` 的默认值）不匹配任何查询。
- `boxSelect(frustum, queryMask = QueryMask.EVERYTHING)` 用视锥测试；`worldBounds` 为空时退化为测试 renderer 的世界坐标点，返回去重后的 `Entity[]`。
- `dispose()` 清空已注册的 renderer 集合。
