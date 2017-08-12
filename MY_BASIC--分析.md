 # 技术分析
站在巨人肩上才能看得更远，我放弃从头做起的打算，希望在 ___******Wang Renxin******___ 的肩上弄出我想要的东西。
 ## 我们的目标
我们的主要目标是为嵌入式系统提供一个灵活、高效的控制台”Console”,不是用Basic 语言进行复杂的任务处理。在资源有限的嵌入式系统如何取舍”Baisc” 的功能才是问题的关键。我们的目标如下：
1.	提供简单的交互是环境，可以执行嵌入式系统中预定义的指令。
2.	可以执行一段命令，类似”批命令”,
3.	足够小巧
 ##	My_basic 优秀的性能
Lambda 是个好东西，虽然在我的目标里还没找到它的用处，但是实在不忍心将它 “阉割”。
 ##	My_basic与我们的目标不匹配的特性
(待续)
 ##	改造初步技术路线
对我们的需求而言“My_basic” 过于强大和复杂，第一的任务就是“阉割”它的功能。为便于调试，对“My_basic”修改先在Visual Studio 开发环境下进行，待修改完成调试基本正常后再移植到嵌入式系统中。
 ##	“阉割”Collection，Class
辛辛苦苦做的作品被“阉割”一定不爽！请___******Wang Renxin******___ 原谅我！
首先取消的就是“Collection manipulation”,该功能用于处理复杂、大量的数据集合，是个好的功能，但是“舍得”必须“舍” 才能 “得”, 舍去繁杂得到简化。原著者Wang Renxin早已考虑到这个需求，只需在my_basic.h取消  MB_ENABLE_COLLECTION_LIB的定义即可。更改如下

```#ifndef MB_ENABLE_COLLECTION_LIB``` 

```#//	define MB_ENABLE_COLLECTION_LIB   //注释这一行就完成“阉割”Collection ``` 

```#endif /* MB_ENABLE_COLLECTION_LIB */```

基于同样理由我们要 “阉割”Class，方法依然简单，取消  MB_ENABLE_CLASS的定义即可。更改如下
```#ifndef MB_ENABLE_CLASS ``` 

``` # //define MB_ENABLE_CLASS //注释这一行就完成“阉割”Class ``` 

``` #endif /* MB_ENABLE_CLASS */``` 

 ## 阉割”Import another file 
嵌入式系统经常没有文件系统，并且简单应用也不太需要引入多个文件，因此决定阉割”Import another file”功能 


 
