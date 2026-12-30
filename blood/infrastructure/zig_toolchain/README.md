# infrastructure/zig_toolchain

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：Zig 工具链定位与版本校验（0.14.1+）、build 参数拼装

依赖：infrastructure/process, infrastructure/platform

层规则：IO/子进程/网络全在这里，实现 domain 需要的外部能力。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
