# domain/modules

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：导入系统：import/from-import、包与子包解析规则

依赖：domain/source, domain/symbols

层规则：纯逻辑，零 IO；只依赖 shared 与同层。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
