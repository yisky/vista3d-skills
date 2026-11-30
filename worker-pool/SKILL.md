---
name: worker-pool
description: >
  Reuse and limit Web Worker instances with WorkerPool.
  Use when acquiring exclusive Worker leases, capping instance count, waiting for a free instance, or disposing a pool.
  适用于获取独占 Worker 租约、限制实例数量、排队等待空闲实例、释放实例池时。
---

# WorkerPool

## 何时用

要管理一组 Worker 实例的复用、并发上限与排队等待，并按租约独占使用时，用 `WorkerPool`。

## 最小示例

```ts
import { WorkerPool } from '@vista3d/core';

const pool = new WorkerPool({
    name: 'math',
    factory: () => new Worker(new URL('./math.worker.ts', import.meta.url), { type: 'module' }),
    maxWorkers: 2
});

const lease = await pool.acquire();
try {
    lease.worker.postMessage(message);
} finally {
    lease.release();
}
```

## 限制

- 通常由 `WorkerManager` 创建和使用；只有调用方自己掌管消息协议时才直接使用 `WorkerPool`。
- 每个命名 Worker 端点对应一个实例池，负责复用、并发上限、等待队列与空闲回收；池只管理实例，不处理消息协议或任务结果。
- 使用定义里的 `name`、`factory`、`maxWorkers`、`reuse` 与 `idleTerminateMs`；`taskTimeoutMs`、`strategy`、`tags` 是给 `WorkerManager` 用的元数据。
- `maxWorkers` 默认 `1`；`reuse` 默认 `true`；`idleTerminateMs` 默认 `0`，即关闭空闲终止。
- `acquire()` 优先复用空闲实例；不足并发上限时惰性创建；达到上限时进入等待队列，直到有租约释放。
- `acquire()` 在 `dispose()` 之后会抛 `WorkerPoolDisposedError`；`factory()` 抛错会拒绝本次获取。
- `WorkerLease` 提供 `worker`、`release()` 与 `destroy()`；`release()` 把实例放回复用队列，`destroy()` 将其移出池并终止；两者在租约已结算后都是 no-op。
- `dispose()` 终止所有空闲与忙碌实例，并用 `WorkerPoolDisposedError` 拒绝等待中的请求；可重复调用。
