---
name: light-probe-group
description: >
  Bake position-dependent diffuse GI with a 3D LightProbeGroup.
  Use when adding a grid of irradiance probes, rebaking after resize, baking from another Scene, or setting overlap priority.
  适用于给场景添加三维光照探针网格、调整体积后重烘焙、从另一场景采光、或设置重叠优先级时。
---

# LightProbeGroup

## 何时用

要在场景里铺一组三维 irradiance probe、把位置相关的漫反射 GI 烘焙进场景（可采构造场景或另一 `Scene`）时，用 `LightProbeGroup`。

## 最小示例

```ts
import { LightProbeGroup } from '@vista3d/core';
const group = new LightProbeGroup(scene);
await group.bake();
group.dispose();
```

## 限制

- 不是 ECS 组件：用 `new LightProbeGroup(scene, params)` 创建，然后 `bake()`，最后 `dispose()`；不要用 `addComponent`。
- 构造只创建原生网格与调试 helper，加进构造场景的 `Scene.native`，不会烘焙。`bake()` / `bake(options)` 采构造场景；`bake(scene)` / `bake(scene, options)` 采传入的 `Scene`。renderer 始终是构造场景的 engine。再次 `bake` 会原地重烘焙。
- `bake` 会临时把捕获场景的 `native.matrixWorldAutoUpdate` 设为 `true` 再还原；捕获场景不是构造场景时，两边都会开关。
- 修改 `width` / `height` / `depth` 后需要再次 `bake()`；probe 数量在构造时固定，要改密度只能重建 group。
- 体积以 `position` 为中心，每个 probe 位于所在 cell 的中心。
- WebGPU 使用 `LightProbeGrid`，WebGL 使用 `LightProbeGridWebGL`。
- 构造参数默认：`width` / `height` / `depth` 为 `1`，`widthProbes` / `heightProbes` / `depthProbes` 为 `Math.max(1, Math.round(对应尺寸))`，`position` 为 `(0, 0, 0)`，`showProbes` 为 `false`，`enabled` 为 `true`。
- `enabled` / `showProbes` 控制网格与调试 helper 的可见性；`priority` 控制重叠优先级，重叠处优先级最高的网格点亮该片元。
- `bake(options?)` 的默认值：`cubemapSize` 为 `8`（WebGPU 要求是 4 的倍数）、`near` 为 `0.1`、`far` 为 `100`、`bounces` 为 `0`、`start` 为 `0`、`count` 默认为剩余 probe 数、`pass` 为 `0`。
- 分段烘焙（指定 `start` / `count` / `pass`）要求 `bounces` 为 `0`。
- `dispose()` 会移除并释放网格与 helper。
