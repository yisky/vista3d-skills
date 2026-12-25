---
name: model-renderer
description: >
  Render a GLTF model made of multiple meshes with ModelRenderer.
  Use when loading models through Scene.loadGLTF, or adjusting their materials, morph targets, or picking.
  适用于通过 Scene.loadGLTF 加载多网格模型、调整材质或 morph target、对模型做拾取时。
---

# ModelRenderer

## 何时用

要通过 `Scene.loadGLTF` 加载多网格 GLTF 模型，并访问其材质、morph target 或拾取能力时，用 `ModelRenderer`。

## 最小示例

```ts
import { ModelRenderer } from '@vista3d/core';
const root = await scene.loadGLTF(url);
// 模型中的 Mesh / SkinnedMesh / InstancedMesh 实体已自动持有 ModelRenderer
```

## 限制

- 通常不需要手动添加：`Scene.loadGLTF(url, params)` 加载后，Mesh / SkinnedMesh / InstancedMesh 会自动挂上 `ModelRenderer`，并返回根实体。
- 手动挂载时 `resource` 与 `meshes` 必填；`meshes` 必须已经挂在 `entity.transform.object3D` 下，组件不会重新挂载它们；`resource` 会克隆一份 ref，调用方可以在构造后释放原始 ref。
- 渲染多个 Mesh 组成的 GLTF 模型，挂在实体的 `Transform.object3D` 下；提供材质 clone/restore、morph-target 影响、射线拾取与变换辅助。
- 继承的 `transformation` 构造参数不会被应用；要设置位置、旋转、缩放请用 `entity.transform`。
- `castShadow` / `receiveShadow` 默认 `false`，构造时传入，或用同名 setter 写到所有 mesh；两者只有 setter，没有 getter。
- `visible` 的 setter 设置所有 mesh；getter 读第一个 mesh，空列表返回 `false`。
- `object3D` 返回与 `meshes` 相同的 mesh 数组；`meshes` 只读。
- 继承自 `Renderer` 的 `setPosition` / `setScale` / `setRotation` / `setQuaternion` / `translate` 作用在内部 Object3D 上，对本组件是 no-op；改用读写 `entity.transform` 的 `position` / `scale` / `rotation` / `quaternion` 访问器、`setTransformation` 或 `entity.transform`。
- `setMorphTargetInfluence(target, influence, smoothing = 1)` 把 `influence` 钳制在 `[0, 1]`，只影响定义了该 target 的 mesh。
- `raycast(raycaster)` 只检测可见 mesh，返回距离最近的命中；没有命中时返回 `undefined`。
- `cloneMaterial(name)` 克隆指定名字的材质并重定向所有使用它的 mesh；重复调用返回已有 clone；找不到时返回 `undefined`。
- `restoreMaterial(name)` 恢复共享材质并 dispose clone；没有 clone 时 no-op。
- `replaceAllMaterials(material)` 替换所有 mesh 的材质；`revertAllMaterials()` 按构造时记录的名字恢复。
- `replaceMeshMaterial(meshName, material)` 替换所有 `mesh.name` 等于 `meshName` 的 mesh；不接管材质；找不到 no-op。`revertMeshMaterial(meshName)` 按构造时记录的名字恢复那些 mesh，有 `cloneMaterial` 克隆则优先；找不到或没记录 no-op。
- 继承 `Renderer` 的 `renderOrder` 默认 `RenderOrder.NORMAL`、`queryMask` 默认 `QueryMask.NONE`；`queryMask` 不设置就不参与 `Scene.pick` / `Scene.boxSelect`。
