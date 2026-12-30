# observability/diagnostics

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：诊断模型：错误码、span、修复建议、严重级别

依赖：shared/span, shared/errors

层规则：横切：被各层调用，不反向依赖业务。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
