# observability/timing

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：分阶段耗时：lex/parse/check/codegen/link

依赖：shared/text

层规则：横切：被各层调用，不反向依赖业务。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
