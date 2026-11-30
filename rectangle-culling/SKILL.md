---
name: rectangle-culling
description: >
  Cull overlapping screen rectangles by weight and distance with RectangleCulling.
  Use when implementing label or annotation overlap culling, running a standalone rect collision pass, or caching per-camera hide results.
  适用于标签或标注的重叠剔除、单独跑一次矩形碰撞、按相机缓存隐藏结果时。
---

# RectangleCulling

## 何时用

要按权重与距离剔除屏幕空间重叠矩形，并按相机缓存结果时，用 `RectangleCulling`。

## 最小示例

```ts
import { RectangleCulling } from '@vista3d/core';
const culling = RectangleCulling.get(scene);

culling.add(participant);
culling.sync(camera.native);

const culled = culling.isCulled(camera.native, participant);
```

每个宿主（通常是 `Scene`）只取一次实例；不要给每个组件 `new` 一个。

## 限制

- 屏幕矩形重叠剔除：权重高者优先；权重相同则距离更近者优先；后插入且与已保留矩形重叠的被剔除，存活者进入 RTree。
- 结果按相机缓存；从不写任何组件的 `visible`。
- `get(owner)` 返回宿主唯一的实例，不存在时创建；`tryGet(owner)` 只返回已有实例。
- `add` 注册参与者，重复添加会被忽略；`remove` 让参与者离开名单，移除组件或关闭剔除时必须调用，否则条目仍会挡住别人。
- roster、矩形或权重变化时调用 `invalidate()`，让所有相机缓存失效；相机姿态或投影变化时调用 `invalidateCamera(camera)`，只失效该相机。
- `sync(camera)` 在缓存过期时重算并缓存，否则直接使用缓存；`getRevision()` 是最近一次重算的代号，非过期的 `sync` 不会增加它。
- `isCulled(camera, participant)` 读取缓存；未参与本轮 `sync` 的按未剔除处理。
- `cull(items)` 单独跑一次碰撞，不读名单也不写缓存；返回与 `items` 等长的 `boolean[]`，`true` 表示被剔除；无效矩形会被跳过。
- 矩形的坐标系由调用方决定，一次剔除必须共享同一像素空间；`distance` 只在权重相同时用于排序。
- 参与者实现 `RectangleCullingParticipant`：`readonly weight` 与 `getCullingRect(camera)`；后者返回 `undefined` 表示本轮不参与。
- `dispose()` 清空名单与缓存，并把实例从宿主表里移除；宿主销毁时调用。
