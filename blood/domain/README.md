# 领域层 domain（编译器核心）

层规则：纯逻辑，零 IO；只依赖 shared 与同层。

| 模块 | 职责 | 依赖 |
|---|---|---|
| `source` | 源文件模型：SourceFile、行列映射、import 图节点 | shared/span |
| `lexer` | 词法分析：.cat 文本 → Token 流（含位置） | domain/source, shared/span |
| `parser` | 语法分析：Token 流 → AST（{} 代码块、强类型声明） | domain/lexer, domain/ast |
| `ast` | 抽象语法树节点定义：表达式/语句/声明/struct | shared/span |
| `types` | 类型系统：基本类型、list/dict/bytes、any、None、子类型 | shared/errors |
| `symbols` | 符号表与作用域：变量/函数/struct/内置名保护 | domain/types |
| `checker` | 语义检查：类型检查、返回值、any 限制、软警告 | domain/ast, domain/types, domain/symbols, domain/builtins |
| `modules` | 导入系统：import/from-import、包与子包解析规则 | domain/source, domain/symbols |
| `builtins` | 内置函数/类型注册表：print/input/range/File/HTTP 等签名 | domain/types |
| `hir` | 中间表示：AST 降级、所有权/释放插入点、异常边 | domain/ast, domain/types |
| `codegen_zig` | Zig 代码生成：HIR → .zig 源码文本 | domain/hir, domain/runtime_binding, domain/ffi |
| `runtime_binding` | 运行时绑定表：CatBase 内置 → runtime.zig 符号映射 | domain/builtins |
| `ffi` | C 互操作：.so/.a 外部函数签名、指针/bytes 转换规则 | domain/types |
