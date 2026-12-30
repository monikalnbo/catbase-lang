# domain/types

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：类型系统：基本类型、list/dict/bytes、any、None、子类型

依赖：shared/errors

层规则：纯逻辑，零 IO；只依赖 shared 与同层。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
