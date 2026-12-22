# V1.0 代码和输入来源

## 上游代码

- 原始仓库为 [eliazonta/SpMV](https://github.com/eliazonta/SpMV)，本次使用的提交为 [97094d80f0956ac43f2232784e06a6e225a503af](https://github.com/eliazonta/SpMV/commit/97094d80f0956ac43f2232784e06a6e225a503af)。
- 基准直接链接该版本的 [src/sequential.c](https://github.com/eliazonta/SpMV/blob/97094d80f0956ac43f2232784e06a6e225a503af/src/sequential.c)。核心仓库保留上游的 [MIT 许可证及版权声明](https://github.com/eliazonta/SpMV/blob/97094d80f0956ac43f2232784e06a6e225a503af/LICENSE.md)。
- [核心仓库](https://github.com/Con-quers/Labjz) 中的 `src/csr_input.c`、`src/benchmark.c`、`scripts/run_baseline.py` 负责本次输入生成、计时、校验和汇总。具体文件版本可用 [environment.json](../results/v1.0/environment.json) 中的 SHA-256 核对。计算校验值前将文本换行统一为 LF。

## 正式计时输入

九组输入均由本项目的生成器在内存中构造，未下载或重新分发外部数据集。生成器和脚本随核心仓库的 MIT 许可提供。重建方法如下。

1. 方阵阶数 N 分别为 4,096、65,536、262,144。每行存储条目数 K 分别为 4、16、64，取全部九个组合。
2. 每个组合单独重置种子为 2026。使用 32 位整数序列和部分 Fisher–Yates 洗牌，逐行抽取 K 个不同的列号并排序。数值为正或负的 1/1024 至 1，均非零。
3. 对向量的零基下标 i，计算 `b = (i × 2654435761) mod 2³²`，取 `x[i] = floor(b / 256) / 8388608 − 1`。同一组合反复使用相同的矩阵和向量。
4. 输入由生成规则、参数和代码版本共同确定。每次运行最后一轮的结果用 `Σ y[i] × (1 + i mod 31)` 生成加权校验值，以便复测时检查输出。

## 仅供测试的上游样例

以下两个文件随上游提交提供，首行为行数、列数和条目数，之后为一基坐标和数值。测试保留重复坐标和显式零。

| 样例 | 维度 | 存储条目数 |
| --- | ---: | ---: |
| [arc130.mtx](https://github.com/eliazonta/SpMV/blob/97094d80f0956ac43f2232784e06a6e225a503af/data/arc130.mtx) | 130 × 130 | 1,282 |
| [cavity02.mtx](https://github.com/eliazonta/SpMV/blob/97094d80f0956ac43f2232784e06a6e225a503af/data/cavity02.mtx) | 317 × 317 | 7,327 |

上游未在这两个文件中标注单独的数据许可或原始采集出处。本版仅用它们验证文件读取和计算结果，资料仓库不另行分发样例，正式汇总表仅包含合成输入。
