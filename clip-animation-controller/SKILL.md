---
name: clip-animation-controller
description: >
  Control AnimationClips through a THREE.AnimationMixer with ClipAnimationController.
  Use when playing, fading, cross-fading, looping, or time-scaling clips, or reading mixer state by clip name.
  适用于按片段名播放、淡入淡出、交叉淡化、循环或调整时间缩放，以及读取 mixer 状态时。
---

# ClipAnimationController

## 何时用

要用 `THREE.AnimationMixer` 控制一组 `AnimationClip` 的播放、淡入淡出、循环与时间缩放时，用 `ClipAnimationController`。

## 最小示例

```ts
import { ClipAnimationController } from '@vista3d/core';
const controller = new ClipAnimationController(root, clips);
controller.play('Walk');
```

glTF 含动画时，`GLTFParser` 会用根 `Object3D` 与动画片段自动创建这个 controller，并挂到根实体的 `Animation` 上。

## 限制

- 具体 `AnimationController`，底层是 `THREE.AnimationMixer`；提供播放、暂停、停止、淡入淡出、交叉淡化、时间缩放与循环控制。
- 接收片段名的方法在找不到同名片段时是 no-op；对应的 getter 返回 `0` 或 `false`。
- 构造参数 `root` 是 mixer 驱动的根对象，`animationClips` 是片段数组。
- `animationMixer` 返回底层 mixer；`animationClips` 返回片段列表；`animationNames()` 返回片段名。
- `play` / `pause` / `stop` / `reset` 按名字控制片段；`isRunning` / `isScheduled` / `isPaused` 查询状态。
- `setEnabled` 控制 action 启用；`setDuration` / `getDuration`、`setTime` / `getTime`、`setTimeScale` / `getTimeScale`、`setEffectiveTimeScale` / `getEffectiveTimeScale`、`setWeight` / `getWeight`、`setEffectiveWeight` / `getEffectiveWeight` 分别读写对应属性。
- `halt(name, duration)` 在给定时长内把片段停下；`setStartAt` 设定 mixer 时间上的起始点；`setStopAt` 直接改片段时长；`setClampWhenFinished` 控制结束后是否钳制；`setLoop` 设置循环模式与次数。
- `fadeIn` / `fadeOut` 按给定时长淡入淡出；`crossFadeFromTo` 从一段交叉淡到另一段，**两个 action 都应已经在播放**，它只安排淡化；`stopFading` / `stopWraping` 停止淡化或 warp；`syncWith` 同步两个片段；`wrap` 在给定时长内把时间缩放从起始值变到结束值。
- `update(deltaTime)` 推进 mixer，并把所属 `Animation` 的世界矩阵标脏。
- `destroy()` 会 uncache mixer 根、原地清空构造时传入的片段数组，并把 controller 清空；数组之后不要复用，destroy 后也不要再使用 controller。
