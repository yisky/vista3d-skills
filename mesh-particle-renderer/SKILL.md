---
name: mesh-particle-renderer
description: >
  Draw one instanced mesh per live particle with
  MeshParticleRenderer.
  Use when a particle system should render cloned geometry and
  material as instanced meshes, including optional shadow flags.
  适用于粒子系统要以克隆的几何与材质按实例化网格绘制粒子时。
---

## 何时用

要把粒子画成实例化网格时，使用 `MeshParticleRenderer`。

## 最小示例

```ts
import { ParticleSystem, ParticleSystemRenderMode } from '@vista3d/particlesystem';

entity.addComponent(ParticleSystem, {
    renderer: {
        renderMode: ParticleSystemRenderMode.MESH,
        geometry,
        material
    }
});
```

## 限制

- 渲染器不是 ECS 组件，由粒子系统持有一个实例。
- `renderMode` 在构造后不再改变。
- 按年龄排序在 `update` 里进行；按距离和深度排序在 `updateByCamera` 里进行。
- `flipProbability` 是各轴在 `[0, 1]` 内的生成翻转概率。
- `clear` 会丢掉所有存活粒子并清空包围盒，使停止后 GPU 网格和 AABB 不再保留上一帧。
- 会克隆给定的几何与材质，再为每个存活粒子画一个实例。没有 `Mesh` 对象，也不做模型加载。构造时从几何、材质和可选的阴影标志创建。
- 每帧把位置、旋转（外加生成翻转，按轴旋转 180°）、尺寸和颜色写入实例矩阵和实例颜色属性。WORLD 模拟会把世界坐标转回渲染器局部空间，使粒子不跟随发射器。
- 克隆出的 GPU 资源由本渲染器持有，并随它一并释放。
- WebGPU 下实例矩阵溢出由 three.js 处理（UBO 或交错属性）。
- `geometry` 是源几何；InstancedMesh 使用其克隆，模板保存的是该几何的 uuid。
- `material` 是源材质，或按子网格各一份材质。
