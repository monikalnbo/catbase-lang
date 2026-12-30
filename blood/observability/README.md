# 可观测层 observability

层规则：横切：被各层调用，不反向依赖业务。

| 模块 | 职责 | 依赖 |
|---|---|---|
| `diagnostics` | 诊断模型：错误码、span、修复建议、严重级别 | shared/span, shared/errors |
| `logging` | 结构化日志：module 字段、级别、开关 | shared/text |
| `timing` | 分阶段耗时：lex/parse/check/codegen/link | shared/text |
| `metrics` | 编译指标：文件数、行数、产物大小、缓存命中 | shared/json |
