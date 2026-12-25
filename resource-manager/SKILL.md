---
name: resource-manager
description: >
  Load, cache, and release textures (including independent KTX2), glTF, LUT, and other resources with ResourceManager.
  Use when loading assets through engine.resourceManager, tuning idle-memory recycling, or checking resource memory stats.
  适用于通过 engine.resourceManager 加载资源、调整空闲回收策略、查看资源内存统计时。
---

# ResourceManager

## 何时用

要通过引擎加载纹理、glTF、LUT 等资源，或调整空闲资源回收策略时，用 `ResourceManager`。

## 最小示例

```ts
import { ResourceManager } from '@vista3d/core';
const textureRef = await engine.resourceManager.loadTexture(url);
```

## 限制

- 引擎持有的单例，通过 `engine.resourceManager` 使用，由 `Engine` 内部创建，不要自己 `new`。
- 负责加载、缓存、引用计数与 GPU/CPU 资源生命周期；加载接口委托给 three.js loader，并包装成 `Resource` 子类。
- `ResourceRef` 负责持有计数：构造时 retain，`dispose()` 时 release；计数归零后资源进入空闲缓存。
- 空闲资源每帧按 LRU、内存预算与时间预算渐进回收，避免单帧卡顿。
- 维护原生对象到 resourceID 的映射，`disposeNativeResource()` 借此找到对应资源。
- 同一 resourceID 的并发加载会共享同一个 Promise（in-flight 去重），避免重复网络请求。
- 加载失败会按 TTL 缓存，TTL 内不重试。
- `loadTexture` / `loadHDRTexture` / `loadKTX2Texture` / `loadLUT` / `loadCubeTexture` / `loadHDRCubeTexture` / `loadGLTF` / `createMaterialResource` 在管理器不处于 active 时拒绝；`loadAudio` / `loadFile` 直接调用 three.js loader，不受此限制。
- `maxIdleMemoryBytes` 默认 256 MiB；`idleManagedBytes` 超过它时会安排后续帧回收。
- `errorCacheTTL` 默认 `10000` ms，`idleRecycleBatchSize` 默认 `2`，`idleRecycleTimeBudgetMs` 默认 `1.0` ms，`maxIdleLifetimeMs` 默认 `60000` ms。
- `totalManagedBytes` 是已注册资源总量，`idleManagedBytes` 是空闲缓存总量，`memoryStats` 返回两者的细分快照。
- `loadTexture` / `loadHDRTexture` / `loadKTX2Texture` 对同一 URL 且同一组 `LoadTextureParams` 在资源池内共享；`loadTexture` 不统一设置 `SRGBColorSpace`。不同属性是不同资源；属性在加载时传入，不要事后改池内对象。`offset` / `repeat` / `center` 会 copy 到纹理上，调用方保留原向量。`loadLUT` / `loadGLTF` 使用独立缓存键，不会和 `loadTexture` 撞同一 URL。`loadKTX2Texture` 的缓存键前缀是 `ktx2:`，省略 `colorSpace` 保留文件 DFD。
- 使用 Draco / KTX2 / meshopt 时，先 `setDRACOLoader(decoderPath)` / `await setKTX2Loader(transcoderPath)` / `setMeshoptDecoder()`；`workerLimit` 默认 `1`。KTX2 同时给 `loadGLTF` 和 `loadKTX2Texture` 用，只配一次。不用则跳过。
- 独立 `.ktx2`：`await engine.resourceManager.setKTX2Loader(transcoderPath); const ref = await engine.resourceManager.loadKTX2Texture(url);` 或 `const ref = await engine.resourceManager.loadKTX2Texture(url, { colorSpace: SRGBColorSpace });`。未配置、非 `.ktx2`、cube / array / 3D 会抛错。
- WebGPU（`engine.useNodeMaterial`）下首次取 `engine.resourceManager.glTFLoader` 会 `registerGLTFNodeMaterialPlugin`，之后 `loadGLTF` 的材质是 Node 类型，用 `material.isNodeMaterial` 判断，不要按经典 PBR 类做 `instanceof`。自己 `new GLTFLoader()` 才需要：`registerGLTFNodeMaterialPlugin(loader)`。WebGL 不挂，仍是经典材质。
- `loadAudio` 返回 `AudioBuffer`；`loadFile` 返回 `string | ArrayBuffer`。
- `createMaterialResource(material, textureRefs = [], cloneTexture = true)` 手动创建材质资源引用，`textureRefs` 是被绑定的纹理引用。
- `disposeNativeResource(nativeObject, force = false)` 对受管资源或受管子对象代表调用方释放一次 retain；调用方不要再 dispose 对应的 `ResourceRef`；`force` 可绕过计数直接销毁。
- `dispose()` 释放全部资源。
