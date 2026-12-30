# shared/errors

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：错误分类与 Result 约定：不降级、不吞错

依赖：无

层规则：零依赖内核，人人可用。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
