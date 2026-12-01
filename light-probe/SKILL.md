---
name: light-probe
description: >
  Generate a diffuse light probe from a cube map with LightProbe.
  Use when adding spherical-harmonic ambient lighting to a scene from a CubeTexture or cube render target.
  适用于从 CubeTexture 或 cube render target 生成球谐环境光照并加入场景时。
---

# LightProbe

## 何时用

要从 cube map 生成漫反射 light probe、为场景提供环境光照时，用 `LightProbe`。

## 最小示例

```ts
import { LightProbe } from '@vista3d/core';
const lightProbe = new LightProbe(scene, {
    source: cubeTexture
});
lightProbe.dispose();
```

## 限制

- 不是 ECS 组件：用 `new LightProbe(scene, params)` 创建，不要用 `addComponent`。
- 构造时异步开始生成，不返回 Promise；`enabled` 与 `showProbes` 在生成完成后才生效。
- 生成完成前，以及 `dispose()` 之后，`update()` 和两个 setter 都是 no-op。
- `source` 必填：`CubeTexture` 两种引擎都支持；`CubeRenderTarget` 仅 WebGPU；`WebGLCubeRenderTarget` 仅 WebGL。
- 引擎与 source 类型不匹配时会抛错：WebGPU 下传 `WebGLCubeRenderTarget`，错误信息是 `WebGLCubeRenderTarget type parameters are not supported in WebGPU mode`；WebGL 下传 `CubeRenderTarget`，错误信息是 `CubeRenderTarget type parameters are not supported in WebGL mode`。
- `showProbes` 默认 `false`，控制调试 helper 的可见性；`enabled` 默认 `true`，控制生成的 probe 是否可见。
- `update(source)` 重建球谐系数并复制到已有 probe；没有 probe 时 no-op。
- `dispose()` 会移除并释放 probe 与 helper，然后清空引用。
