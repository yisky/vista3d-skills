---
name: worker-registry
description: >
  Store and look up named Worker definitions with WorkerRegistry.
  Use when registering Worker definitions, checking a name, reading a stored definition, or clearing the registry.
  适用于注册 Worker 定义、检查名字、读取定义、清空注册表时。
---

# WorkerRegistry

## 何时用

要集中保存 Worker 的静态定义，并按名字查询时，用 `WorkerRegistry`。

## 最小示例

```ts
import { WorkerRegistry } from '@vista3d/core';

const registry = new WorkerRegistry();
registry.register({
    name: 'math',
    factory: () => new Worker(new URL('./math.worker.ts', import.meta.url), { type: 'module' })
});

const definition = registry.get('math');
```

## 限制

- 通常作为 `WorkerManager` 的协作类使用；直接使用仅用于自定义调度或独立管理定义。
- 只管理静态定义，不持有实例生命周期。
- `register` 按引用保存定义，之后对该对象的修改会通过 `get()` 看到；同名重复注册会抛错。
- `unregister(name)` 移除定义，名字不存在时 no-op。
- `has(name)` 判断定义是否存在。
- `get(name)` 返回已注册定义；名字缺失时抛 `WorkerDefinitionNotFoundError`。
- `clear()` 清空全部定义。
