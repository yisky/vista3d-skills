---
name: none-particle-renderer
description: >
  Draw no particle mesh with NoneParticleRenderer, leaving only trails
  or nothing on screen.
  Use when a particle system should skip the particle mesh and GPU upload,
  and draw only trails, or nothing at all.
  适用于粒子系统不画粒子网格、只要拖尾或什么都不画时。
---

## 何时用

要让粒子系统不画粒子网格，只保留拖尾，或什么都不画时，使用 `NoneParticleRenderer`。

## 最小示例

```ts
import { ParticleSystem, ParticleSystemRenderMode } from '@vista3d/particlesystem';

entity.addComponent(ParticleSystem, {
    renderer: { renderMode: ParticleSystemRenderMode.NONE }
});
```

## 限制

- 渲染器不是 ECS 组件，由粒子系统持有一个实例。
- 没有粒子网格，也不做 GPU 上传。
- `renderMode` 在构造后不再改变。
- `clear` 仍会清空存活列表和包围盒，避免停止后留下过期的 AABB。
- `dispose` 会丢掉系统和对象引用；没有可释放的 GPU 网格。
- 本渲染器没有网格，因此没有 `object3D`。
