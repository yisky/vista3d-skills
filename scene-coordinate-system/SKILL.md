---
name: scene-coordinate-system
description: >
  Convert between source, scene, and world coordinates with SceneCoordinateSystem.
  Use when mapping GIS source coordinates into Three.js scene space, applying RTC offsets, or reading the target SRS descriptor.
  适用于把 GIS 源坐标转换到 Three.js 场景空间、处理 RTC 偏移、读取目标 SRS 描述时。
---

# SceneCoordinateSystem

## 何时用

要在 source、scene 与 world 三层坐标之间转换，或设置 / 查询 RTC 相对中心时，用 `SceneCoordinateSystem`。

## 最小示例

```ts
import { SceneCoordinateSystem } from '@vista3d/core';
const cs: SceneCoordinateSystem = scene.coordinateSystem;
const scenePos = cs.convertSourceToScene(x, y, z);
```

## 限制

- 基础场景坐标系，处理 source / scene / world 三层转换与 RTC。
- 坐标约定：source 左手、X-Y 水平、Z 向上（GIS）；scene 右手、X-Z 水平、Y 向上（Three.js）；world 右手渲染空间，轴向与 scene 相同。
- `convertSourceToScene` 的基础换轴是 `(x, y, z) -> (x, z, -y)`；`convertSceneToSource` 是 `(x, y, z) -> (x, -z, y)`；子类可在此基础上叠加投影。
- `convertSceneToWorld` 在相对中心有效时减去 RTC，否则原样复制；`convertWorldToScene` 则加上 RTC。
- `convertSourceToWorld` / `convertWorldToSource` 分别串联上述两层。
- 相对中心是渲染世界原点在 scene 空间中的位置（RTC）；哨兵值 `-EARTH_PERIMETER` 表示未设置。
- `setRelativeCenter` 设置、`getRelativeCenter` 读取、`resetRelativeCenter` 恢复哨兵、`isRelativeCenterValid` 判断是否已设置。
- 相对中心未设置时，scene 与 world 之间的转换是无操作复制。
- `getTargetSRSDescriptor` 在基类返回 `undefined`；投影子类会覆盖它（例如 WebMercator 到 EPSG:3857）。
- 所有转换方法接收 `x`、`y`、`z` 与可选的 `target: Vector3`；省略 `target` 时新建一个 `Vector3` 返回。
- `Scene` 持有实例并通过 `scene.coordinateSystem` 暴露，通常直接使用它。
