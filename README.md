# 销售对话条件撤回后的证据显示控制与评测

客户在销售对话中改变计费方式、部署要求等条件后，旧报价可能失效，其他在屏资料仍然适用。本研究按资料对业务字段的依赖选择暂停范围，分别度量失效条目继续显示和有效条目暂时缺失的时长。

## 获取复现材料

[下载 v1.0.0 复现包](https://github.com/linmohan00-rgb/sales-evidence-display-replication/releases/download/v1.0.0/sales-evidence-display-replication-v1.0.0.zip) · [版本记录](https://github.com/linmohan00-rgb/sales-evidence-display-replication/releases/tag/v1.0.0)

ZIP 的 SHA-256 为 `2544cc31667042bc15ab607b57a14085001954c10b1356b160edf405e7380526`。解压后进入 `审稿复现材料`，首先执行以下命令。

```sh
python -B verify_package.py
```

校验程序使用 Python 标准库。包内 `README.md` 给出环境版本、训练和评分命令，以及从每张表返回逐例记录的方法。完整运行还包括 15 折训练、23,040 次多初态回放、公开语料取源与外部模型推理。

## 结果如何解释

- 原初态下，在给定八种策略中，范围回退在两种输入上同时达到最小损失的代价比约为 6.15 至 25.09。换初态后，最优策略可能改变。
- CrossWOZ 的两个宏 F1 差值来自同一已用测试卷上冻结预测的事后配对比较。程序和协议保留了不同模型的判决规则及逐例结果。
- 包内工作台样例展示如何将一笔报价的正文、上下屏事件与同场失效依据对应。真实销售通话中的两类业务损失仍需独立标注。

## 数据与许可

包内 `数据来源与使用说明.md` 按数据源列出作者、固定版本、复用条件和上游入口。CrossWOZ 语料和规则代码随附其 Apache 2.0 许可，SIMMC 的派生摘录按 CC BY-NC-SA 4.0 提供，PSCon 数据由发布方按 CC BY 4.0 提供。其他须从上游取得的输入由相应脚本下载并校验。复用具体文件时请遵循该项的原始许可、署名和用途条件。[CrossWOZ](https://github.com/thu-coai/CrossWOZ) · [SIMMC](https://github.com/facebookresearch/simmc) · [PSCon](https://github.com/JieZouIR/PSCon)
