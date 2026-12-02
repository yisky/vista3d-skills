---
name: directional-light-helper
description: >
  Visualize a sibling DirectionalLight with DirectionalLightHelper.
  Use when you need a debug circle at the light and a line toward its target.
  适用于要看见方向光位置和照射方向时。
---

# DirectionalLightHelper

## 何时用

要在场景里看见方向光的位置、以及它指向 `target` 的方向时，用 `DirectionalLightHelper`。

## 最小示例

```ts
import { DirectionalLightHelper } from '@vista3d/core';
const entity = scene.rootEntity.createChild();
entity.addComponent(DirectionalLight);
entity.addComponent(DirectionalLightHelper);
entity.removeComponent(DirectionalLightHelper);
```

## 限制

- 必须和 `DirectionalLight` 挂在同一实体上；缺少该灯时 `addComponent` 会抛错。
- 卸灯之前要先卸本辅助；对灯调用 `removeComponent` 会抛错。
- 在灯位置画圆，并沿 `position` 指向 `target` 画线。
- 颜色和位姿跟随灯的 `PROPERTY_CHANGED`。
- 不可拾取；`raycast` 恒返回 `undefined`。
- 实体上必须先有 `DirectionalLight`；构造时就会建图形。
