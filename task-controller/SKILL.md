---
name: task-controller
description: >
  Track and settle pending Worker tasks with TaskController.
  Use when creating a task with timeout or abort handling, resolving or rejecting it, or failing pending tasks by Worker.
  适用于创建带超时或取消的任务、结算任务、按 Worker 批量失败待处理任务时。
---

# TaskController

## 何时用

要为一组待处理的 Worker 任务统一生成 `taskId`、管理超时 / 取消 / 结算 / 清理时，用 `TaskController`。

## 最小示例

```ts
import { TaskController } from '@vista3d/core';

const controller = new TaskController();
const task = controller.createTask<number>({
    workerName: 'math',
    type: 'add',
    timeoutMs: 1000
});

controller.resolve(task.taskId, 42);
const result = await task.promise;
```

## 限制

- 通常作为 `WorkerManager` 的协作类使用；直接使用仅用于自定义任务调度。
- 生命周期控制器：生成稳定的 `taskId`，集中处理超时、取消、结算与清理。
- `createTask<T>(options)` 返回 `PendingWorkerTask<T>`，包含 `taskId` 与 `promise`。
- `CreateTaskOptions` 包含 `workerName`、`type`，可选 `timeoutMs`、`signal`、`onAbort`、`onTimeout`。
- 已中止的 `signal` 会立即拒绝；非正值的 `timeoutMs` 关闭超时。
- `has(taskId)` 判断任务是否仍未结算。
- `resolve(taskId, payload)` 结算成功；任务缺失或已结算时 no-op。
- `reject(taskId, error)` 结算失败；同样在缺失或已结算时 no-op。
- `disposeTask(taskId)` 取消并清理任务但不结算 promise；调用后不要再 await 它；缺失或已结算时 no-op。
- `failAll(error)` 让所有待处理任务以同一个错误失败。
- `failByWorker(workerName, error)` 只让指定 Worker 的待处理任务失败。
