---
name: rect-area-light-helper
description: >
  Visualize a sibling RectAreaLight with RectAreaLightHelper.
  Use when you need a debug rectangle matching the light size and a short -Z emission mark.
  适用于要看见面积光矩形范围和出光方向时。
---

# RectAreaLightHelper

## 何时用

要在场景里看见面积光的宽高、以及沿局部 `-Z` 的出光方向时，用 `RectAreaLightHelper`。

## 最小示例

```ts
import { RectAreaLightHelper } from '@vista3d/core';
const entity = scene.rootEntity.createChild();
entity.addComponent(RectAreaLight);
entity.addComponent(RectAreaLightHelper);
entity.removeComponent(RectAreaLightHelper);
```

## 限制

- 必须和 `RectAreaLight` 挂在同一实体上；缺少该灯时 `addComponent` 会抛错。
- 卸灯之前要先卸本辅助；对灯调用 `removeComponent` 会抛错。
- 画出与灯同宽高的矩形，加一条沿局部 `-Z`（出光轴）的短线。
- `-Z` 短线有上限，只作标记，不是体积。
- 颜色、尺寸和位姿跟随灯的 `PROPERTY_CHANGED`。
- 不可拾取；`raycast` 恒返回 `undefined`。
- 实体上必须先有 `RectAreaLight`；构造时就会建图形。
