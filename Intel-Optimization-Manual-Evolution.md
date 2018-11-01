Intel的优化手册出现的较晚，但是使用频率很高，而且难度较大，涉及到CPU微架构层面，指令流水线，Cache结构层面，编译器，程序设计各方面的知识体系。这几本优化手册中分别对从386开始直至最新的Skylake CPU的微架构和指令流水线都做了详尽的介绍，非常具有参考价值。以后我们会专门开一个专题介绍Intel CPU的微架构和指令流水线的技术发展史。

最初的优化手册是一篇应用文档，编号AP-526，文档名称Optimization’s For Intel’s 32-Bit Processors（Order#: 242816-001, 1995年），指导386，486，Pentium 以及Pentium Pro上的优化。

随后1998/1999年 发布的参考手册，文档名为Intel® Architecture Optimization (Order#: 245127-001)，讲解对Pentium II和Pentium III的优化技术。

1999-2001年发布了针对Pentium 4的优化手册Intel Pentium® 4 Processor Optimization(Order#: 248966)。根据Order#来看，这本Pentium 4的优化手册也是目前最新版本优化手册的第一版。18年过去了，优化手册的Order#没有更改过。

最新的优化手册戳这里https://software.intel.com/en-us/articles/intel-sdm#optimization

**The History of Optimization Manual**  

|Document	|Order#/Publish|Description|
|-|-|-|
|Optimization's For Intel's 32-Bit Processors|Order#: 242816-001  1995 Oct |Optimization Guide for i386, i486, Pentium(R), and Pentium Pro processors |
|Intel(R) Architecture Optimization Reference Manual|Order#: 245127-001  1999|Optimization Guide for Pentium(R) II and Pentium III processors|
|Intel(R) Pentium(R) 4 Processor Optimization Reference Manual|Order#: 248966  2001|Optimization Guide for Pentium(R) 4 processor|
|[Intel® 64 and IA-32 architectures optimization reference manual](https://software.intel.com/en-us/articles/intel-sdm#optimization)|Order#: 248966-040  2018 May|Intel® 64 and IA-32 architectures optimization reference manual provides information on Intel® Core™ processors, NetBurst microarchitecture, and other recent Intel® microarchitectures. It describes code optimization techniques to enable you to tune your application for highly optimized results when run on Intel® Atom™, Intel® Core™ i7, Intel® Core™, Intel® Core™2 Duo, Intel® Core™ Duo, Intel® Xeon®, Intel® Pentium® 4, and Intel® Pentium® M processors.|
