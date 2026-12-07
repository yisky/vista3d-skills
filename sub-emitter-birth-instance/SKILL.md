---
name: sub-emitter-birth-instance
description: >
  Inspect a SubEmitterBirthInstance tied to a parent particle's BIRTH
  sub-emitter.
  Use when reading the parent particle or the inherit-flag snapshot on a
  BIRTH instance, not when driving emission yourself.
  适用于读取 BIRTH 子发射器实例上的父粒子或继承标志快照时，不要用它自行驱动发射。
---

## 何时用

要读取某个父粒子从出生到死亡期间对应的 BIRTH 子发射器实例（其 `parent` 或 `inheritFlags`）时，使用 `SubEmitterBirthInstance`。

## 限制

- 应用代码不要自行构造实例来驱动发射。实例由 `ParticleSystem.beginBirthInstance` 在模拟管线遍历 BIRTH 子发射器时创建。
- `parent` 仅在父粒子仍存活时有效；实例会在父粒子死亡时被丢弃。可读它做标识或诊断，不要在此之后缓存该实例或这颗粒子。
- `inheritFlags` 是创建时的快照：之后再改子发射器条目上记录的 `inheritFlags`，不会影响已经存在的实例。
- 时间速率按实例年龄累计；距程速率按父粒子行程累计，且仅在 WORLD 空间；并推进各 burst 时间线。
- 实例会保持实时速度源，以便子粒子上的 CURRENT 继承速度每帧读取父粒子。
