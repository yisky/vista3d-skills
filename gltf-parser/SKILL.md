---
name: gltf-parser
description: >
  Parse a retained GLTF resource into an ECS entity tree with GLTFParser.
  Use when manually building entities from a GLTF ref, precompiling shaders, or extracting mesh payloads for instancing.
  适用于从 GLTF 引用手动构建实体树、预编译着色器、或提取网格数据做实例化时。
---

# GLTFParser

## 何时用

已经持有 `ResourceRef<GLTFResource>`，要自己控制解析与实体树构建时，用 `GLTFParser` 的静态方法。

## 最小示例

```ts
import { GLTFParser } from '@vista3d/core';
const glTFRef = await engine.resourceManager.loadGLTF(url);

try {
    const root = GLTFParser.parse(glTFRef, { parent: scene.rootEntity });
    // root 是解析出的根实体
} finally {
    glTFRef.dispose();
}
```

## 限制

- 把 GLTF resource 解析成 ECS 实体树（Entity + ModelRenderer + Animation）。
- 标准 `parse` 会把 Mesh / SkinnedMesh / InstancedMesh（EXT_mesh_gpu_instancing）挂到 `ModelRenderer`。
- `parse` 默认克隆 `glTFRef.resource.scene`（传了 `gltfScene` 则用传入的），geometry 与 material 保持共享。
- 树里出现 `DirectionalLight` / `PointLight` / `SpotLight` 时 `parse` 会抛错。
- `parse` 不接管 `glTFRef`；调用方负责它的生命周期。
- `GLTFParserParams` 可选：`parent`（省略时创建不挂到场景的独立根实体）、`queryMask`（默认 `QueryMask.NONE`）、`renderOrder`（默认 `RenderOrder.NORMAL`）、`castShadow` / `receiveShadow`（默认 `false`）、`useBVH`（保留）、`useAutoInstancing`（默认 `false`）、`autoInstancingExclude`、`transformation`（默认 `{}`）。
- `useAutoInstancing` 只改解析克隆，不改资源模板；`autoInstancingExclude` 按 `Mesh.name` 匹配要排除的节点。
- `parseAndPrecompile` 会克隆场景、按相机串行 `compileAsync`，再调用 `parse`；`cameras` 为空时抛错。
- `precompile` 返回预编译好的克隆根 `Object3D`，供之后传给 `parse` 的第三个参数；它只应用 `castShadow` / `receiveShadow` / `useAutoInstancing` / `autoInstancingExclude`，`parent`、`queryMask`、`renderOrder`、`transformation` 由后续 `parse` 应用；在根被解析前要保持 `glTFRef` 存活。
- `extractMeshData(scene)` 提取每个 Mesh 的 `name`、`guid`、`geometry`、`material` 与根相对 `matrix`；拒绝 `InstancedMesh`、`SkinnedMesh` 与三种灯。
- `extractMeshData` 返回的是场景原生 geometry / material，不会额外 retain。
- `hasSkeleton(object3D)` 在存在 Bone 或 SkinnedMesh 时为 `true`；`hasInstancedMesh(object3D)` 在存在 InstancedMesh 时为 `true`。
- 所有公开方法都是静态方法，不要 `new GLTFParser()`。
