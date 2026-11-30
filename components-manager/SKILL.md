---
name: components-manager
description: >
  Schedule component lifecycle callbacks for a scene with ComponentsManager.
  Use when inspecting which components are scheduled, or calling lifecycle callbacks from an engine subclass.
  适用于查看场景内被调度的组件，或在引擎子类里驱动这些回调列表时。
---

# ComponentsManager

## 何时用

要了解场景里哪些组件被排进了生命周期回调列表，或在自定义引擎子类里驱动这些列表时，用 `ComponentsManager`。

## 最小示例

```ts
import { ComponentsManager } from '@vista3d/core';
const componentsManager: ComponentsManager | undefined = scene.componentsManager;
```

## 限制

- 由场景持有：`scene.componentsManager` 是随根实体一起创建的组件调度器，类型为 `ComponentsManager | undefined`。
- 内部维护若干按回调分类的列表：脚本的 start / update / lateUpdate / render / physics 五类，以及动画、渲染器、待更新世界矩阵的组件。
- 组件在启用时通过 add 系列注册、禁用时通过 remove 系列注销。
- `call*` 系列每帧遍历对应列表并调用回调。
- `callScriptOnStart` 只调用仍需 onStart 的脚本。
- `callScriptOnUpdate` 只调用已 started 的脚本的 `onUpdate`。
- `dispose()` 会释放所有调度列表并清空索引。
