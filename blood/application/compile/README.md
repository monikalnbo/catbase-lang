# application/compile

状态：接口骨架，未实现（`implemented() == false`）。实现由 lnbo 完成。

职责：编译用例编排：串联前端→语义→代码生成→后端全流程

依赖：domain/*, infrastructure/zig_toolchain

层规则：编排用例，调 domain + infrastructure。跨模块只通过本模块 `.blood` 接口调用，禁止直接引用其他模块内部。
