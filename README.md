# 金融 GitHub 学习清单

这份清单偏向“值得拆开学习”的开源项目，而不只是明星数高的项目。建议先按主题浅看一遍 README 和 examples，再挑 1-2 个方向深入复现。

## 推荐优先级

| 优先级 | 项目 | 方向 | 为什么值得学 |
| --- | --- | --- | --- |
| 1 | [microsoft/qlib](https://github.com/microsoft/qlib) | 量化研究平台、Alpha、回测 | 微软开源的 AI 量化研究框架，适合学习数据、模型、回测、实验管理如何串起来。 |
| 1 | [OpenBB-finance/OpenBB](https://github.com/OpenBB-finance/OpenBB) | 金融数据平台、终端、API | 适合学习金融数据接入、命令式分析工具和大型 Python 项目的组织方式。 |
| 1 | [PyPortfolio/PyPortfolioOpt](https://github.com/PyPortfolio/PyPortfolioOpt) | 投资组合优化 | 上手友好，适合从均值方差、风险模型、约束优化进入资产配置。 |
| 1 | [dcajasn/Riskfolio-Lib](https://github.com/dcajasn/Riskfolio-Lib) | 组合优化、风险度量 | 风险模型更丰富，适合进阶学习 CVaR、风险平价、层次风险平价等方法。 |
| 2 | [skfolio/skfolio](https://github.com/skfolio/skfolio) | 组合优化、机器学习接口 | 风格接近 scikit-learn，适合学习怎样把金融建模做成可组合、可验证的 API。 |
| 2 | [polakowo/vectorbt](https://github.com/polakowo/vectorbt) | 向量化回测、策略研究 | 非常适合学习“快”的回测系统如何设计，也适合做策略参数扫描。 |
| 2 | [quantlib/QuantLib](https://github.com/quantlib/QuantLib) | 衍生品定价、利率模型 | 金融工程经典项目，适合学习期权、债券、曲线、定价引擎的工业级抽象。 |
| 2 | [domokane/FinancePy](https://github.com/domokane/FinancePy) | 金融工程、定价模型 | Python 实现更容易读，适合把 QuantLib 里较重的概念用更轻的方式理解。 |
| 3 | [AI4Finance-Foundation/FinRL](https://github.com/AI4Finance-Foundation/FinRL) | 强化学习交易 | 适合学习 RL 在交易中的完整实验流程，但要特别注意样本外验证和过拟合。 |
| 3 | [ranaroussi/quantstats](https://github.com/ranaroussi/quantstats) | 策略绩效分析 | 适合学习收益、回撤、Sharpe、报告生成等策略评估指标。 |
| 3 | [pmorissette/bt](https://github.com/pmorissette/bt) | 组合策略回测 | API 简洁，适合学习再平衡、权重分配、策略树这些基本构件。 |
| 3 | [wilsonfreitas/awesome-quant](https://github.com/wilsonfreitas/awesome-quant) | 资源索引 | 适合作为地图使用，用来继续发现量化金融库、课程、书籍和数据源。 |

## 建议学习路线

### 1. 先建立金融工程和组合优化基础

从 [PyPortfolioOpt](https://github.com/PyPortfolio/PyPortfolioOpt) 开始，重点看：

- expected returns 和 risk models 如何估计
- efficient frontier 如何加约束
- Black-Litterman、HRP、CVaR 这些方法解决了什么问题

然后看 [Riskfolio-Lib](https://github.com/dcajasn/Riskfolio-Lib) 和 [skfolio](https://github.com/skfolio/skfolio)，比较它们对“风险”和“优化器接口”的抽象差异。

### 2. 再看回测和策略研究

建议顺序：

1. [bt](https://github.com/pmorissette/bt)：理解策略、权重、再平衡。
2. [vectorbt](https://github.com/polakowo/vectorbt)：理解向量化回测和大规模参数实验。
3. [qlib](https://github.com/microsoft/qlib)：理解数据、模型、信号、组合构建、评估如何形成研究流水线。

### 3. 金融工程方向看定价库

如果你对期权、债券、利率曲线、信用产品感兴趣：

- 先看 [FinancePy](https://github.com/domokane/FinancePy)，代码更轻，更适合阅读。
- 再看 [QuantLib](https://github.com/quantlib/QuantLib)，学习工业级定价系统怎样抽象 instrument、pricing engine、term structure。

### 4. 数据平台和工具工程

[OpenBB](https://github.com/OpenBB-finance/OpenBB) 适合从工程角度学习：

- 多数据源接入
- 命令行/SDK/API 的分层
- 金融对象如何建模
- 大型开源 Python 项目的目录结构和扩展方式

## 每个项目可以怎么拆

阅读一个金融项目时，不建议只跑 demo。可以按这个顺序拆：

1. 看 examples 或 notebooks，找到最小可运行例子。
2. 追踪数据结构：价格、收益率、权重、订单、持仓、风险矩阵分别怎么表示。
3. 追踪核心抽象：strategy、portfolio、optimizer、engine、model 这些对象的边界在哪里。
4. 找一个简单策略或模型复现出来。
5. 改一个假设，比如手续费、调仓频率、风险约束、训练窗口，再观察结果变化。

## 小心事项

- 金融回测很容易过拟合。任何策略项目都要重点看样本外测试、交易成本和数据泄漏。
- 明星数不等于可直接用于实盘。学习时更应该关注假设、接口设计和验证方法。
- 衍生品定价库更适合学模型和工程抽象，不适合一开始就追求完整掌握。
- 强化学习交易项目可以启发实验设计，但不要把 backtest reward 当成真实可交易收益。

