---
name: particle-system-factory
description: >
  Assemble a ParticleSystem on an entity with ParticleSystemFactory from a
  template object or a template URL.
  Use when restoring a serialized system onto an entity, or when fetching a
  template over HTTP and assembling it.
  适用于按序列化模板在实体上装配 ParticleSystem，或从 URL 拉取模板再装配时。
---

## 何时用

要在实体上按模板装配粒子系统，或从地址读取模板再装配时，使用 `ParticleSystemFactory`。

## 最小示例

```ts
import { ParticleSystemFactory } from '@vista3d/particlesystem';

const system = ParticleSystemFactory.create(entity, template);
```

从地址读取模板时：

```ts
import { ParticleSystemFactory } from '@vista3d/particlesystem';

const system = await ParticleSystemFactory.load(entity, url);
```

## 限制

- 只有静态方法，不要构造 `ParticleSystemFactory`。
- 函数形式的渲染器工厂不能存进模板，模板使用的是现场渲染器的 JSON。
- 未注册的自定义 `type` 会抛错。网格渲染器缺少几何或材质 uuid 也会抛错。
- 找不到的碰撞平面实体会被跳过，网格形状的几何缺失时同样跳过；不是 `MeshShape` 的形状保持不动。
- 碰撞平面按 guid 在 `entity.scene.rootEntity` 下查找。没有 scene 或没有根实体时会跳过，不报错。
- `load` 在 HTTP 响应不成功时抛错。网络失败或 JSON 解析失败由 `fetch` / `response.json()` 拒绝，不是这个方法自己抛出的错。
