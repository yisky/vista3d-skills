---
name: instanced-model-renderer
description: >
  Render dense repeated GLTF models with InstancedModelRenderer and per-instance transforms.
  Use when loading a static model through Scene.loadInstancedGLTF, updating one instance transform, or adjusting shared materials.
  适用于批量渲染静态模型、更新单个实例变换、调整共享材质时。
---

# InstancedModelRenderer

## 何时用

要把同一个静态 GLTF 模型批量渲染成大量实例，并分别控制每个实例的变换时，用 `InstancedModelRenderer`。

## 最小示例

```ts
import { InstancedModelRenderer } from '@vista3d/core';
const root = await scene.loadInstancedGLTF(url, {
    instanceTransformations
});
```

## 限制

- 通常不需要手动添加：`Scene.loadInstancedGLTF(url, params)` 会创建它，并为每个源 Mesh 建一个 `InstancedMesh`，各实例共享 geometry / material。
- 组件启用时，`InstancedMesh` 会挂到实体的 `Transform.object3D` 下。
- `instanceTransformations` 必填，数组长度就是实例数；构造时读取，之后再改这个数组不会更新实例，运行时改用 `setInstancedTransformationAt`。
- `Scene.loadInstancedGLTF` 拒绝空 `instanceTransformations`。
- 只支持静态模型：构造时通过 `GLTFParser.extractMeshData` 取网格；`SkinnedMesh` / `InstancedMesh` / 灯光等不支持的源场景会抛错。
- `resource` 会克隆一份 ref，调用方可以在构造后释放原始 ref。
- 继承的 `transformation` 构造参数不会被本组件应用；`Scene.loadInstancedGLTF` 在创建根实体时应用它。
- `castShadow` / `receiveShadow` 默认 `false`，构造时传入，或用同名 setter 写到所有 `InstancedMesh`；两者只有 setter，没有 getter。
- `visible` 的 setter 设置所有 `InstancedMesh`；getter 读第一个，空列表返回 `false`。
- `meshes` 与 `object3D` 每次调用都返回新数组，里面的 `InstancedMesh` 实例相同。
- `setInstancedTransformationAt(index, transformation, worldSpace = false)` 会更新所有 `InstancedMesh` 的该实例；`index` 超出 `[0, mesh.count)` 会抛错；它不会标记 `instanceMatrix.needsUpdate`，运行时更新后需要在每块 `InstancedMesh` 上自行设置。
- `raycast(raycaster)` 只检测可见 `InstancedMesh`，返回距离最近的命中；没有命中时返回 `undefined`。
- `cloneMaterial(name)` 克隆指定名字的材质并重定向所有使用它的 `InstancedMesh`；重复调用返回已有 clone；找不到时返回 `undefined`。
- `restoreMaterial(name)` 恢复共享材质并 dispose clone；没有 clone 时 no-op。
- `replaceAllMaterials(material)` 替换所有 `InstancedMesh` 的材质；`revertAllMaterials()` 按构造时记录的名字恢复。
- 继承 `Renderer` 的 `renderOrder` 默认 `RenderOrder.NORMAL`、`queryMask` 默认 `QueryMask.NONE`；`queryMask` 不设置就不参与 `Scene.pick` / `Scene.boxSelect`。
