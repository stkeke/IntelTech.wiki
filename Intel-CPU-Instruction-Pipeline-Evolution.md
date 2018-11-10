# Introduction
这里我们先给出一个总图，包括了从8086到Pentium 4 CPU指令流水线的参考对比。<BR>
其中Pentium 4的流水线图来自于https://s3.amazonaws.com/hs-wordpress/wp-content/uploads/2017/12/13162402/235_021.jpg <BR>

![processorpipeline](https://user-images.githubusercontent.com/6504403/48043403-8c162780-e1c1-11e8-96e9-77cec58ff705.png)

从图中可以看出指令流水线从简单到复杂的演化过程。但是无论如何变化，CPU的指令执行过程总基本遵循下列阶段
* 从内存中获取指令，取指Fetch阶段
* 将指令翻译成执行逻辑，译码Decode阶段
* 执行单元执行指令，执行EXEC阶段
* 将执行结果保存，回写Write-Back(WB)阶段

随着CPU功能和性能的增强，每个阶段的都在变得复杂，流水线的级数(也叫深度)也变得越来越多。Pentium Prescott达到了31级流水洗，幸亏Intel没有公布细节，否则又将是微机原理考试中一道大题的候选。

流水线也并非越深越好，在Intel推出Core微架构的时候，果断放弃了Pentium 4的NetBurst的超深度流水线，而是基于Pentium M架构（Pentium III架构加上Pentium 4的某些特性）增强而来。

由简入繁，化繁为简，大道很简单。
