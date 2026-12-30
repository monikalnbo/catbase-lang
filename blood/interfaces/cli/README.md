# interfaces/cli

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：命令行入口 catbasecc：解析参数、子命令分发、退出码

依赖：application/compile, application/build, application/run, application/check

层规则：只调 application，不碰 domain 内部。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
