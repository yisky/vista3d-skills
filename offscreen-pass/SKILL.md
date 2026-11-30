---
name: offscreen-pass
description: >
  Copy the input buffer into an offscreen render target with OffscreenPass.
  Use when rendering the current frame to a texture, chaining an offscreen target, or managing the pass render target.
  适用于把当前帧渲染到纹理、串联离屏目标、管理 pass 渲染目标时。
---

# OffscreenPass

## 何时用

要把后处理输入缓冲复制到一个离屏 `WebGLRenderTarget` 时，用 `OffscreenPass`。

## 最小示例

```ts
import { OffscreenPass } from '@vista3d/postprocessing';
const pass = new OffscreenPass(renderTarget);
renderer.addPass(pass);
```

`renderer` 是 `PostprocessingSceneRenderer`；`renderTarget` 是外部的 `WebGLRenderTarget`。

## 限制

- 离屏后处理 pass，继承 postprocessing 的 `Pass`。
- `renderTarget` 是公开字段，默认 `null`；构造时可以传入，也可以在 `initialize` / `render` 之前赋值。
- 构造时把 `fullscreenMaterial` 设成 `CopyMaterial`，并设置 `needsSwap = false`，composer 不会交换缓冲。
- `render` 会把 `inputBuffer` 的纹理写进 `fullscreenMaterial.inputBuffer`，再把当前 scene / camera 画到 `renderTarget`。
- `initialize` 会把 `frameBufferType` 写到 `renderTarget.texture.type`；非 `UnsignedByteType` 时设置 `FRAMEBUFFER_PRECISION_HIGH`，是 `UnsignedByteType` 且渲染器输出 sRGB 时把 `texture.colorSpace` 设为 `SRGBColorSpace`。
- `initialize` 要求 `renderTarget` 已设置，`null` 会抛错。
- `dispose()` 只清空 `renderTarget` 引用并释放 `fullscreenMaterial`；它不会 dispose `renderTarget`，目标纹理的生命周期由调用方管理。
