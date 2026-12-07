---
name: procedural-sky
description: >
  Add a unit-sphere procedural atmosphere with ProceduralSky.
  Use when attaching a sky dome, texture-plane clouds, an externally written moon, or procedural stars.
  适用于挂程序化天空、贴图云、外部写入的月亮或程序化星星时。
---

# ProceduralSky

## 何时用

要在实体上画单位球大气、贴图云和程序化星星时，用 `ProceduralSky`。

## 最小示例

```ts
import { ProceduralSky } from '@vista3d/core';
const entity = scene.rootEntity.createChild();
entity.addComponent(ProceduralSky);
entity.removeComponent(ProceduralSky);
```

## 限制

- 方向和颜色从外部写。云只有打开且绑了漫反射图才画。默认 `renderOrder` 是 `RenderOrder.BACKGROUND`。
- 构造总会建穹顶；空 `params` 用默认值。
- `exposure` 不缩放月亮、星星、云或太阳圆盘。
- 写 `sunDirection` / `moonDirection` 会 copy 并归一化；读到的是内部向量。
- 写 `cloudDiffuseMapST` / `cloudNormalMapST` 会 copy；读到的是内部向量。
- `cloudEnabled` 打开后仍需有效漫反射图才画。`cloudOptions.enabled` 在漫反射图未绑定时被忽略。
- `cloudDiffuseMap` 在 URL 还在加载时读到 `undefined`。采样用 repeat wrap 的副本，不改源贴图。
- 月亮圆盘的方向和相位从外部写。
- `sunSizeConvergence` 在 `SunMode.SIMPLE` 和 `SunMode.NONE` 下无效。
- `cloudColorBoost`、`cloudNormalStrength` 没有法线图时无效果。
- `starIntensity` 只读，不是星星亮度旋钮；要锁夜晚写 `sunDirection`。
- 不可拾取；`raycast` 恒返回 `undefined`。
- `setProperties` 用嵌套选项更新对应 accessor。太阳或大气变化会标脏 `skyView`；云 uniform 下一帧生效，`cloudsPanorama` 每次 `update` 重写。
- `beforeCameraRender` 在相机不是透视时不写。
