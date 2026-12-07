---
name: mesh-output-context
description: >
  Rasterize particles as instanced meshes with MeshOutputContext.
  Use when drawing particles with a user geometry, or setting the mesh
  color map, transparency, depth write, and blending on a VFX system.
  适用于按用户几何体绘制粒子网格，或设置网格输出的颜色贴图、透明、深度写入与混合时。
---

## 何时用

要按用户几何体栅格化粒子（顶点跟随粒子中心、三轴尺寸与欧拉旋转，无公告板），或设置网格输出的颜色贴图、透明、深度写入与混合时，使用 `MeshOutputContext`。

## 最小示例

```ts
import { NormalBlending } from 'three/webgpu';
import { MeshOutputContext, VFXSystem } from '@vista3d/particlesystem';

entity.addComponent(VFXSystem, {
    output: (system, curveAtlas) => new MeshOutputContext(system, curveAtlas, {
        geometry,
        lights: false,
        transparent: false,
        depthWrite: true,
        blending: NormalBlending
    })
});
```

## 限制

- 持有用户几何体的克隆和一张 Mesh。顶点跟随粒子中心、三轴尺寸与欧拉旋转。无公告板。默认不透明并写入深度。片元 alpha 不做钳制；要做 alpha 渐隐须打开 `transparent`，并通常关掉 `depthWrite`。
- `map` 为颜色贴图，可传 Texture 对象或 URL；传入 `null` 会清除。
- `transparent` 关闭时，blending 被忽略，但片元 alpha 仍会写入颜色附件。预乘画布上 alpha < 1 会透出页面背景。
- 混合模式仅在 `transparent` 时生效。此处不支持 CustomBlending：没有 factor API，因此走 three.js 默认值。
- 本上下文做栅格化，不编译 compute；调用 `compile` 总会抛错。
- `compileNodeGraph` 按当前块列表重建材质节点图，不重建 mesh。`enabled === false` 的静态块会被丢掉；动态块始终编译，并在 `If(enabled)` 上分支。
- `dispose` 释放克隆几何、贴图与材质，不释放调用方传入的几何体。
- `toJSON` 序列化 lights、geometry、混合标志，以及存在时的 map URL。geometry 使用 `BufferGeometry.toJSON`。不写入 indirect args。
- `paramsFromJSON` 还原构造参数。几何体用 `BufferGeometryLoader` 解析。
