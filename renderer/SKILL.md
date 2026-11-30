---
name: renderer
description: >
  Build a custom renderable component by subclassing Renderer, the abstract base for scene objects.
  Use when implementing a new renderer type, overriding raycast, or reusing transform, render-order, and picker helpers.
  适用于自定义可渲染组件、实现 raycast、复用变换与拾取能力时。
---

# Renderer

## 何时用

要新增一种可渲染对象，并复用统一的 Object3D 变换、渲染顺序、场景挂载与拾取能力时，继承 `Renderer`。

## 最小示例

```ts
import { Renderer } from '@vista3d/core';
class MyRenderer extends Renderer {
    raycast(raycaster) {
        return undefined;
    }
    protected destroyGraphics(): void {}
}
entity.addComponent(MyRenderer);
```

## 限制

- 抽象基类，用继承而不是 `new` / `addComponent(Renderer)`。
- 是所有可渲染对象的基类，封装 Object3D 变换、渲染顺序、场景挂载/卸载、picker 注册与世界包围盒计算。
- 子类持有具体 three.js 对象（Mesh / Line / Points / Sprite 等），并必须实现 `raycast` 与 `destroyGraphics`。
- 抽象方法 `raycast(raycaster: Raycaster): Intersection | undefined` 返回最近命中。
- 抽象 protected 方法 `destroyGraphics(): void` 负责释放具体渲染器持有的图形资源。
- 与 `Script` 一样，启用时通过原型比较判断子类是否覆盖 `update` / `beforeCameraRender` / `afterCameraRender`，只把真正实现的方法注册到 `ComponentsManager`，避免空方法遍历开销。
- `queryMask` 默认 `QueryMask.NONE`，与 `Scene.pick` / `Scene.boxSelect` 的分组过滤配合使用。
- `visible` 控制底层 Object3D 可见性；`renderOrder` 默认 `RenderOrder.NORMAL`，会传播给 mesh-like 子对象。
- `picker` 指定拾取后端，重新赋值会先退出旧 picker 再接入新 picker；构造时省略则默认使用场景的 `LinearPicker`。
- `position` / `scale` / `rotation` / `quaternion` 的 getter 是 Object3D 上的实时引用，原地写入会标脏；四元数优先于欧拉角。
- `object3D` 是底层 Object3D；直接改矩阵仍需调用 `worldMatrixNeedsUpdate`。
- `worldBounds` 是缓存的 world AABB，为空或世界矩阵脏时重算。
- `setTransformation` 接收 `position` / `scale` / `rotation` / `quaternion` / `lookAt`，任一字段变化都会标脏。
- `setPosition` / `setScale` / `setRotation` / `setQuaternion` 接受向量或分量重载，Object3D 未就绪时 no-op；`setRotation` 省略 `order` 时保留当前旋转顺序。
- `getWorldPosition` / `getWorldScale` / `getWorldQuaternion` / `getWorldDirection` 会先刷新脏祖先矩阵，再写入 `target`。
- `lookAt` 朝世界空间目标点定向并标脏；`translate` / `translateX` / `translateY` / `translateZ` / `translateOnAxis` 平移，`rotateX` / `rotateY` / `rotateZ` / `rotateOnAxis` / `rotateOnWorldAxis` 旋转；轴需归一化，角度为弧度。
- `localToWorld` / `worldToLocal` 原地转换，并先刷新祖先矩阵。
- `updateWorldMatrix(matrixAutoUpdate = true)` 仅在脏时更新，临时改写 `matrixAutoUpdate` 后恢复并清除脏标记。
- `update(timeSinceLastFrame, totalTime)`、`beforeCameraRender(camera)`、`afterCameraRender(camera)` 是子类可覆盖的帧与相机钩子。
- `replaceAllMaterials` / `revertAllMaterials` 的基类实现只打警告，子类必须按自身结构实现。
