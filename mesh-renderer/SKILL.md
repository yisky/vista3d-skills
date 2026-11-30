---
name: mesh-renderer
description: >
  Render a single THREE.Mesh under an entity with MeshRenderer.
  Use when attaching a mesh to an entity, replacing that mesh, or controlling whether the component owns and disposes it.
  适用于把单个 Mesh 挂到实体、替换 Mesh、控制 Mesh 资源释放时。
---

# MeshRenderer

## 何时用

要把一个 `THREE.Mesh` 挂到实体上渲染，并用组件管理它的生命周期时，用 `MeshRenderer`。

## 最小示例

```ts
import { MeshRenderer } from '@vista3d/core';
entity.addComponent(MeshRenderer, { mesh });
```

## 限制

- 用于单个 `THREE.Mesh`：把 Mesh 挂到实体 `Transform.object3D` 下，暴露射线拾取，并用 `ownsMesh` 控制 Mesh 资源生命周期。
- 构造参数 `mesh` 可选；不传时可以先挂组件，之后再设置组件的 `mesh`。
- `ownsMesh` 默认 `true`：组件销毁时释放 Mesh 的 geometry / material；设为 `false` 时由调用方管理生命周期。
- 替换 `mesh` 时会移除旧 mesh（owned 时释放），挂上新 mesh，复制当前 `renderOrder`，并标记世界矩阵待更新。
- `raycast(raycaster)` 对持有的 Mesh 做射线检测，返回距离最近的命中；没有命中时返回 `undefined`。
- 继承 `Renderer` 的变换、`visible`、`renderOrder`、`queryMask`、`picker` 与 `worldBounds` 能力。
- `queryMask` 默认 `QueryMask.NONE`，要参与 `Scene.pick` / `Scene.boxSelect` 的掩码查询需显式设置。
- `renderOrder` 默认 `RenderOrder.NORMAL`，替换 `mesh` 时会写到新 mesh 上。
