# 基础设施层 infrastructure

层规则：IO/子进程/网络全在这里，实现 domain 需要的外部能力。

| 模块 | 职责 | 依赖 |
|---|---|---|
| `fs` | 文件系统：读 .cat、写 .zig/产物、临时目录 | shared/errors |
| `process` | 子进程：无 shell 调用 zig/cc，捕获 stdout/stderr/退出码 | shared/errors |
| `zig_toolchain` | Zig 工具链定位与版本校验（0.14.1+）、build 参数拼装 | infrastructure/process, infrastructure/platform |
| `runtime_embed` | runtime/runtime.zig 嵌入与版本对齐、按需裁剪 | infrastructure/fs |
| `package_registry` | 包注册表客户端：索引查询、版本解析、下载 | shared/json, shared/version |
| `archive` | 压缩包解包与完整性校验（hash） | infrastructure/fs |
| `cache` | 增量编译缓存：源 hash → 中间产物 | infrastructure/fs, shared/text |
| `platform` | 平台探测：OS/arch/libc/静态链接能力 | shared/errors |
