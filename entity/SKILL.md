---
name: entity
description: >
  Create entities and build a parent/child tree that carries components.
  Use when constructing an Entity, adding or removing components, creating children, or destroying a subtree.
  适用于创建 Entity、增删组件、建子实体、销毁子树时。
---

# Entity

## 何时用

要建实体、往实体上挂组件、组织父子层级，或在销毁时连带回收子树时，用 `Entity`。

## 最小示例

```ts
import { Entity } from '@vista3d/core';
const entity: Entity = scene.rootEntity.createChild();
```

## 限制

- 场景根实体从 `scene.rootEntity` 取；新建实体走 `createChild`（它内部 `new Entity` 再 `addChild`）。
- 构造时会自动挂一个 `Transform`：构造函数创建 `Transform`，所有 `params` 字段可选并回落到默认值。
- 生命周期顺序是：构造（建 `Transform`）→ 加组件 → 挂到树上（`createChild` / `addChild` 会把子实体打开）→ `destroy`（递归清理）。之后要用 `setActive` 切换；`createChild` 之后不要再调一次。
- `setActive` 只改自身的 active 标志；层级是否激活还取决于是否挂在场景上以及父级是否激活。
- `addComponent` 会执行依赖检查；`removeComponent` 会执行反向依赖检查，并通过 `Component.destroy` 销毁实例。
- `removeAllComponents` 会移除除必需的 `Transform` 之外的所有组件。
- `createChild` / `addChild` 会把子实体打开。
- `removeChild` / `removeAllChildren` 只解除父子关系，不销毁子实体。
- `destroy` 会连带销毁该实体的组件与整个子树。
- `getLocalBounds` / `getWorldBounds` 的第二个参数为 `true` 时才把后代算进去。
- 静态查找（`findByGUID` / `findByName` / `findByComponent` / `findByCondition` / `traverse`）都从给定的 `root` 往下遍历。
- `scene`、`activeSelf`、`activeInHierarchy`、`isRoot` 是只读属性；`visible` 读写的是实体 Object3D 子树的可见性。