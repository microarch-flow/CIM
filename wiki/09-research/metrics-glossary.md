# 指标与术语表

## 这页的作用

后续所有页面尽量复用这里的定义，减少同一术语在不同页面里含义飘移。

## 核心术语

### TOPS/W

每瓦每秒万亿次操作，常用于整数或低比特运算能效描述。

使用时要补充：

- 操作定义是什么
- 是否包含外围和数据搬运
- 是峰值还是实测

### TFLOPS/W

每瓦每秒万亿次浮点操作，更多出现在浮点或研究级对比中。

使用时要确认：

- 精度格式是什么
- 是否把低比特操作换算成浮点等价值

### Macro-level

指标只覆盖一个局部阵列宏，通常不包含完整 chip 的互联、控制和外部存储访问。

### Tile-level

指标覆盖一个由多个宏、局部 buffer 和控制逻辑组成的更大执行单元。

### Chip-level

指标覆盖整颗芯片，包括主要片上互联和控制结构。

### System-level

指标覆盖端到端部署环境，可能进一步包含 host、外部内存、runtime 和真实 workload。

### Weight-stationary

一种数据流策略，尽量让权重驻留在阵列或 tile 中，减少重复装载。

### Input-stationary

一种数据流策略，尽量让输入驻留，权重分批流入。

### Output-stationary

一种数据流策略，尽量在本地保留和累加 partial sum，减少中间结果搬运。

### Memory-bound

系统瓶颈主要来自带宽、访存延迟或数据搬运，而不是纯计算吞吐。

### Compute-bound

系统瓶颈主要来自计算单元吞吐，而不是存储或通信。

### KV cache

Transformer / LLM decode 阶段缓存的 key-value 状态，用于后续 token 的 attention 计算。它常常是长上下文和低 batch 推理中的关键访存压力来源。

## 使用这些术语时的注意事项

- 所有性能数字尽量标明层级：`macro / tile / chip / system`
- 所有能效数字尽量标明是否包含 `ADC / NoC / DRAM / control`
- 所有 workload 术语尽量标明场景：`CNN / FFN / decode / long context`

## 后续可补充内容

- 每个术语的标准定义
- 常见误用说明
- 指标换算口径
