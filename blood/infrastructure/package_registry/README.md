# infrastructure/package_registry

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：包注册表客户端：索引查询、版本解析、下载

依赖：shared/json, shared/version

层规则：IO/子进程/网络全在这里，实现 domain 需要的外部能力。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
