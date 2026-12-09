---
name: sprite-renderer
description: >
  Add a THREE.Sprite on an entity with SpriteRenderer.
  Use when attaching a sprite, binding a texture slot, or setting the UV anchor.
  适用于挂精灵、绑贴图槽或改锚点时。
---

# SpriteRenderer

## 何时用

要把精灵挂到实体上时，用 `SpriteRenderer`。

## 最小示例

```ts
import { SpriteRenderer } from '@vista3d/core';
const entity = scene.rootEntity.createChild();
entity.addComponent(SpriteRenderer, {
    material: {
        map
    }
});
entity.removeComponent(SpriteRenderer);
```

## 限制

- 组件自己创建 `THREE.Sprite` 和后端对应的精灵材质，挂到实体 Transform 下。贴图槽收贴图、`TextureResource` 或 URL。几何体共享，不释放。外观走 `material`，尺寸走 `transformation.scale`。
- 省略的材质字段走 THREE.SpriteMaterial / SpriteNodeMaterial 默认值。WebGL 用 SpriteMaterial，忽略 `rotationNode` / `scaleNode`；WebGPU 用 SpriteNodeMaterial。
- `map` 赋上的贴图用 `SRGBColorSpace`；`null` 清空。原生贴图按原样使用；`TextureResource` 留到清空槽或拆组件；字符串经 `ResourceManager.loadTexture` 加载。URL 还在加载时读到 `null`。再赋值或拆组件会丢掉进行中的 URL 加载；失败打 `SpriteRenderer texture load failed`，槽保持空。
- `alphaMap` 赋上的贴图用 `NoColorSpace`；用贴图颜色，RGB/RGBA 源采样绿色通道。加载中读 `null`；再赋值或拆组件丢掉 in-flight；失败同样打日志、槽空。
- `center` 默认 `(0.5, 0.5)` 是中点，`(0, 0)` 是左下。写入会 copy，读到的是内部向量。
- `count` 默认 `1`，只在 WebGPURenderer 上使用。
- `material` 由组件创建，只读。
- `raycast` 返回最近命中；没有 sprite 或不可见、没有命中则为 `undefined`。
- `destroyGraphics()`：释放贴图槽引用并 dispose 精灵材质。共享 geometry 不释放。
