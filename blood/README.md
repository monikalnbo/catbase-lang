# CatBase Blood 分支（架构骨架）

用 Blood 重写 CatBase 编译器（现 `bin/catbasecc` 为 Go 二进制，生成 Zig 再由 zig 编译为本地产物）。
本目录只做**模块架构划分**：DDD 六层、44 个模块，每个模块只有接口骨架
（`implemented() == false`），**没有实现**。实现由 lnbo 完成。

## 不变的东西（兼容契约）

- `.cat` 语法不变：Python 风格 + `{}` 代码块 + 强类型声明（见 `doc/catbase.md`）。
- 后端不变：生成 `.zig` + `runtime/runtime.zig`，由 zig 0.14.1+ 编译为 exe / .so / .a。
- `runtime/runtime.zig` 先保留，不重写；Blood 只接管编译器本身。
- `examples/*.cat` 是金标回归集：每个例子编译运行结果必须与现版一致。

## 六层

| 层 | 模块数 | 规则 |
|---|---|---|
| `interfaces/` | 6 | 只调 application，不碰 domain 内部 |
| `application/` | 7 | 编排用例，调 domain + infrastructure |
| `domain/` | 13 | 编译器核心，纯逻辑零 IO，只依赖 shared 与同层 |
| `infrastructure/` | 8 | IO/子进程/网络全在这里 |
| `observability/` | 4 | 横切诊断/日志/耗时/指标，不反向依赖业务 |
| `shared/` | 6 | 零依赖内核 |

依赖向内：`interfaces → application → domain`，`infrastructure → domain/shared`，
`observability → shared`，人人可依赖 `shared`，`domain` 永不依赖外层。

## 图

- UML 关系图 + 调用流程图（SVG 无限画布，任意缩放）：`docs/uml/relations.svg`
- 架构说明：`docs/architecture.md`
- 每层模块表：各层 `README.md`；每模块职责/依赖：模块目录 `README.md`

## 实现顺序建议（lnbo 肝的路线）

1. `shared/span` + `shared/errors` + `domain/source` + `domain/lexer`：能切 Token。
2. `domain/ast` + `domain/parser`：能出 AST，拿 examples 做金标。
3. `domain/types` + `domain/symbols` + `domain/builtins` + `domain/checker`：语义检查。
4. `domain/hir` + `domain/runtime_binding` + `domain/ffi` + `domain/codegen_zig`：出 .zig。
5. `infrastructure/process` + `zig_toolchain` + `application/compile` + `interfaces/cli`：端到端。
6. 其余模块（lsp/pkg/update/cache）最后。
