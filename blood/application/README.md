# 应用层 application

层规则：编排用例，调 domain + infrastructure。

| 模块 | 职责 | 依赖 |
|---|---|---|
| `compile` | 编译用例编排：串联前端→语义→代码生成→后端全流程 | domain/*, infrastructure/zig_toolchain |
| `build` | 构建用例：目标产物（exe/.so/.a/静态/最小体积）与链接选项 | application/compile, infrastructure/process |
| `run` | 编译并运行用例：产物执行与参数透传 | application/build, infrastructure/process |
| `check` | 只检查不生成：词法/语法/语义诊断汇总 | domain/lexer, domain/parser, domain/checker |
| `test_examples` | examples/*.cat 金标回归：逐个编译运行比对期望 | application/compile, infrastructure/fs |
| `install_package` | 包安装用例：解析依赖、下载、校验、落盘 | infrastructure/package_registry, infrastructure/archive |
| `self_update` | 自更新用例：版本检查、下载、原子替换、回滚 | infrastructure/package_registry, shared/version |
