---
name: point-light-helper
description: >
  Visualize a sibling PointLight with PointLightHelper.
  Use when you need a debug sphere at a point light's local position.
  适用于要看见点光位置时。
---

# PointLightHelper

## 何时用

要在场景里看见点光的位置时，用 `PointLightHelper`。

## 最小示例

```ts
import { PointLightHelper } from '@vista3d/core';
const entity = scene.rootEntity.createChild();
entity.addComponent(PointLight);
entity.addComponent(PointLightHelper);
entity.removeComponent(PointLightHelper);
```

## 限制

- 必须和 `PointLight` 挂在同一实体上；缺少该灯时 `addComponent` 会抛错。
- 卸灯之前要先卸本辅助；对灯调用 `removeComponent` 会抛错。
- 在灯的局部位置画半径 `size`（默认 `1`）的球；不表示衰减距离。
- 颜色和位置跟随灯的 `PROPERTY_CHANGED`。
- 不可拾取；`raycast` 恒返回 `undefined`。
- 实体上必须先有 `PointLight`；构造时就会建图形。
