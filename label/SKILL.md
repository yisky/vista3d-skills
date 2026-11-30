---
name: label
description: >
  Add a screen-space label with text or an icon using Label.
  Use when showing a label on an entity, adjusting its text, icon, origin, offset, visibility, or distance fade.
  适用于在实体上显示屏幕标签、调整文字或图标、设置原点偏移与距离淡出时。
---

# Label

## 何时用

要在实体上显示屏幕空间的文字或图标标签时，用 `Label`。

## 最小示例

```ts
import { Label } from '@vista3d/core';
const entity = scene.rootEntity.createChild();
const label = entity.addComponent(Label, {
    text: { content, font: fontUrl }
});
```

## 限制

- 屏幕空间标签：空 Group 只作为锚点，图标与文字画在场景批次 mesh 上；朝向走 `Transform` / `Renderer`。
- 构造时省略 `transformation.position`，会锚定在实体 AABB 的顶部中心。
- `text.content` 必填；`text.font` 是 `.ttf` / `.otf` / `.woff` URL，不传时文字画不出来，Core 不内置字体。
- 字体与图标都异步加载，赋值当下还未到位，且没有完成回调。
- `text` 赋值只覆盖传入字段，传 `undefined` 清除；修改 `content` 或 `font` 会异步重载。
- `text` 默认：`color` 为 `'#ffffff'`、`size` 为 `32`、`lineHeight` 为 `1.2`、`visible` 为 `true`。
- `outline` 传对象会整体替换，传 `null` 关闭，省略保持不变；`outline.width` 必填，`outline.color` 默认 `'#000000'`，宽度建议不超过字号的 10%。
- `maxWidth` 不设置时只按 `\n` 换行。
- `image.map` 必填；`image` 赋值同样只覆盖传入字段，传 `undefined` 清除。
- `image` 默认：`color` 为 `'#ffffff'`、`visible` 为 `true`；`width` / `height` 省略时使用 `size`，`size` 默认 `32`。
- `text` / `image` 的 getter 返回字段快照；修改后要整体赋回。
- `horizontalOrigin` 默认 `HorizontalOrigin.CENTER`，`verticalOrigin` 默认 `VerticalOrigin.BOTTOM`，`textAlign` 默认 `TextAlign.RIGHT`。
- `offset` 是整体像素偏移；setter 复制传入向量，getter 返回内部向量，原地改 `.x` / `.y` 会在下一帧写入批次。
- `sizeScale` 与 `opacity` 默认都是 `1`；`occluded` 默认 `false`，控制场景几何是否遮挡标签。
- `visible` 默认 `true`；setter 同时写批次 slots，只切换锚点 Group 无法隐藏图标。
- `visibleDistance` 默认 `-1`，`≤0` 表示不限制；`autoCulling` 默认 `false`，开启后做屏幕矩形重叠剔除；`weight` 默认 `0`，值越高越优先保留。
- `raycast(raycaster)` 做屏幕像素矩形拾取，命中选中锚点而不是批次 mesh；被重叠剔除的标签不命中。
- 继承 `Renderer` 的 `renderOrder` 默认 `RenderOrder.NORMAL`、`queryMask` 默认 `QueryMask.NONE`。
