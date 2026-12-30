# application/test_examples

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：examples/*.cat 金标回归：逐个编译运行比对期望

依赖：application/compile, infrastructure/fs

层规则：编排用例，调 domain + infrastructure。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
