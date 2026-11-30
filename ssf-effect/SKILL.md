---
name: ssf-effect
description: >
  Add screen-space height fog with SSFEffect.
  Use when configuring fog color, density, height, noise, or in-scattering in a WebGL post-processing pipeline.
  适用于在 WebGL 后处理中配置雾色、密度、高度、噪声与方向散射时。
---

# SSFEffect

## 何时用

要在 WebGL 后处理管线里加入屏幕空间高度雾、并调整雾与方向散射参数时，用 `SSFEffect`。

## 最小示例

```ts
import { SSFEffect } from '@vista3d/postprocessing';

const effect = new SSFEffect({ fogDensity: 0.02 });
effect.mainCamera = camera.native;
renderer.addEffect(effect);
```

`renderer` 是 `PostprocessingSceneRenderer`；`camera.native` 是场景相机。

## 限制

- 屏幕空间雾后处理效果，继承 postprocessing 的 `Effect`，构造时带 `DEPTH` 属性。
- 雾参数都是只写 setter，没有 getter；不要尝试读回 `effect.fogColor`，请自己保存传入值。
- `enabled` 是只写 setter，没有 getter。
- `mainCamera` 是只写 setter，会绑定相机的世界矩阵与投影矩阵；不设置时 `update` 不会推进噪声时间，也不会写相机位置。
- 构造参数默认值：`blendFunction` 为 `BlendFunction.NORMAL`、`resolutionX` / `resolutionY` 为 `Resolution.AUTO_SIZE`、`resolutionScale` 为 `1.0`、`enabled` 为 `true`。
- 雾参数默认值：`fogColor` 为 `'#bccbda'`、`fogMaxOpacity` 为 `1.0`、`fogDensity` 为 `0.02`、`fogHeight` 为 `10.0`、`fogHeightFalloff` 为 `0.25`、`fogStartDistance` 为 `0.0`。
- 噪声与散射默认值：`noiseStrength` 为 `0.1`、`noiseScale` 为 `0.01`、`noiseSpeed` 为 `(0.01, 0.01)`、`inscatteringLightDirection` 为 `(0, -1, 0)`、`directionalInscatteringColor` 为 `'#fff3da'`、`directionalInscatteringExponent` 为 `8.0`、`directionalInscatteringStartDistance` 为 `0.0`。
- `fogMaxOpacity` 会被钳制到 `[0, 1]`。
- `noiseSpeed` 会复制到内部向量，之后再改传入的 `Vector2` 不影响效果。
- `inscatteringLightDirection` 传入后会被归一化。
- `update` 在 `mainCamera` 存在时把 `deltaTime` 累加到噪声时间，并从相机世界矩阵写入相机位置。
- `setSize(width, height)` 设置内部 `Resolution` 的基础尺寸。
