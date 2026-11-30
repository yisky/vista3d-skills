---
name: geometry-resource
description: >
  Access a three.js BufferGeometry wrapped as GeometryResource.
  Use when a GLTF load produces geometry resources, reading the underlying BufferGeometry, or tracing geometry cleanup.
  适用于 GLTF 加载产生的几何资源、读取底层 BufferGeometry、了解几何清理时。
---

# GeometryResource

## 何时用

加载 GLTF 后需要拿到被管理的 `THREE.BufferGeometry`，或确认几何资源的生命周期时，用 `GeometryResource`。

## 最小示例

```ts
import { GeometryResource } from '@vista3d/core';
const glTFRef = await engine.resourceManager.loadGLTF(url);
// 加载过程中，几何体会被包装成 GeometryResource
```

## 限制

- 包装 three.js 的 `BufferGeometry`。
- 由 `ResourceManager` 在 GLTF 加载时通过 `wrapGeometry()` 自动创建；目前只有这条创建路径。
- 支持清理 Raycaster 加速结构 `boundsTree`。
- `nativeObject` 返回底层 `geometry`。
- 构造参数里的 `geometry` 是公开只读字段，直接指向该 `BufferGeometry`。
- 继承 `Resource` 的引用计数生命周期，外部通过 `ResourceRef` 持有，不直接操作 `Resource`。
