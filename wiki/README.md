# CIM Wiki

本目录用于把 `chat.md` 中的 CIM 学习框架沉淀成可持续扩展的知识库。

## 目标

- 建立一套从概念到产业的 CIM 知识树
- 支持后续持续补充论文、公司、产品、指标和分析笔记
- 让技术分析、产业研究、架构建模使用同一套术语和模板

## 建议使用方式

1. 先看 [知识地图](./SUMMARY.md)
2. 再读 [01 概览与问题定义](./01-overview/README.md)
3. 之后沿 `介质路线 -> 电路 -> 架构 -> workload -> 产业` 顺序推进
4. 做论文或公司研究时，统一复用 `09-research` 下的模板

## 推荐起步路径

- [CIM 在解决什么问题](./01-overview/problem-statement.md)
- [CIM / PIM / Near-Memory 分类](./01-overview/taxonomy.md)
- [学习路线图](./01-overview/learning-roadmap.md)
- [SRAM-CIM](./02-memory-technologies/sram-cim.md)
- [DRAM / HBM-PIM](./02-memory-technologies/dram-hbm-pim.md)
- [ReRAM / RRAM-CIM](./02-memory-technologies/reram-cim.md)
- [数据流与算子映射](./05-architecture-system/dataflow-mapping.md)
- [Transformer / LLM](./07-workloads/transformer-llm.md)
- [商业化评估清单](./08-industry/commercialization-checklist.md)
- [案例库](./09-research/case-studies/README.md)

## 当前框架

- [01 概览与问题定义](./01-overview/README.md)
- [02 存储介质与技术路线](./02-memory-technologies/README.md)
- [03 计算范式](./03-compute-paradigms/README.md)
- [04 电路与 Macro](./04-circuit-macro/README.md)
- [05 架构与系统](./05-architecture-system/README.md)
- [06 编译器与软件栈](./06-software-stack/README.md)
- [07 Workload 与应用](./07-workloads/README.md)
- [08 产业链与商业化](./08-industry/README.md)
- [09 研究模板与方法](./09-research/README.md)

## 维护原则

- 每页尽量只解决一个问题
- 每个主题页统一保留 `核心问题 / 关键指标 / 后续补充` 三部分
- 对论文、公司、产品，尽量使用模板化记录，避免信息散乱

## 当前已补实的重点页面

- 概览与问题定义
- taxonomy 与学习路径
- `SRAM / DRAM-HBM / ReRAM` 三条主路线
- `Digital / Analog / Mixed-Signal` 三类计算范式
- 电路层中的基础对象、ADC / DAC / SA、非理想因素
- 架构层的数据流映射与性能能耗建模
- Transformer / LLM 适配分析
- 商业化评估清单与公司路线图谱页
- 第一批代表性案例页
