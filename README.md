# Labjz 实验资料

本仓库保存稀疏矩阵向量乘法实验的输入来源、测量记录和环境信息。构建、测试及基准程序见 [Con-quers/Labjz](https://github.com/Con-quers/Labjz)。

## V1.1 · OpenMP 按行并行

本机对照实验中，9 种矩阵有 7 种在 8 线程时耗时最短，另外 2 种小矩阵的串行实现更快。下图包含所有 54 个 OpenMP 配置，虚线对应本次重新测量的串行核。

![三个矩阵规模在六档线程数下的加速比曲线](results/v1.1/speedup.png)

| 文件 | 内容 |
| --- | --- |
| [实验日志](logs/v1.1.md) | 环境、处理器分配、三轮测法、加速比和并行效率分析 |
| [汇总表](results/v1.1/summary.csv) | 9 组串行对照及 54 组 OpenMP 结果，效率以小数表示 |
| [原始记录](results/v1.1/samples.csv) | 1,701 批计时，含每轮的运行顺序和批次号 |
| [运行环境](results/v1.1/environment.json) | 编译选项、逻辑处理器顺序、OpenMP 设置和源码校验值 |

生成规则沿用 [V1.0 的输入说明](references/sources.md)，九组正式输入的校验值均与原记录一致。

## V1.0 · 单线程 CSR 基线

| 文件 | 内容 |
| --- | --- |
| [实验日志](logs/v1.0.md) | 实验目的、环境、操作、测量方法与结果解读 |
| [数据和代码来源](references/sources.md) | 上游版本、许可、样例格式与合成数据生成规则 |
| [汇总表](results/v1.0/summary.csv) | 9 种输入的单次耗时中位数、MAD、吞吐量与校验结果 |
| [原始记录](results/v1.0/samples.csv) | 81 批测量，每行的 elapsed_ms 是整批时间 |
| [环境记录](results/v1.0/environment.json) | 处理器、编译参数、计时器与参与实验的源文件校验值 |

在核心仓库根目录运行 `python scripts/run_baseline.py --cpu 2` 即可复测。运行结果默认保存在核心仓库的 `build/runs/` 内，不会改写本仓库已记录的数据。
