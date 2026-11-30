---
name: transform
description: >
  Move, rotate, and scale an entity through its required Transform component.
  Use when reading or writing an entity's position, scale, rotation, or quaternion, or when walking the parent/child hierarchy.
  适用于读写实体的位置、缩放、旋转、四元数，或遍历父子层级时。
---

# Transform

## 何时用

要移动、旋转、缩放实体，或读写父子层级时，用实体上的 `Transform`。

## 最小示例

```ts
import { Transform } from '@vista3d/core';
const transform: Transform = entity.transform;
```

## 限制

- 每个 `Entity` 都有且只有一个 `Transform`，由 `Entity` 构造函数通过 `addComponent` 创建，直接取 `entity.transform` 即可。
- 世界矩阵惰性更新：改动本地 TRS 会经 `worldMatrixNeedsUpdate` 入队，由 `ComponentsManager` 每帧批量更新。
- 直接改 `object3D` 的 `matrix` / `matrixWorld` 不会自动标脏，需要自己调 `worldMatrixNeedsUpdate`。
- `position` / `scale` / `rotation` / `quaternion` 的 getter 返回的是 `object3D` 上的实时引用；原地写入也会标脏。
- 对应的 setter 会通过 `setTransformation` 写值并标脏。
- 世界取值方法（`getWorldPosition` / `getWorldScale` / `getWorldQuaternion` / `getWorldDirection`）会先把脏的祖先刷新一遍，再写入传入的 `target` 并返回它。
- `parent` 的 setter 走 `addChild`，会同步 Object3D 层级。
- `removeChild` / `removeAllChildren` / `removeFromParent` 返回 `Transform` 自身，便于链式调用。
