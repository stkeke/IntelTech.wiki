Intel出版的各类文档包括Manual, Handbook, Guide, Data Sheet, Data Book，Application Note等。 不同的文档类型面向与不同的用户群体。从底层的硬件系统设计人员，到系统程序员(设计BIOS，操作系统，编译器，实用工具等)，到上层的应用程序设计人员等都属于Intel CPU的用户群体。

Manual和Handbook在中文里都翻译作“手册”，但是这两种手册有细微的差别，从用途上来看，Manual中提供设备的接口和使用信息，告诉读者如何做，如何用；Handbook提供设备规范文档，可以作为手头的参考书，需要的时候查询使用，即设备的Data Sheet/Specification的合集。

Data Sheet和Data Book都是用于定义设备的电气参数规范，但是Data Sheet往往单独发布，Data Book会把多种相关的设备组合成册出版。早期的Data Sheet包含在Component Data Catalog手册中，似乎没有Order#，以年份区分版本。现在还能搜索到的Catalog包括：  

|Earlier Catalog |
|-|
|Intel Component Data Catalog 1978<BR>Intel Component Data Catalog 1979<BR>Intel Component Data Catalog 1981<BR>Intel Component Data Catalog 1982<BR>Systems Data Catalog 1981|

从1983年起，Intel的Catalog手册过度更名为按产品线分类的各种handbook手册。例如下列手册，只是名称改了，功能与上述的catalog手册一致。

|Later Handbook |
|-|
|Intel Microprocessors and Peripherals Handbook 1983<BR>Intel Microprocessor and Peripheral Handbook Volume 2 1987<BR>Intel Microprocessors and Peripheral Handbook Volume 1 1988<BR>Intel Microprocessor and Peripheral Handbook Vol 1 1989<BR>Intel Microprocessor and Peripheral Handbook Volume 2 1989|  
|Memory Component Handbook 1983 <BR> Intel Memory Components Handbook 1984  |
|Intel Software Handbook 1984  <BR> Intel Software Handbook 1985  |
| Intel Microsystem Components Handbook Volume 1 1984  <BR>Intel Microsystem Components Handbook Volume 2 1984  <BR> Intel Microsystem Components Handbook Volume 1 1985  <BR> Intel Microsystem Components Handbook Volume 2 1985  <BR> |
|Microsystem Components Handbook Peripherals Volume 2 1986  |

下面的这张截图中是文档变化的说明  
![doc-change](https://user-images.githubusercontent.com/6504403/47972160-665f2480-e0d4-11e8-8574-af246cf2b739.png)

 
至Pentium时代起，Handbook似乎又改名成为了Data Book。1993年出版的Pentium User Manual卷1的Literature说明页中使用的是handbook名称，但是在1995出版的Pentium Processor Family Developer’s Manual卷1的Literature说明页中使用的就是databook名称了。如下图所示：  
![handbook2databook](https://user-images.githubusercontent.com/6504403/47973209-2ef57580-e0de-11e8-80c4-4fcc92d2abc6.png)  

Application Note通常篇幅不大，通常就某个技术专题讲解，例如AP-67 8086 System Design讲解如何设计基于8086 CPU的系统，AP-61 Multitasking for the 8086讲解8086上的多任务实现。Application Note有时候会简写成AP-XXX，偶尔也可能会简写成AN-XXX，XXX代表一个数字序号。与某个设备相关联的Application Note可能会以附录的形式出现在设备手册后，以方便参考和查阅。

Manual可以进一步按照功能和用途来划分，更容易理清条理，掌握Intel文档的细分，从而更加快速的定位所需的章节或者文档。不管是组合成册出版，还是单独发行，或者按需发行，Intel的manual可以大致分成四个系列 --- 程序员参考手册（Programmer’s Reference Manual, PRM），指令参考手册(Instruction Set Reference，ISR)和硬件参考手册（Hardware Reference Manual, HRM）以及后来针对不同CPU型号出版的优化手册(Optimization Manual, OM)。

PRM主要是面向于程序员，讲解Intel芯片为其提供的执行环境，服务，和编程模型等。 PRM主要分成两大部分讲解，通常第一部分Application Programming，面向与应用程序员，通常讲述应用程序员可见的寄存器，数据类型和指令集等内容。第二部分System Programming，面向系统程序开发者，讲述系统程序员关心的寄存器，CPU工作模式，保护机制，以及特权指令集等内容； 

HRM则是面向硬件设计人员，供其理解Intel芯片接口以及使用方法，讲述的内容集中在功能层面，也时候也称为框图层面(block-diagram-level)。

指令参考手册ISR比较简单，是设备对应的指令集的完整参考列表。早期的指令集简单数量少，ISR与PRM集成在一起讲述，后来ISR单独作为一个完整的附录出现，最终ISR的篇幅增加到了一本书的厚度单独出版，现在Intel的ISR手册是SDM三卷本中最厚的一本，超过了2000页。

Guide文档通常是指操作系统/系统软件编写指南(OS/System Writer’s Guide, OSWG or SSWG)。CPU以及周边设备的电气规范规范(应用电压，温度等)一般可以从各种的handbook，Data book或者data sheet中找到。HRM与Data Sheet的主要区别在于描述的层面不一样，Data Sheet集中在电气层面，HRM在功能层面。

作为一个例子，下面我们简单地看一下从8086到80286 Intel文档的演化。

由于早期的CPU结构简单，功能单一，所以对应的文档篇幅也不大。例如8086和PRM/HRM以及8087的PRM/HRM作为一册出版，书中甚至还包括了参考性质的Data Sheet内容。

但是到了80286时代，我们就可以清晰地看到286的文档包括独立发行的PRM，HRM，OSWG，Data Sheet和周边设备手册。其中286的PRM有多个版本，1983版只有286的PRM，1985年在附录中补充了287数字协处理器的PRM，1987版则正式出版为80286 and 80287 PRM。由于保护模式的引入，为多任务操作系统了硬件级别的支持，还单独出版了一本《iAPX 286 Operating Systems Writer’s Guide》，到386时代，除了PRM和HRM，还单独出版了《80386 System Software Writer’s Guide》

接下来我们会详细讲解每一类参考所包含的内容，以方便大家可以按图索骥，快速找到自己需要的文档以及定位相应的章节。  
[Programmer's Reference Manual - PRM](https://github.com/stkeke/IntelTech/wiki/Programmer's-Reference-Manual)  
[Hardware Reference Manual - HRM](https://github.com/stkeke/IntelTech/wiki/Hardware-Reference-Manual)  
[Instruction Set Reference - ISR](https://github.com/stkeke/IntelTech/wiki/Instruction-Set-Reference)  
[Optimization Manual - OM](https://github.com/stkeke/IntelTech/wiki/Intel-Optimization-Manual-Evolution)  

|FAQ|
|-|
|注1：Q: 既然PRM里面已经包含了System Programming部分，为什么还要单独出版一本OS Writer’s Guide或者System Software Writer’s Guide呢？两者是否有重叠部分或者各自倾向的人群？<BR>A: System Programming主要讲述CPU提供的系统编程接口，例如内存管理，保护机制，多任务支持，输入输出接口，中断和异常，初始化，协处理器和多处理器支持，调试支持等。OSWG/SSWG则会更有针对性的讲解某个特性，也会提供一些样板参考示例代码。尽管有重叠的内容，OSWG/SSWG并不是System Programming的超集，所以系统程序员既需要阅读System Programming，也需要参考OSWG/SSWG。|
|注2：Q: Intel OS Writer’s Guide（OSWG）和其他的讲解操作系统的书有什么区别？<BR>A: Intel在 OSWG的前言中提到，本书主要讲解Intel CPU为操作系统的各种底层硬件服务，例如任务切换，设备I/O，中断异常处理等，并不涉及高级的操作系统功能，例如任务的调度，文件的I/O等。换句话说，就是讲述硬件和OS是如何一起有机地协同工作完成一项功能。这也是CPU和OS的初学者最容易迷惑混淆的地方。|
|注3：Q: 手册中有时候提到第一代微处理器和第二代微处理器是什么？<BR>A: 第一代微处理器指的是Intel的第一代芯片4004，第二代微处理器指的是8080/8085微处理器。8086相当于第三代微处理器，但是是第一代x86架构的微处理器，后续有80186，但是未装配在PC机当中，80286/80386及其后续产品都是基于x86架构的著名的处理器。|




