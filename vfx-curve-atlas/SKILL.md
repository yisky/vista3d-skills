---
name: vfx-curve-atlas
description: >
  Allocate, mark dirty, and bake curve atlas rows with VFXCurveAtlas.
  Use when assigning atlas rows to a curve owner, marking curves dirty
  after edits, or writing registered curves into a DataTexture.
  适用于给曲线拥有者分配图集行、在改曲线后标记脏、或把已登记曲线写入 DataTexture 时。
---

## 何时用

要给曲线拥有者分配图集行、在改曲线后标记脏、或把已登记曲线写入贴图时，使用 `VFXCurveAtlas`。

## 最小示例

```ts
import { VFXCurveAtlas } from '@vista3d/particlesystem';

atlas.allocate(owner);
atlas.markChanged();
atlas.bake(curveAtlas);
atlas.remove(owner);
```

## 限制

- 共享贴图尺寸为 `ATLAS_WIDTH` × `ATLAS_HEIGHT`，一行一条曲线。标量写入 `R` = low、`G` = high。渐变写入 RGBA。前 `MAX_BURSTS` 行保留给 burst 数量曲线。本对象不持有 `DataTexture`，由调用方传给 `bake`。移除拥有者会丢掉映射条目，且不回收行号。
- `allocate` 为拥有者分配图集行，并把归一化行值写入各个槽。拥有者是上下文、块或形状。没有槽时不做操作。再次分配会覆盖映射并占用新行，旧行不回收。行 uniform 使用 `(row + 0.5) / ATLAS_HEIGHT`，以便采样打到 texel 中心。
- `remove` 丢掉该拥有者的行映射，不回收行号。
- 编辑 `MinMaxCurve` 或 `MinMaxGradient` 不会通知本图集，调用方必须调用 `markChanged`，以便下一次 `bake` 重写贴图。
- `bake` 把已登记曲线写入 `curveAtlas`。没有标记为脏时立即返回。标量行把 low/high 存在 `R`/`G`，`B`/`A` 为 `0`。渐变行存储求值后的 RGBA。贴图为 `ATLAS_WIDTH` × `ATLAS_HEIGHT`、RGBA float。
