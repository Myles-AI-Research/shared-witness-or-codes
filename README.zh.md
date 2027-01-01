# 共享见证查询中的配对信息

[English](README.md)

两份演员名单里可能既有相同的名，也有相同的姓，却没有同一个人。要区分这种情况和真正的人员重合，系统得额外保存多少比特？

[研究札记](paper.pdf) · [LaTeX 源文件](paper.tex) · [构建 PDF](BUILD.md) · [Lean 证明](Pairing.lean) · [核验对照与前人工作](Verification.md) · [实测记录](results/)

当解码器对两种属性的计数一无所知时，经典的群组检测就已足够。这里，我们让解码器**免费获得两份完整的直方图**。我们在共同的背景上切换一个矩形内的配置，由此推导下界。对匹配而言，不能填满一整个矩形，因此另用一种提取方法。

- 考虑两边各有至少 s 个标签、规模为多项式量级的网格。若每份名单可任取至多 s 个不重复的条目，且每份名单都允许出现 e 个对抗性错误，则共用的一组二元 OR 测试需要的比特数量级为 s² + se。对不受限制的编码器，所需比特数量级为 s log s + e。两项结论都要求允许用单元素名单探测，并且对每一对满足约定条件的名单都给出正确答案。
- 对匹配而言，根据直方图选定的一组测试需要的比特数量级为 s log s + se。观测受限于 OR 运算、允许的查询族以及量词的选取，都会影响结论。
- 在一项使用 2,378 个影片 ID 的开发实验中，直接预测 14 个标识符的输出头在 4,305 对正例中答对了 4,236 对，在 4,326 对互不相交的名单上没有误报。整个过程无须扫描词表。保存全部事实的表占用空间更小，且全部答对。文本迁移效果和误报情况随提示词与语料库的变化而显著波动。这里的数值均来自实验，不提供比特数保证。

## 预印本更新

1.0.1 版采用 JMLR 官方预印本版式，保留了 [v1.0.0](https://github.com/Myles-AI-Research/shared-witness-or-codes/releases/tag/v1.0.0) 的命题、证明、测量结果、注意事项和 Lean 核验范围。论文现已附上带链接的参考文献。采用这一版式不代表已经投稿或获接收。

## 复现步骤

请重新解压一份文件包，在其根目录下使用标准 CPython 3.13.7 运行以下命令。请保持断言开启。第一条命令无须下载任何文件，也不依赖第三方包。

```sh
python -B check.py
```

这会核对 SHA-256，重新运行有限枚举程序，并汇总已封存的日志。定理名称检查仅核对随包提供的日志。若已有供 Lean 4.36.0 使用的 mathlib 工作副本，版本为提交 `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`，且有配套的构建产物，请替换文件路径后，在 mathlib 工作区运行以下命令。

```sh
lake env lean -j1 /absolute/path/to/Pairing.lean
```

也可以配好相应的 LEAN_PATH 后运行 `lean -j1 Pairing.lean`，两种方式等效。无须修改源码或导入私有模块。参见 [30 份公理依赖报告](results/lean.txt)。

若要在 CPU 上重新训练，请使用 NumPy 2.3.2 和 PyTorch 2.8.0+cpu（PyTorch 提供的 CPU 版 wheel 包）。命令参数应为一个**新目录**。程序会通过 HTTPS 获取公开元数据，核对有版本记录的输入，训练报告中的所有输出头，去除计时字段后比较 JSON 记录。程序不会下载模型权重。换用其他数值库或机器可能改变浮点得分。若有不一致，请先查明原因再使用结果。参考环境为 Windows x64，数值计算使用单线程。请预留几分钟时间和几 GB 内存。

```sh
python -B check.py new-run
```

若只运行其中一部分，请先创建一个可写的数据目录，再从当前目录使用以下命令。ACL 实验沿用影片实验校准时选定的设置。后续对照实验采用固定设置。高难度试验在划分样本池之前使用全部抽取的样本对。

```sh
python -B bench.py movies data > movies.jsonl
python -B bench.py acl data movies.jsonl > acl.jsonl
python -B controls.py data > controls.jsonl
python -B strong.py data > strong.jsonl
python -B hard.py data > hard.jsonl
python -B failures.py data
```

要重新构建 [11 页的 PDF](paper.pdf)，请按 [LaTeX 构建说明](BUILD.md) 操作。说明中列出了官方样式的修订版本、SHA-256、时间戳以及获取样式的命令。为方便 v1.0.0 的读者，原 [Typst 源文件](paper.typ) 仍保留在原路径下，须与 [v1.0.0 的构建脚本](https://github.com/Myles-AI-Research/shared-witness-or-codes/blob/v1.0.0/build.py) 配套使用。当前版本使用 [paper.tex](paper.tex) 构建。

## 如何解读测量结果

目标是求两组已记录字符串的交集。在开放世界中，未记录的事实必须保留为未知。所有记录中的事实都已用于训练，只有事实的某些组合被留出。负例经过刻意挑选，难度较高，两份名单里至少有一个相同的首词。结果中，`ok` 是在仅有一个正确答案的正例查询中准确答出完整姓名的次数，`wrong` 是在这类查询中答错姓名且未被拒答机制拦下的次数，`fp` 是在两份名单不相交的查询中返回任何姓名的次数。对应分母为 `npos` 和 `nneg`。`top` 忽略拒答机制。失败样例给出从零开始的记录 ID、真值和拒答判断前的预测，空值记为 -1。样例依次为拒答、姓名错误、误报。Null 表示没有相应样例。阈值 `empty` 表示负无穷。曲线数据行使用测试集负例，仅供诊断。

标签 `acl` 和 `acl23` 分别指 2024 年和 2023 年。`alpha` 使用字典序。`two` 预测每份名单中出现最频繁的两个人。`unit` 给出不使用缓存时单次查询的耗时，适用时包括提取标题特征的时间。报告中的大小计入紧凑存储的数组和字典，不计运行时对象开销。训练成本、校准、内存和失败分析详见研究札记。

## 复用与来源

请引用 *Pairing information in shared-witness queries* [1.0.1 版](https://github.com/Myles-AI-Research/shared-witness-or-codes/releases/tag/v1.0.1)。请保留已有声明，并标明所做的修改。本研究与最初的筛选工作源于 AI4Math 项目。Codex 协助开展研究、开发软件、完成证明和撰写文稿。这不代表已经过外部评审。

- [MIT 许可](LICENSE) 适用于研究脚本、[Pairing.lean](Pairing.lean) 和本 README 中的代码示例。AI4Math 构建辅助脚本 [build.py](build.py) 和 [check_pdf.py](check_pdf.py) 以及空白 LaTeX 模板适用单独的 [MIT 声明](STYLE-LICENSE)。再分发代码时请保留相应声明。
- 在著作权适用的范围内，[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 适用于原创文字、文章源文件、论文、表格及数值结果的原创汇编。SHA256SUMS 是文件完整性记录。嵌入字体和依赖项的输出仍适用各自的条款。
- 上述许可不涵盖 JMLR 官方样式、第三方数据集、预训练权重和 mathlib 源码。输入数据和依赖项仍适用各自的条款。参见[来源与权利说明](Verification.md)。
