---
name: uniforms-lib
description: >
  Provide engine-refreshed shader uniforms with UniformsLib.
  Use when writing a WebGL ShaderMaterial that needs time, viewport, camera, or depth uniforms updated automatically.
  适用于给 WebGL ShaderMaterial 提供自动更新的时间、视口、相机或深度 uniform 时。
---

# UniformsLib

## 何时用

要在 WebGL 引擎中给 `ShaderMaterial` 使用引擎每帧自动更新的通用 uniform 时，用 `UniformsLib`。

## 最小示例

```ts
import { ShaderMaterial } from 'three';
import { UniformsLib } from '@vista3d/core';

const uniforms = engine.uniformsLib;
const material = new ShaderMaterial({
    uniforms: {
        time: uniforms.time,
        resolution: uniforms.resolution
    },
    vertexShader,
    fragmentShader
});
```

## 限制

- 实例由 `WebGLEngine` 持有，通过 `engine.uniformsLib` 使用；WebGPU 路径改用 TSL 节点，不使用这个库。
- 每帧 `WebGLEngine.updateUniforms()` 会调用 `update()` 更新时间；相机与视口相关的 uniform 在相机渲染前刷新。
- 使用这些 uniform 的 `ShaderMaterial` 在渲染时自动拿到新值，不需要手动传值。
- `time` 是 `vec4`：`x` 为总时长、`y` 为 `sin(x)`、`z` 为 `cos(x)`、`w` 为帧间隔。
- `viewport` 是 `vec4`：`x` / `y` 为视口原点，`z` / `w` 为像素尺寸；`resolution` 是同一尺寸的 `vec2`。
- `cameraNearFar` 是 `vec2`：`x` 为近裁剪面、`y` 为远裁剪面。
- `cameraWorldMatrix` 与 `cameraProjectionMatrixInverse` 分别是相机世界矩阵和投影矩阵的逆。
- `cameraDepthTexture` 是可选深度纹理，默认 `null`。
- 所有 uniform 字段都是 `readonly Uniform<T>`；直接把 `Uniform` 对象放进 `ShaderMaterial` 的 `uniforms`。
- `initRectAreaLightUniforms()` 是静态方法，只初始化一次 three.js 的 rect-area-light uniform。
- `update(timeSinceLastFrame, totalTime)` 由引擎每帧调用，通常不要手动调。
