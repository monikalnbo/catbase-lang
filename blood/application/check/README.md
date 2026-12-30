# application/check

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：只检查不生成：词法/语法/语义诊断汇总

依赖：domain/lexer, domain/parser, domain/checker

层规则：编排用例，调 domain + infrastructure。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
