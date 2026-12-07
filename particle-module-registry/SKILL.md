---
name: particle-module-registry
description: >
  Register or look up a custom particle module constructor with
  ParticleModuleRegistry.
  Use when adding a custom module type, or when resolving a registered type
  id to its constructor.
  适用于注册自定义粒子模块构造函数，或按类型 id 取回已注册构造函数时。
---

## 何时用

要注册自定义粒子模块构造函数，或按类型 id 取回已注册构造函数时，使用 `ParticleModuleRegistry`。

## 最小示例

```ts
import { ParticleModuleRegistry } from '@vista3d/particlesystem';

ParticleModuleRegistry.register(moduleConstructor);
```

按类型 id 取回构造函数时：

```ts
import { ParticleModuleRegistry } from '@vista3d/particlesystem';

const moduleConstructor = ParticleModuleRegistry.get(type);
```

## 限制

- 内置模块由粒子系统组装，不在此注册；它们的 `typeId` 为空，本注册表会拒绝。
- 条目不会被移除：没有注销或清空接口，`typeId` 一旦注册，在页面生命周期内一直有效。
- `register` 要求 `typeId` 为非空且尚未注册的字符串。空的 `typeId` 会被拒绝。同一 `typeId` 注册两次总会抛错。
- `get` 对任何没有条目的 `type` 都会抛错，包括空字符串。
