# application/self_update

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：自更新用例：版本检查、下载、原子替换、回滚

依赖：infrastructure/package_registry, shared/version

层规则：编排用例，调 domain + infrastructure。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
