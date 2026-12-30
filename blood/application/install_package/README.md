# application/install_package

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：包安装用例：解析依赖、下载、校验、落盘

依赖：infrastructure/package_registry, infrastructure/archive

层规则：编排用例，调 domain + infrastructure。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
