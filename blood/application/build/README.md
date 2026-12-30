# application/build

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：构建用例：目标产物（exe/.so/.a/静态/最小体积）与链接选项

依赖：application/compile, infrastructure/process

层规则：编排用例，调 domain + infrastructure。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
