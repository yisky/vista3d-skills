---
name: particle-system
description: >
  Simulate and render a CPU particle system with ParticleSystem.
  Use when adding a particle system to an entity, controlling playback, or configuring built-in modules.
  适用于给实体添加粒子系统、控制播放、配置内置模块时。
---

# ParticleSystem

## 何时用

要给实体挂一个由内置模块驱动的 CPU 粒子系统时，用 `ParticleSystem`。

## 最小示例

```ts
import { ParticleSystem } from '@vista3d/particlesystem';

const system = entity.addComponent(ParticleSystem, {
    maxParticles: 2000,
    playOnAwake: true,
    renderer: { map: textureUrl }
});

system.main.startLifetime.constant = 2;
system.main.startSpeed.constant = 1.5;
system.main.startSize.constant = 0.5;
system.emission.rateOverTime.constant = 30;
```

## 限制

- 粒子系统组件，继承 `Renderer`；持有内置模块、一个粒子渲染器与可选的拖尾网格。
- 模拟在 CPU 上运行；渲染器与拖尾是额外的 draw，挂在该组件的 Group 下。
- 构造参数默认：`maxParticles` 为 `5000`、`useAutoRandomSeed` 为 `true`、`playOnAwake` 为 `false`。
- `renderer` 可传选项对象或工厂函数；省略时使用 Billboard 渲染器。
- `particleRenderer` 是私有字段，`renderer` 只在构造时生效；构造后不能更换渲染器。
- `renderer.map` 接受 `Texture` 或 URL 字符串；不设置时粒子是没有贴图的白色 quad。
- `modules` 配置内置模块，缺失的模块保持默认值；`customModules` 在内置模块之后运行，并在本系统上初始化。
- `maxParticles` 是只读上限，`MainModule.maxParticles` 会被钳制到不超过它。
- `main`、`emission`、`shape` 等模块字段都是只读引用；改字段，不要替换模块对象。例如模块参数是 `MinMaxCurve`，可以直接改 `main.startLifetime.constant`。
- `playOnAwake` 为 `true` 时在组件启用后调用 `play()`；为 `false` 时需要手动调用 `system.play()`。
- `randomSeed` 是只读 getter；`useAutoRandomSeed` 为 `true` 时每次 `play()` 都会抽新种子。
- `play()` 回收存活粒子、重置 burst 与 birth 实例、采样起始延迟，并在需要时预热。
- `pause()` 暂停时间与发射，存活粒子保留到 `stop()`。
- `stop()` 停止播放、回收所有存活粒子并清空 GPU 网格。
- `prewarm()` 以 60 FPS 预模拟一个 `MainModule.duration`；非循环系统为 no-op，且不会改写起始延迟配置。
- `triggerSubEmitter()` 为每个存活粒子排队 MANUAL burst 并立即执行，不要求 `SubEmittersModule.enable`。
- `addParticleModule` 把自定义模块追加到内置列表之后并初始化；`removeParticleModule` 移除并销毁它。
- `toJSON()` 输出模板；本类没有 `fromJSON`，恢复请用 `ParticleSystemFactory.create` / `load`。
