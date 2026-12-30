# application/run

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：编译并运行用例：产物执行与参数透传

依赖：application/build, infrastructure/process

层规则：编排用例，调 domain + infrastructure。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
