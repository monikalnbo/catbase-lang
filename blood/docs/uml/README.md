# UML 图

`relations.svg` 是无限画布 SVG（viewBox 4400×3400，`width=100%`），
浏览器打开任意缩放不糊。深色配色：背景 `#18181B`、前景 `#F4F4F5`、
线 `#71717A`、次要 `#A1A1AA`、面 `#27272A`、边框 `#3F3F46`。

上半：六层 44 模块 + 外部 6 块，51 条连接线全部标注
（青=调用 call，橙=数据流 data，灰虚线=依赖 depends），每个块至少一条线。
下半：一次编译的 12 步调用时序（用户→cli→compile→lexer→parser→checker→hir→
codegen_zig→zig_toolchain→zig→binary→返回报告）。

## Mermaid 版（GitHub 直接渲染）

```mermaid
flowchart LR
    cli["interfaces/cli"] -->|compile(opts)| compile["application/compile"]
    compile --> source["domain/source"] --> lexer["domain/lexer"]
    lexer -->|Token 流| parser["domain/parser"] --> ast["domain/ast"]
    ast --> checker["domain/checker"]
    types["domain/types"] -.-> checker
    symbols["domain/symbols"] -.-> checker
    builtins["domain/builtins"] -.-> checker
    checker --> hir["domain/hir"] --> codegen["domain/codegen_zig"]
    runtime_binding["domain/runtime_binding"] -.-> codegen
    ffi["domain/ffi"] -.-> codegen
    codegen -->|写 .zig| fs["infrastructure/fs"]
    compile --> toolchain["infrastructure/zig_toolchain"]
    toolchain -->|argv 无 shell| zig["zig 0.14.1+"]
    runtime["runtime/runtime.zig"] --> zig --> binary["本地产物"]
```

```mermaid
sequenceDiagram
    用户->>cli: 1. catbasecc hello.cat
    cli->>compile: 2. compile(CompileOptions)
    compile->>lexer: 3. lex(SourceFile) → Token[]
    compile->>parser: 4. parse(Token[]) → AST
    compile->>checker: 5. check(AST) → 诊断[]
    compile->>hir: 6. lower(AST) → HIR
    compile->>codegen_zig: 7. emit(HIR) → .zig
    compile->>zig_toolchain: 8. build(.zig + runtime.zig)
    zig_toolchain->>zig: 9. zig build-exe
    zig-->>compile: 10. 本地二进制
    compile-->>cli: 11. CompileResult
    cli-->>用户: 12. 退出码 + 报告
```
