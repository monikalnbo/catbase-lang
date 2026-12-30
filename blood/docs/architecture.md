# CatBase Blood 分支架构

## 现状（main）

```
.cat 源码 ──▶ bin/catbasecc（Go 二进制）──▶ 生成 .zig ──▶ zig 0.14.1+ ──▶ 本地 exe/.so/.a
                                                    ▲
                                          runtime/runtime.zig（5216 行）
```

问题：编译器是单个二进制黑盒，词法/语法/语义/代码生成全挤在一起，
bug 越修越多（HTTP 栈内存、容器浅拷贝 double-free、脚本假绿等都在 runtime/脚本层暴露）。
Blood 分支把编译器拆成可测的模块，runtime 与 zig 后端先不动，风险最小。

## 目标（blood 分支）

```
.cat ─▶ interfaces/cli ─▶ application/compile
                              │  domain/source → lexer → parser → ast
                              │  checker(types+symbols+builtins+modules)
                              │  hir → codegen_zig(runtime_binding+ffi)
                              ▼
                         infrastructure/fs 写 .zig
                              ▼
                         infrastructure/zig_toolchain ─▶ zig ─▶ 本地产物
```

## 调用流程（一次编译）

1. 用户 `catbasecc hello.cat`
2. `interfaces/cli` 解析参数，`interfaces/config` 合并 `conf/config.conf` → `CompileOptions`
3. `application/compile` 编排全流程（唯一知道全顺序的地方）
4. `domain/source` 载入源码与 import 图；`domain/lexer` → Token 流（带 span）
5. `domain/parser` → AST
6. `domain/checker` 用 `types/symbols/builtins/modules` 做语义检查 → 诊断列表
   （任一步诊断非空即停，错误分类上报，不降级、不假绿）
7. `domain/hir` 降级（所有权/释放插入点、异常边）
8. `domain/codegen_zig` 按 `runtime_binding`（内置→runtime.zig 符号）与 `ffi`（C 签名）生成 .zig
9. `infrastructure/fs` 写 .zig；`infrastructure/zig_toolchain` 经 `process`（argv，无 shell）调 zig
10. zig 链接 `runtime/runtime.zig` → 本地产物
11. `CompileResult{产物, 诊断, 分阶段耗时}` 沿原路返回
12. `interfaces/report` 输出文本/JSON 报告与退出码

完整关系与时序见 `uml/relations.svg`（51 条标注连接线 + 12 步时序）。

## 模块间调用规矩

- 跨模块只通过对方 `.blood` 接口的限定名调用（`catbase_blood.<层>.<模块>.<函数>`），
  禁止引用其他模块内部文件。
- `domain` 零 IO：不读文件、不起进程、不联网；需要外部数据由 `application` 喂进来。
  这样 lexer/parser/checker/codegen 全部可单测（Blood inline test 即规格）。
- `infrastructure` 是唯一碰 IO 的层：fs/process/网络/缓存都在这里。
- 诊断统一走 `observability/diagnostics`：错误码 + span + 修复建议；
  任何一层不许吞错或用空结果冒充成功。
- 每个模块 `implemented()` 骨架期恒为 false；实现落地时改 true 并补测试，
  禁止未实现先报绿。

## 现有资产映射

| 现有 | Blood 分支归属 |
|---|---|
| `bin/catbasecc`（Go 二进制） | 被 `interfaces/cli` + `application/*` + `domain/*` 取代 |
| `runtime/runtime.zig` | 保留，`infrastructure/runtime_embed` 嵌入，`domain/runtime_binding` 对齐符号 |
| `examples/*.cat` | `application/test_examples` 金标回归 |
| `conf/config.conf` | `interfaces/config` 读取 |
| `checkCatbasecc.sh` | 被 `application/test_examples` 取代（假绿已在 PR #11 修脚本版） |
| `setup-deps.sh` | `infrastructure/zig_toolchain` 的版本校验吸收其职责 |
| `vscode-extension/` | 保留，对接 `interfaces/lsp` |
| pipcat / updatecat（release 包） | `interfaces/pkg_cli` / `interfaces/update_cli` + 对应用例 |
| `doc/catbase.md` | 语法规格不变，checker/builtins 以它为准 |
