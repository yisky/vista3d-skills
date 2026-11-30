---
name: resource-ref
description: >
  Hold, clone, and release a managed resource with ResourceRef.
  Use when keeping a resource alive, sharing it through clone, or releasing it manually or with using.
  适用于持有资源、通过 clone 共享引用、手动或 using 释放资源时。
---

# ResourceRef

## 何时用

要从资源管理器拿到资源并控制它的存活期时，用 `ResourceRef`。

## 最小示例

手动释放：

```ts
import { ResourceRef } from '@vista3d/core';
const ref = await engine.resourceManager.loadTexture('texture.png');
// ... use ref.resource ...
ref.dispose();
```

用 `using` 自动释放，离开块时释放：

```ts
// tsconfig 的 lib 需包含 esnext.disposable
{
    await using ref = await engine.resourceManager.loadTexture('texture.png');
    // 在块内使用 ref.resource
}
```

`using` 绑定的 ref 会在离开所在块时自动调用 `dispose()`，不需要再手动释放；手动写法则在用完后自行调用 `dispose()`。

## 限制

- 是持有 `Resource` 的智能句柄，也是外部访问 `Resource` 的唯一入口。
- 构造时调用 `resource.retain()`；`dispose()` 与 `Symbol.dispose` 调用 `resource.release()`。
- 支持 TC39 Explicit Resource Management：`using` / `await using` 绑定会在离开所在块或函数作用域时自动调用 `dispose()`；`tsconfig` 的 `lib` 需要包含 `esnext.disposable`。
- 类 JSDoc 给出的自动释放形式是 `await using ref = await ...`；`ResourceRef` 实现了 `[Symbol.dispose]`，同步的 `using` 绑定同样可用。
- `resource` 的 getter 在 ref 已 dispose 后访问会抛错。
- `clone()` 返回持有同一 `Resource` 的新 ref，retain 计数加一。
- `dispose()` 释放后清空内部指针，可重复调用，第二次是 no-op。
- `[Symbol.dispose]()` 的行为与 `dispose()` 相同。
