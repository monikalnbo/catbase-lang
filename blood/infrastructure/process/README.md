# infrastructure/process

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：子进程：无 shell 调用 zig/cc，捕获 stdout/stderr/退出码

依赖：shared/errors

层规则：IO/子进程/网络全在这里，实现 domain 需要的外部能力。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
