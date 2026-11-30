---
name: worker-manager
description: >
  Register, schedule, and reclaim named Web Workers with WorkerManager.
  Use when running tasks on named Worker endpoints, configuring pool size or timeouts, or aborting and terminating tasks.
  适用于按名字调度 Web Worker 任务、配置实例数或超时、取消与终止任务时。
---

# WorkerManager

## 何时用

要注册命名 Worker、把任务发到对应实例池执行，并统一处理超时、取消与回收时，用 `WorkerManager`。

## 最小示例

```ts
import { WorkerManager } from '@vista3d/core';

type Req = { a: number; b: number };

const manager = new WorkerManager({ maxWorkers: 2 });
manager.register({
    name: 'math',
    factory: () => new Worker(new URL('./math.worker.ts', import.meta.url), { type: 'module' })
});

const result = await manager.run<Req, number>('math', {
    type: 'add',
    payload: { a: 1, b: 2 }
});
```

## Worker 侧端点

```ts
/// <reference lib="webworker" />

import { createWorkerEndpoint } from '@vista3d/core';

type Req = { a: number; b: number };

createWorkerEndpoint<Req, number>((payload, { type }) => {
    if (type === 'add') {
        return payload.a + payload.b;
    }
    throw new Error(`Unknown task type: ${type}`);
});
```

## 限制

- 命名 Worker 端点的公开入口：负责注册、实例池创建、任务调度、错误清理与生命周期回收。
- 自身只做协调：定义管理交给 `WorkerRegistry`，实例复用交给 `WorkerPool`，超时与取消交给 `TaskController`，编解码交给 protocol。
- Worker 文件用 `createWorkerEndpoint(handler)` 接请求：它解析请求信封、调用 handler，并把返回值或异常转成 result / error 回包。
- Worker 文件是 TypeScript 时，建议首行加 `/// <reference lib="webworker" />`，让编译器提供 `DedicatedWorkerGlobalScope`、`self` 等 Worker 类型。
- handler 接收 `(payload, context)`；`context.type` 是任务类型，`context.signal` 是本次请求的中止信号，`context.postEvent(payload, transfer)` 可发送中间事件。
- 主线程 abort 会直接终止 Worker 实例，不会向 handler 发送中止消息。
- Worker 返回需要转移所有权的数据时，用 `createWorkerTransferResult(payload, transfer)` 包装；主线程发送时在 `request.transfer` 里列出 transferables。
- `factory` 只需返回 `Worker`：可以是 Vite module URL、Blob URL 或其他运行时创建方式。
- `run<TReq, TRes>` 可以显式标注请求 payload 与结果类型。
- `run` 只在 Worker 返回 `result` / `error` 时结算；`event` 信封当前被协议保留并忽略。
- 全局默认：`maxWorkers` 为 `1`、`taskTimeoutMs` 为 `30000`、`reuse` 为 `true`、`idleTerminateMs` 为 `0`（0 关闭空闲终止）。
- `register` 遇到同名定义会抛错；`unregister` 会先终止对应池再移除定义，名字不存在时 no-op。
- `has(name)` 判断是否已注册；`terminate(name?)` 终止指定池或全部池；`dispose()` 终止全部并清空注册表。
- `run` 的超时优先级：`request.timeoutMs` → `options.timeoutMs` → `definition.taskTimeoutMs` → 管理器默认值；非正值回退到管理器默认值。
- `run` 可能以 `WorkerDefinitionNotFoundError`、`WorkerTaskAbortedError`、`WorkerTaskTimeoutError`、`WorkerTaskExecutionError`、`WorkerCrashedError` 或 `WorkerPoolDisposedError` 拒绝。
- `signal` 已中止时立即拒绝；排队期间中止会在拿到实例后释放它。
- `WorkerDefinition` 必填 `name` 与 `factory`；`maxWorkers`、`taskTimeoutMs`、`reuse`、`idleTerminateMs` 可选；`strategy` 与 `tags` 仅作元数据。
- `WorkerTaskRequest` 必填 `type` 与 `payload`，可选 `transfer` 与 `timeoutMs`；`WorkerRunOptions` 可选 `signal` 与 `timeoutMs`。
