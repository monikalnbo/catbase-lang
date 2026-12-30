# domain/checker

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：语义检查：类型检查、返回值、any 限制、软警告

依赖：domain/ast, domain/types, domain/symbols, domain/builtins

层规则：纯逻辑，零 IO；只依赖 shared 与同层。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
