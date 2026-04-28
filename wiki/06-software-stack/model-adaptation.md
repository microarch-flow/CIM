# 模型适配与图划分

## 关注问题

- 哪些算子适合映射到 CIM
- 哪些算子必须保留在 host 或外部加速器
- 图划分粒度是 layer、subgraph 还是 op-level
- Transformer / LLM 的哪些部分真正受益

## 可补充内容

- graph partition 框架
- hybrid execution 路径
- host-CIM 协同模型
