# domain/ast

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：抽象语法树节点定义：表达式/语句/声明/struct

依赖：shared/span

层规则：纯逻辑，零 IO；只依赖 shared 与同层。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
