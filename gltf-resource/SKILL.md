---
name: gltf-resource
description: >
  Read a loaded glTF scene graph and its materials through GLTFResource.
  Use when accessing a loaded glTF root, animations, deduped materials, or querying materials by name and predicate.
  适用于读取已加载 glTF 的场景、动画、去重材质，或按名字与条件查询材质时。
---

# GLTFResource

## 何时用

加载 glTF 后要访问场景根、动画或材质时，用 `GLTFResource`。

## 最小示例

```ts
import { GLTFResource } from '@vista3d/core';
const glTFRef = await engine.resourceManager.loadGLTF(url);
// glTFRef.resource 是 GLTFResource
```

## 限制

- 包装 three.js GLTFLoader 的完整结果，持有场景图与动画数据。
- 通过 `subRefs` 持有加载时拆出的全部子资源 ref（材质、纹理、几何）；释放 `GLTFResource` 会级联释放这些 GPU 资源。
- `ResourceManager.loadGLTF()` 会遍历场景树：材质包装成 `MaterialResource`，几何包装成 `GeometryResource`，ref 存入 `subRefs`，在 `disposeNative` 里统一释放。
- 构造时 `subRefs` 已由 `ResourceManager.loadGLTF()` 建好，构造函数接管所有权。
- `nativeObject` 返回场景根 `scene`。
- `scene` 是公开只读的 `THREE.Group`；`animations` 是公开只读的 `AnimationClip[]`。
- `idleMemoryUsage` 用 `includeDependencies=true` 聚合估算，因为空闲时 GLTF 仍通过 `subRefs` 锁定完整依赖链。
- `getMaterials()` 返回去重后的全部原生材质。WebGPU 下是 Node 类型（`material.isNodeMaterial`），不要按经典 PBR 类做 `instanceof`；WebGL 仍是经典材质。
- `getMaterial(name)` 返回第一个名字匹配的材质，找不到返回 `undefined`。
- `findMaterials(predicate)` 返回所有满足条件的材质。
