---
name: billboard-particle-renderer
description: >
  Draw instanced, camera-facing particle quads with
  BillboardParticleRenderer.
  Use when a particle system should render billboard quads, including unlit
  or lit materials, maps, and soft particles.
  适用于粒子系统要以朝向相机的实例化四边形绘制粒子时。
---

## 何时用

要把粒子画成朝向相机的实例化四边形时，使用 `BillboardParticleRenderer`。

## 最小示例

```ts
import { ParticleSystem, ParticleSystemRenderMode } from '@vista3d/particlesystem';

entity.addComponent(ParticleSystem, {
    renderer: { renderMode: ParticleSystemRenderMode.BILLBOARD, map }
});
```

## 限制

- 渲染器不是 ECS 组件，由粒子系统持有一个实例。
- `renderMode` 在构造后不再改变。
- 按年龄排序在 `update` 里进行；按距离和深度排序在 `updateByCamera` 里进行。
- `flipProbability` 是各轴在 `[0, 1]` 内的生成翻转概率。
- `clear` 会丢掉所有存活粒子并清空包围盒，使停止后 GPU 网格和 AABB 不再保留上一帧。
- `pivot` 在归一化 `[0, 1]` 空间：`x` 为左/中/右，`y` 为下/中/上，默认 `(0.5, 0.5)` 是四边形中心。在拉伸广告牌模式下，`y` 是沿拖尾的支点：`1` 在头部，`0.5` 居中，`0` 在尾部。getter 返回材质内部向量，就地修改会立即生效；要替换请给 setter 赋一个新向量。没有活动材质时（dispose 之后）返回 `(0, 0)`。
- `normalDirection`、`normalMap`、`normalMapType`、`normalScale` 仅在启用灯光时使用。用 `lights: false` 构造时会忽略 `normalDirection` 的 setter；此时（或 dispose 之后）getter 只会出现 `1.0`。`normalScale` 的 getter 在没有活动的光照材质时（dispose 之后，或 `lights` 关闭时）返回 `(0, 0)`，而不是构造时的默认值 `(1, 1)`。
