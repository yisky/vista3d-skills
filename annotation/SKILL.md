---
name: annotation
description: >
  Pin a caller-supplied HTML element to an entity with Annotation.
  Use when attaching DOM annotations to scene entities, following a camera, or configuring their offset, visibility range, and overlap culling.
  适用于把 HTML 元素挂到场景实体、跟随相机、配置偏移与可见范围时。
---

# Annotation

## 何时用

要把调用方提供的 `HTMLElement` 固定到实体的某个局部点、并让它跟随相机显示时，用 `Annotation`。

## 最小示例

```ts
import { Annotation } from '@vista3d/core';
const annotation = entity.addComponent(Annotation, { domElement: el });
```

## 限制

- 屏幕空间 HTML 标注：把调用方传入的 `HTMLElement` 钉到实体的局部点，用 CSS `transform` 跟随屏幕。
- 不支持多相机：一个 `Annotation` 只跟随一个相机。
- 组件会把元素写成 `position:absolute; left:0; top:0`，并自行写 `display`、`transform`、`zIndex`、`opacity`；挂载期间不要依赖自己的这些样式值，构造时捕获的值会在销毁时恢复。
- 元素没有父节点时挂到 `engine.viewport`；viewport 是 canvas 时挂到 canvas 的父元素。canvas viewport 必须有父元素，否则构造抛错；定位父元素的左上角必须与 canvas 左上角重合。
- 构造后 DOM 保持隐藏，直到目标相机首次渲染；目标相机不是活动的屏上相机、锚点在相机背后或像素视口之外、或 `visibleRange` 把不透明度淡到 0 时，也会隐藏。
- `domElement` 必填，缺少时构造抛错。
- `camera` 可省略，省略时跟随 `scene.mainCamera`；目标必须是 `scene.activeCameras` 中且没有 `renderTarget` 的相机，否则 DOM 保持隐藏。
- `camera` 的 getter 在未设置时返回当时的 `scene.mainCamera`。
- `position` 是相对实体 Transform 的局部偏移；省略时锚定在实体 AABB 的顶部中心，AABB 为空时偏移保持在局部原点。
- `position` / `offset` / `visibleRange` 的 getter 返回内部向量，原地修改不会标脏；要生效需赋一个新向量。
- `offset` 是 CSS 像素偏移，默认 `(0, 0)`。
- `horizontalOrigin` 与 `verticalOrigin` 默认都是 `HorizontalOrigin.CENTER` / `VerticalOrigin.CENTER`。
- `visible` 默认 `true`，只表示调用方是否想显示，不反映重叠剔除或视锥裁剪。
- `visibleRange` 默认 `(0, Infinity)`：`x` 是近距、`y` 是远距；超出区间后不透明度在 `min((far - near) * 0.5, 500)` 个世界单位内线性淡出，到 0 时隐藏。
- `autoCulling` 默认 `false`；开启后用 CSS 屏幕矩形做重叠剔除，碰撞只隐藏 DOM，不写 `visible`；`weight` 默认 `0`，越高越优先保留。
- `onBeforeCameraRender` 在目标相机绘制前钉住 DOM；其他相机直接返回。`onEnable` 写一次样式，`onDisable` 隐藏 DOM，`onDestroy` 恢复样式且只移除自己挂载的节点。
