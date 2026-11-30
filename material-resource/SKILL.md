---
name: material-resource
description: >
  Manage a three.js material and its texture dependencies with MaterialResource.
  Use when loading a material through ResourceManager, updating texture slots by label, or keeping texture bindings alive.
  适用于通过 ResourceManager 加载材质、按 label 更新纹理槽、维持纹理绑定存活时。
---

# MaterialResource

## 何时用

要管理 three.js 材质及其纹理依赖链，或按 slot 替换材质纹理时，用 `MaterialResource`。

## 最小示例

```ts
import { MaterialResource } from '@vista3d/core';
const materialRef = await engine.resourceManager.createMaterialResource(material);
```

## 限制

- 包装 three.js 的 `Material` 及其纹理依赖链。
- 持有原生材质，并通过 `textureRefsValue` 对每个引用的纹理资源做引用计数。
- 保持 GLTF 加载时由 `wrapMaterial()` 建立的纹理-材质绑定在整个资源生命周期内一致。
- 支持按 label 动态更新纹理槽：属性名（如 `'map'`）或 `uniform:${slot}`（如 `'uniform:diffuseMap'`）。
- `nativeObject` 返回底层的 `material`。
- `idleMemoryUsage` 使用 `includeDependencies=true` 聚合估算，包含依赖纹理的内存。
- 构造函数接管 `textureRefsValue` 的所有权，销毁资源时释放这些 ref。
- `updateTextures(updates)` 不 clone 传入的 ref，而是接管其生命周期；调用方如果仍需要该 ref，先 `clone()`。
- `updateTextures` 传 `null` 会清空槽并释放之前持有的 ref。
- 无法解析到可写槽的 label 会警告并跳过，不会抛错，其他条目仍然生效。
- 每次 `updateTextures` 都会让缓存的 `idleMemoryUsage` 失效，下次访问时重算。
- `material` 是公开只读字段。
