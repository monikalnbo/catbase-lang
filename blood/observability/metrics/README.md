# observability/metrics

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：编译指标：文件数、行数、产物大小、缓存命中

依赖：shared/json

层规则：横切：被各层调用，不反向依赖业务。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
