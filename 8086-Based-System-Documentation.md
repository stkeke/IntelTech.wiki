|Title |	Order#	|Page	|Publish	|Description|
|------|---------------|-------------|-------------|-------------|
|[The 8086 Family User's Manual](https://github.com/stkeke/IntelTech/wiki/8086-Based-System-Documentation#the-8086-family-users-manual)	|9800722	|748	|1979 Oct.	| |
|**[iAPX 86,88 User’s Manual](https://github.com/stkeke/IntelTech/wiki/8086-Based-System-Documentation/_edit#iapx-8688-users-manual)**	|210201-001	|803	|1981 Aug.	|注1|
|iAPX 88 Book	|210200	|348	|1981 July	| |
|iAPX 88 Book (with an introduction to the iAPX 188)|	210200-002	|354	|1983	| |
|iAPX 86/88, 186/188 User's Manual: Programmer's Reference	|210911-001	|550  	|1983 May	||
|iAPX 86/88, 186/188 User’s Manual: Hardware Reference	|210912-001	|353	|1985	||
|**[8086/8088 User's Manual Programmer's and Hardware](https://github.com/stkeke/IntelTech/wiki/8086-Based-System-Documentation/_edit#80868088-users-manual-programmers-and-hardware-reference)** 	|240487-001	|N/A	|1989	|注2|

注1： 与Order#: 9800722手册一样，最后多了一个补充章节，详细介绍了iPAX86/20和iAPX88/20的数字协处理器的架构，指令集以及编程工具和示例。  
注2：无电子版本，亚马逊美国有二手版本。

**要完整学习基于8086/8088 CPU的微型计算机相关的软硬件知识，至少需要完整阅读Order#: 240487-001和参考Order#: 210201-001中相关的组件。另外8088只是8086的降级版，从学习的角度可以忽略；80186/80188 CPU从未出现在PC机中，有所了解即可，学完8086之后，跳至80286，学习曲线也不会太陡峭。**

***

# The 8086 Family User’s Manual
Order#: 9800722 Page: 748 Publish: 1979 October  
![9800722cover](https://user-images.githubusercontent.com/6504403/47648836-3684be00-dbb6-11e8-97f8-3d6f1db05758.png)

这是最早的一本关于8086家族芯片的用户手册。既然是家族手册，说明该手册中不仅仅介绍8086/8088 CPU，还包括相关部件的说明。 该手册可以用于组建基于8086/8088的微型计算机。该手册包括4个主要章节和2个附录。

正文章节中，第一章主要介绍了8086家族的成员，包括8086/8088微处理器，中断控制器和总线接口组件等。随后的章节详细介绍了每一个具体的组件。第二章其实就是8086/8088 PRM以及ISR和程序开发工具ASM-86，LINK-86，CONV-86等的介绍和示例。第三章详细描述了8089 I/O处理器的的PRM，包括对8089架构，寻址模式，指令集以及对程序开发工具ASM-89的介绍和示例。第四章是8086/8088的HRM和8089的HRM。

两个附录中，附录A是相关Application Notes，包括8086系统设计，8086上多任务的支持，8089系统的调试策略与考量，8289总线总裁器与8086/8088/8090组成多处理系统的设计，8259A中断控制器的使用方法等。附录B是8086家族的设备规范，即Data Sheet。 
 
**8086 Component Family**

|Microprocessor|Description|
|-|-|
|8086 CPU|8/16 bit general-purpose microprocessor; 16-bit external data path|
|8088 CPU|8/16 bit general-purpose microprocessor; 8-bit external data path|
|8089 Input/Output (IOP) | 8/16 bit microprocessor optimized for high-speed I/O operation; 8-bit and 16-bit external data paths|

|Support Component|Function|
|-|-|
|8259A Programmable Interrupt Controller(PIC)|Identifies highest-priority interrupt request|
|8282 Octal Latch & 8283 Octal latch (Inverting)|Demultiplexes and increases drive of address bus|
|8286 Octal Bus Transceiver & 8287 Octal Bus Transceiver (Inverting)|Increases drive on data bus|
|8284 Clock Generator and Driver | Provides time base |
|8288 Bus Controller|Generate bus command signals|
|8289 Bus Arbiter|Controls access of microprocessors to multi-master system bus|

***
# iAPX 86,88 User's Manual
Order#: 210201-001 Page: 803 Publish: 1981 August  
![210201-001](https://user-images.githubusercontent.com/6504403/47715232-19192800-dc7a-11e8-9515-fa8537fb4e34.png)  
这本用户手册与Order#: 9800722手册一样，只是最后多了一个补充章节，详细介绍了iPAX86/20和iAPX88/20的数字协处理器的架构，指令集以及编程工具和示例。可以看作是9800722的升级版本。

***
# 8086/8088 User's Manual Programmer's and Hardware Reference

Order#：240487-001 Page: N/A Publish: 1989  
Language: English  
ISBN-10: 1555120814  
ISBN-13: 978-1555120818  

![240487-001](https://user-images.githubusercontent.com/6504403/47715317-69908580-dc7a-11e8-86ef-22b19db8963c.png)  

本书是纯8086/8088的PRM和HRM。还附赠了8087 NPX的PRM和HRM。这本书出版于8086诞生后的第十年，估计是最后一版了。  
没有找到相应的电子书。亚马逊美国有卖二手的。  
https://www.amazon.com/Manual-Programmers-Hardware-Reference-240487-001/dp/1555120814/ref=sr_1_6?s=books&ie=UTF8&qid=1540635591&sr=1-6 
