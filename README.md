# Bondora 信贷违约风险分析

本项目基于 Bondora 贷款数据进行违约风险预测，并对数据质量和评估可靠性进行审查。

项目主要关注以下两个问题：

1. 数据中包含许多贷款发生后才会产生的字段。若直接将这些字段用于建模，模型性能会被高估，因此本项目首先对其进行剔除。
2. 数据覆盖时间较长。四个字段在 2017 年中同时转为 `-1`，这可能反映了平台在数据收集或公开方式上的变化。

## 主要结论

- 仅使用贷后字段 `CurrentDebtDaysPrimary`，单个规则即可得到约 **91.1%** 的表面准确率。这并不代表申请时的预测能力，而是因为该字段反映了贷款后续发生的情况。
- 删除明显的贷后字段后，随机森林在当前随机测试集上的最好结果为：Accuracy **0.7259**，AUC **0.7795**。
- `MaritalStatus`、`EmploymentStatus`、`OccupationArea` 和 `UseOfLoan` 在 **86,395** 条记录中同时为 `-1`，占建模样本的 **71.13%**。
- 这种同步缺失从 **2017 年 6 月 2 日左右**开始成为新记录的常见模式。

![贷后字段带来的虚高准确率](reports/figures/leakage_rule_accuracy.png)

![四个字段的同步缺失变化](reports/figures/missingness_timeline.png)

## 1. 数据概况

原始快照有 179,235 条贷款记录、112 个字段：

- 快照日期：2021-07-20；
- 贷款申请日期：2009-02-21 至 2021-07-19；
- `Status = Current` 的贷款有 57,774 条，建模阶段将其排除；
- 最终用于建模的记录有 121,461 条。

### 标签定义

当一条记录的 `DefaultDate` 不为空时，将其标记为违约（`Defaulted = 1`）；为空时标记为未违约（`Defaulted = 0`）。结果如下：

- 违约：71,253 条，占 58.66%；
- 未违约：50,208 条，占 41.34%。

该标签表示「截至数据快照日，这笔贷款是否曾经出现过违约日期」。例如，部分 `Repaid` 贷款曾经违约，部分 `Late` 贷款尚未出现 `DefaultDate`。

原始数据未随仓库提交，原因是文件较大且需要遵守数据提供方关于使用和再分发的规定。数据放置方法见 [`data/README.md`](data/README.md)。

## 2. 发现一：排除数据泄露

### 数据泄露的风险

以预测目标为在「贷款申请时」判断风险，模型只能使用申请时已经可获得的信息。

原始数据还包含许多在贷款运行一段时间后才会产生的字段，例如：

- 逾期天数和逾期日期；
- 回收阶段、核销金额；
- 已经还了多少钱；
- 当前剩余本金和利息；
- 违约后才会出现的计划和风险敞口。

这些字段会将贷款后续发生的结果直接或间接传递给模型。项目删除了这类字段，同时删除了 `DefaultDate` 和 `Status` 本身。

### 泄露风险的验证

| 规则 | 表面准确率 |
|---|---:|
| 所有样本都预测为违约 | 58.7% |
| `CurrentDebtDaysPrimary > 0` | 91.1% |
| `InterestAndPenaltyBalance > 0` | 87.2% |
| `PrincipalOverdueBySchedule > 0` | 82.4% |

这些结果说明相关字段本身已经包含大量结果信息，但就字段含义而言无法在贷款申请时点获得。

部分字段的生成时间无法通过当前文件确定，例如 `ProbabilityOfDefault`、`ExpectedLoss`、`Rating`、`Amount` 和 `MonthlyPayment`。为保证申请时模型的特征边界清晰，项目采取保守策略，将这些字段一并排除。

## 3. 发现二：2017 年前后的字段变化

以下四个字段的 `-1` 几乎总是一起出现：

`MaritalStatus`、`EmploymentStatus`、`OccupationArea`、`UseOfLoan`

按照申请日期重新检查后，得到以下结果：

- 86,395 条记录的四个字段同时为 `-1`；
- 四字段同步为 `-1` 的记录最早出现在 2017-05-24；
- 2017-06-01 当天约 65.6% 的新记录符合这一模式；
- 从 2017-06-02 开始，后续新记录全部符合这一模式；
- 2018—2021 年的比例一直是 100%。

该模式可能表明平台在 2017 年中停止收集、停止公开，或改变了这些字段的导出方式。

该现象会影响模型评估：`-1` 不仅表示个体信息缺失，也可能表示记录来自 2017 年之后的新数据格式。若随机划分训练集和测试集，模型可能利用这一时间线索，从而高估对未来数据的泛化能力。

![缺失比例随申请日期的变化](reports/figures/missingness_timeline.png)

## 4. 数据处理流程

三个 Notebook 按以下顺序执行：

```text
原始数据
  ↓
01_data_preprocessing.ipynb
  · 检查缺失值和重复记录
  · 删除可能泄露结果的字段
  · 生成 Defaulted 标签
  ↓
02_exploratory_analysis.ipynb
  · 分析数值和类别变量
  · 处理长尾分布和稀有类别
  · 生成新特征并保存建模数据
  ↓
03_model_training.ipynb
  · 划分训练集和测试集
  · 进行缩放和异常值处理
  · 训练并比较多个模型
```

主要特征工程包括：

- 对收入、负债、申请金额、利率等长尾变量做 `log1p` 变换；
- 只用训练集计算异常值截断阈值，避免测试集信息进入训练；
- 将收入来源转换为「是否有这类收入」的标记；
- 构造 `Log_DTI` 和 `Age_Duration` 两个新特征；
- 对类别变量做 one-hot 编码；
- 没有历史贷款的记录，其历史金额和还款额按 0 处理。

## 5. 模型结果

训练 Notebook 使用随机抽样的 80% 数据训练、20% 数据测试，并保持违约比例大致一致。

| 模型 | 特征版本 | Accuracy | AUC | F1 |
|---|---|---:|---:|---:|
| Logistic Regression | 基础特征 | 0.6717 | 0.7148 | 0.7406 |
| Logistic Regression | 加入新特征 | 0.6719 | 0.7148 | 0.7407 |
| XGBoost | 基础特征 | 0.7097 | 0.7587 | 0.7740 |
| XGBoost | 加入新特征 | 0.7100 | 0.7587 | 0.7745 |
| Random Forest | 基础特征 | 0.7256 | 0.7774 | 0.7831 |
| Random Forest | 加入新特征 | **0.7259** | **0.7795** | **0.7831** |
| MLP | 基础特征 | 0.6977 | 0.7485 | 0.7727 |
| MLP | 加入新特征 | 0.6966 | 0.7473 | 0.7652 |

指标说明如下：

- **Accuracy**：预测正确的比例；
- **AUC**：模型区分高风险和低风险样本的能力，越接近 1 越好；
- **F1**：综合考虑查准率和查全率的指标。

增强随机森林的 AUC 最高。

![模型 AUC 对比](reports/figures/model_auc_comparison.png)

![随机森林特征重要性](reports/figures/feature_importance_random_forest.png)

完整结果见 [`reports/tables/model_results.csv`](reports/tables/model_results.csv)。

## 6. 随机切分与时间切分对比

为检验模型对未来贷款记录的泛化能力，项目新增了统一的随机切分与时间切分对照实验。每种 setting 使用 5 个固定 seeds（42、43、44、45、46），结果报告均值 ± 样本标准差。两种切分使用相同的特征、模型和预处理流程；异常值截断阈值以及缩放参数均只在训练集上拟合。

- **随机切分**：从全部建模样本中分层抽取 20% 作为测试集，因此训练集和测试集包含不同年份的记录；
- **时间切分**：使用 2009—2018 年的申请记录训练，使用 2019—2021 年的申请记录测试。训练集有 65,962 条记录，测试集有 55,499 条记录，测试集违约率为 56.91%。

### 6.1 测试集标签比例

两种切分的测试集违约率并不完全相同。5 个 seeds 下，随机测试集的违约率为 **58.66% ± 0.00%**，时间测试集为 **56.91% ± 0.00%**，平均相差 **1.75 个百分点**。因此，Accuracy 和 F1 的变化有一部分可能来自标签比例变化；AUC 对分类阈值和标签比例相对不敏感，更适合用来比较跨时间的排序能力。

| 测试集 | 样本数 | 违约率 |
|---|---:|---:|
| Random split | 24,293 | 58.66% ± 0.00% |
| Temporal split | 55,499 | 56.91% ± 0.00% |

以下结果使用加入 `Log_DTI` 和 `Age_Duration` 的增强特征集。数值由 [`src/evaluate_split_comparison.py`](src/evaluate_split_comparison.py) 生成，便于重复运行。由于该脚本统一了特征列顺序和预处理流程，其随机切分数值与第 5 节 Notebook 的历史输出可能存在轻微差异；这里重点比较同一脚本下两种切分方式的相对变化。

其中，相对 AUC 下降定义为 `(random_auc - temporal_auc) / random_auc`，用于衡量模型对时间分布变化的敏感程度。下表报告 5 个 seeds 的均值 ± 样本标准差。

| 模型 | 随机切分 AUC | 时间切分 AUC | AUC 变化 | 相对 AUC 下降 | 随机切分 Accuracy | 时间切分 Accuracy |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.7140 ± 0.0045 | 0.6956 ± 0.0000 | -0.0184 ± 0.0045 | 2.57% ± 0.62% | 0.6746 ± 0.0039 | 0.6382 ± 0.0000 |
| XGBoost | 0.7636 ± 0.0042 | 0.7248 ± 0.0000 | -0.0389 ± 0.0042 | 5.09% ± 0.52% | 0.7121 ± 0.0037 | 0.6512 ± 0.0000 |
| Random Forest | 0.7828 ± 0.0038 | 0.6984 ± 0.0009 | -0.0844 ± 0.0038 | 10.78% ± 0.43% | 0.7301 ± 0.0037 | 0.6561 ± 0.0005 |
| MLP | 0.7491 ± 0.0023 | 0.6914 ± 0.0130 | -0.0577 ± 0.0133 | 7.70% ± 1.76% | 0.7006 ± 0.0026 | 0.6518 ± 0.0035 |

![随机切分与时间切分的 AUC 对比](reports/figures/random_vs_temporal_auc.png)

时间切分下所有模型的平均 AUC 均有所下降，其中随机森林的相对下降约 **10.78% ± 0.43%**，说明它虽然在 IID 随机切分中表现最好，但对时间分布漂移更敏感。XGBoost 在时间测试集上取得最高平均 AUC **0.7248**，表现出更好的跨时间稳健性。随机切分得到的结果可能混合了年份相近、数据生成机制相同的记录，因此更适合作为样本内基准，而不能直接视为未来年份的表现。

完整的均值和标准差结果见 [`reports/tables/split_comparison.csv`](reports/tables/split_comparison.csv)，逐 seed 原始结果见 [`reports/tables/split_comparison_by_seed.csv`](reports/tables/split_comparison_by_seed.csv)，增强特征集的跨时间汇总见 [`reports/tables/random_vs_temporal_summary.csv`](reports/tables/random_vs_temporal_summary.csv)。

### 6.2 2017 年字段切换的消融实验

四个字段在 2017 年中出现同步缺失变化：`MaritalStatus`、`EmploymentStatus`、`OccupationArea` 和 `UseOfLoan`。在建模数据中，它们已经经过 one-hot 编码，对应的列前缀分别为 `Marital_`、`EmpStatus_`、`Occ_` 和 `Use_`。下面同时比较随机切分和时间切分下，增强特征集在保留和删除这些 one-hot 列时的结果；表中的 Δ 定义为 `Drop - Keep`。

| 模型 | Random Keep | Random Drop | Δ Random | Temporal Keep | Temporal Drop | Δ Temporal |
|---|---:|---:|---:|---:|---:|---:|
| LR | 0.7140 ± 0.0045 | 0.7120 ± 0.0042 | -0.0020 ± 0.0006 | 0.6956 ± 0.0000 | 0.6931 ± 0.0000 | -0.0025 ± 0.0000 |
| XGB | 0.7636 ± 0.0042 | 0.7637 ± 0.0044 | +0.0000 ± 0.0007 | 0.7248 ± 0.0000 | 0.7269 ± 0.0000 | +0.0021 ± 0.0000 |
| RF | 0.7828 ± 0.0038 | 0.7796 ± 0.0039 | -0.0031 ± 0.0007 | 0.6984 ± 0.0009 | 0.7026 ± 0.0010 | +0.0042 ± 0.0011 |
| MLP | 0.7491 ± 0.0023 | 0.7479 ± 0.0039 | -0.0013 ± 0.0029 | 0.6914 ± 0.0130 | 0.7000 ± 0.0045 | +0.0086 ± 0.0089 |

随机切分下，删除字段对模型的影响较小且方向不完全一致；时间切分下，随机森林的平均 AUC 从 **0.6984 ± 0.0009** 提升到 **0.7026 ± 0.0010**，XGBoost 也小幅提升，MLP 从 **0.6914 ± 0.0130** 提升到 **0.7000 ± 0.0045**，但逻辑回归略有下降。

![随机切分下的字段消融](reports/figures/random_proxy_ablation_auc.png)

![2017 年字段切换消融实验](reports/figures/temporal_proxy_ablation_auc.png)

消融实验的均值和标准差结果见 [`reports/tables/proxy_ablation.csv`](reports/tables/proxy_ablation.csv)，最终对照表见 [`reports/tables/proxy_ablation_summary.csv`](reports/tables/proxy_ablation_summary.csv)，逐 seed 结果见 [`reports/tables/proxy_ablation_by_seed.csv`](reports/tables/proxy_ablation_by_seed.csv)；测试集标签比例见 [`reports/tables/split_label_prevalence.csv`](reports/tables/split_label_prevalence.csv)。

## 7. 文件结构

```text
.
├── README.md
├── requirements.txt
├── data/
│   ├── README.md
│   ├── raw/                 # 原始数据，本地保存，不提交
│   ├── interim/             # 中间数据，本地保存，不提交
│   └── processed/           # 建模数据，本地保存，不提交
├── notebooks/
│   ├── 01_data_preprocessing.ipynb
│   ├── 02_exploratory_analysis.ipynb
│   └── 03_model_training.ipynb
├── src/
│   ├── audit_data_quality.py
│   ├── evaluate_split_comparison.py
│   └── plot_model_results.py
└── reports/
    ├── figures/
    └── tables/
```

旧版 Notebook 和重复图表放在本地 `local_archive/`，并且被 `.gitignore` 忽略。

## 8. 运行方法

建议使用 Python 3.10 或更新版本：

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

把原始文件放到：

```text
data/raw/LoanData_Bondora.csv
```

然后启动 Jupyter：

```bash
jupyter lab
```

按编号依次运行 `notebooks/` 下的三个 Notebook。

完成基础模型训练后，可运行以下脚本，使用固定的 5 个 seeds（42—46）生成随机切分、时间切分、标签比例和 2017 年字段消融实验的 mean ± std 结果：

```bash
python src/evaluate_split_comparison.py
```

逐 seed 的原始结果同时保存在 `reports/tables/*_by_seed.csv`，便于进一步检查不同随机种子的稳定性。

如仅需复核上述两项数据质量结论，无需重新训练模型，可运行：

```bash
python src/audit_data_quality.py
python src/plot_model_results.py
```

## 数据与许可证

原始数据不随仓库公开。使用和再分发数据时，请遵守数据提供方的规定。