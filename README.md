# Collegium

A 股量化实验仓库。代码里的项目名是 QuantSystem，用来拉取行情、计算因子、回测策略，并输出风控和报告。

这是研究和学习用的回测工具，结果不构成投资建议。

## 功能

- 用 AKShare 获取并清洗行情
- 技术因子、基本面因子和另类因子
- 动量、双均线和均值回归策略
- 仓位、止损、回撤和行业集中度限制
- 回测绩效、图表和报告
- 纸面交易与状态查看

仓库里还有论文草稿：`paper_english.md`、`paper_latex.tex`，以及 `QuantSystem-paper/`。

## 安装

```bash
git clone https://github.com/RomanCohort/Collegium.git
cd Collegium
pip install -r requirements.txt
```

## 命令

```bash
# 获取数据
python main.py fetch --symbols 000001,600000 --start-date 2023-01-01

# 回测。策略可选 momentum、dual_ma、mean_reversion
python main.py backtest --symbols 000001,600000 --start-date 2023-01-01 --strategy dual_ma --report

# 纸面交易
python main.py paper

# 查看状态
python main.py status
```

不写日期时，回测默认使用最近一年。初始资金可以在命令行用 `--capital` 指定，也可以改 `config/settings.py`。

## 目录

```text
main.py            命令行入口
config/            回测和风控参数
data/              获取与清洗
factors/           因子
strategy/          策略
backtest/          回测引擎和绩效
risk_manager/      风控
execution/         执行
analysis/          报告
monitoring/        监控
results/           输出
tests/             测试
```

## 测试

```bash
python -m unittest tests/test_all.py
```

## 许可证

见 [LICENSE](LICENSE)。
