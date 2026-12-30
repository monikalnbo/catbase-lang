# 共享内核 shared

层规则：零依赖内核，人人可用。

| 模块 | 职责 | 依赖 |
|---|---|---|
| `span` | 源码位置：Span{file,line,col,len} 与合并 | 无 |
| `errors` | 错误分类与 Result 约定：不降级、不吞错 | 无 |
| `text` | UTF-8 文本工具：行切分、转义、标识符校验 | 无 |
| `json` | JSON 读写（报告/注册表/缓存元数据） | shared/text |
| `version` | 版本模型：编译器/runtime/包版本比较 | 无 |
| `ids` | 稳定 ID：模块/符号/诊断编号 | 无 |
