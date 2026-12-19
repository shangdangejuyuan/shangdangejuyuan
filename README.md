# 通信算法与金融科技实验

用 Python 做仿真，用 SQL 构造特征，再用交互图表检验结果。点击下方预览即可开始实验，也可以导出 CSV 自行分析。

| [通信算法 · 2×2 MIMO 检测](https://shangdangejuyuan.github.io/signal-credit-lab/#radio) | [银行科技 · 信贷策略回测](https://shangdangejuyuan.github.io/signal-credit-lab/#credit) |
| :--- | :--- |
| [![对比 ZF 和 MMSE 的误码率与星座图](https://raw.githubusercontent.com/shangdangejuyuan/signal-credit-lab/main/previews/radio.png)](https://shangdangejuyuan.github.io/signal-credit-lab/#radio) | [![调整审批阈值，观察坏账率与模拟收益](https://raw.githubusercontent.com/shangdangejuyuan/signal-credit-lab/main/previews/credit.png)](https://shangdangejuyuan.github.io/signal-credit-lab/#credit) |
| 固定每流 Eᵦ/N₀ 为 10 dB，把发射相关系数从 0 调到 0.90。观察 ZF 和 MMSE 的误码率与星座图如何变化。 | 固定验证期选出的 9% 审批阈值，切换到测试期。比较通过率、获批样本坏账率与模拟收益。 |
| [在线实验](https://shangdangejuyuan.github.io/signal-credit-lab/#radio) · [仿真原理](https://github.com/shangdangejuyuan/signal-credit-lab/tree/main/radio) · [Python](https://github.com/shangdangejuyuan/signal-credit-lab/blob/main/radio/simulate.py) | [在线实验](https://shangdangejuyuan.github.io/signal-credit-lab/#credit) · [回测设计](https://github.com/shangdangejuyuan/signal-credit-lab/tree/main/credit) · [SQL](https://github.com/shangdangejuyuan/signal-credit-lab/blob/main/credit/features.sql) |

[查看完整项目与复现步骤](https://github.com/shangdangejuyuan/signal-credit-lab)　·　[下载源码和离线网页](https://github.com/shangdangejuyuan/signal-credit-lab/archive/refs/heads/main.zip)

通信实验使用模拟信道。信贷实验使用 20,000 条合成申请，仅供教学，不用于真实审批。
