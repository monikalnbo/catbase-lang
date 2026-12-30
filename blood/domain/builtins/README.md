# domain/builtins

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：内置函数/类型注册表：print/input/range/File/HTTP 等签名

依赖：domain/types

层规则：纯逻辑，零 IO；只依赖 shared 与同层。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
