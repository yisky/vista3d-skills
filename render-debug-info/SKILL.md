---
name: render-debug-info
description: >
  Read renderer draw-call, compute, and memory counters with RenderDebugInfo.
  Use when showing frame statistics, comparing WebGL and WebGPU counters, or switching counter auto-reset behavior.
  适用于显示帧统计、区分 WebGL 与 WebGPU 计数器、切换计数器自动清零行为时。
---

# RenderDebugInfo

## 何时用

要读取渲染器的 draw call、三角形、计算与内存计数快照时，用 `RenderDebugInfo`。

## 最小示例

```ts
import { RenderDebugInfo } from '@vista3d/core';
const debug: RenderDebugInfo = engine.renderDebugInfo;
const info = debug.getDebugInfo();

console.log(info.render.drawCalls, info.render.triangles);
```

helper 由具体引擎创建，通过 `engine.renderDebugInfo` 使用，不需要自己 `new`。

## 限制

- 是 three.js 渲染器 `info` 对象的薄封装。
- `renderer` 是公开只读字段；要换渲染器请新建实例，不要原地替换。
- `autoReset` 的 getter / setter 直接映射底层 `info.autoReset`；它默认 `true`，此时 `getDebugInfo` 只看到当前帧计数；关闭后需要手动 `reset()` 才能读取累计值。
- `getDebugInfo()` 返回 `DebugInfo`，字段随后端不同。
- 两种后端都提供：`frame`、`render.drawCalls` / `triangles` / `points` / `lines`、`memory.geometries` / `textures`。
- WebGL 还提供 `memory.programs`（程序数量）；`compute` 与 WebGPU 专属数值字段为 `undefined`，读取前要判断。
- WebGPU 额外提供 `render.calls`（启动以来的累计调用数）、`render.frameCalls`、`compute { calls, frameCalls }`，以及 `memory` 的 `attributes` / `indexAttributes` 计数、各字节估算与 `total`。
- `reset()` 调用渲染器 `info.reset()`，清空计数器。
