---
name: particle-renderer-registry
description: >
  Register or look up a custom particle renderer constructor with
  ParticleRendererRegistry.
  Use when adding a custom renderer type, or when resolving a registered type
  id to its constructor.
  适用于注册自定义粒子渲染器构造函数，或按类型 id 取回已注册构造函数时。
---

## 何时用

要注册自定义粒子渲染器构造函数，或按类型 id 取回已注册构造函数时，使用 `ParticleRendererRegistry`。

## 最小示例

```ts
import { ParticleRendererRegistry } from '@vista3d/particlesystem';

ParticleRendererRegistry.register(rendererConstructor);
```

按类型 id 取回构造函数时：

```ts
import { ParticleRendererRegistry } from '@vista3d/particlesystem';

const rendererConstructor = ParticleRendererRegistry.get(type);
```

## 限制

- 内置的 Billboard、Mesh、None 由 `renderMode` 选择，不走本表。与内置模块不同，这些内置渲染器带有非空的 `typeId`（`billboard` / `mesh` / `none`），所以 `register` 不会拒绝它们。注册这些 id 仍然没有必要：`ParticleSystem` 会先按 `renderMode` 选取渲染器，之后才会查阅本表。
- 条目不会被移除：没有注销或清空接口，`typeId` 一旦注册，在页面生命周期内一直有效。
- `register` 要求 `typeId` 为非空且尚未注册的字符串。只有字面量为空的 `typeId` 会被拒绝。内置渲染器已使用的 `billboard` / `mesh` / `none` 并不保留；注册其中一个会成功，并改变 `get` 对该 id 的返回值，但不会改变 `ParticleSystem` 实际构建的渲染器——那仍来自 `renderMode`，且会在查阅本表之前检查。没有办法撤销注册，同一 `typeId` 注册两次总会抛错。
- `get` 对任何没有条目的 `type` 都会抛错，包括空字符串。
