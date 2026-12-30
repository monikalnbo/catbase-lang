# interfaces/lsp

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：编辑器接口：补全/跳转/诊断推送（对接 vscode-extension）

依赖：application/check, observability/diagnostics

层规则：只调 application，不碰 domain 内部。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
