# 接口层 interfaces

层规则：只调 application，不碰 domain 内部。

| 模块 | 职责 | 依赖 |
|---|---|---|
| `cli` | 命令行入口 catbasecc：解析参数、子命令分发、退出码 | application/compile, application/build, application/run, application/check |
| `config` | conf/config.conf 与命令行选项合并为 CompileOptions | shared/version |
| `report` | 诊断与结果输出：人类可读文本 + JSON 结构化报告 | observability/diagnostics |
| `lsp` | 编辑器接口：补全/跳转/诊断推送（对接 vscode-extension） | application/check, observability/diagnostics |
| `pkg_cli` | pipcat：包下载/安装/列表命令 | application/install_package |
| `update_cli` | updatecat：主程序自更新命令 | application/self_update |
