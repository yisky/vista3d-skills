---
name: spot-light-helper
description: >
  Visualize a sibling SpotLight with SpotLightHelper.
  Use when you need a debug cone from the light toward its target.
  适用于要看见聚光锥体范围时。
---

# SpotLightHelper

## 何时用

要在场景里看见聚光灯指向 `target` 的锥体范围时，用 `SpotLightHelper`。

## 最小示例

```ts
import { SpotLightHelper } from '@vista3d/core';
const entity = scene.rootEntity.createChild();
entity.addComponent(SpotLight);
entity.addComponent(SpotLightHelper);
entity.removeComponent(SpotLightHelper);
```

## 限制

- 必须和 `SpotLight` 挂在同一实体上；缺少该灯时 `addComponent` 会抛错。
- 卸灯之前要先卸本辅助；对灯调用 `removeComponent` 会抛错。
- 画出从灯指向 `target` 的锥体；锥长跟随 `SpotLight.distance`，`distance` 为 `0`（无截止）时锥长按 `1000`；半径是锥长乘 `tan(angle)`。
- 颜色、锥体尺寸和位姿跟随灯的 `PROPERTY_CHANGED`。
- 不可拾取；`raycast` 恒返回 `undefined`。
- 实体上必须先有 `SpotLight`；构造时就会建图形。
