 1. .net框架具有两个主要组件CLR（公共语言进行时）和FCL(框架类库)\
2.编译过程：C#编译器→MSIL代码（中间语言代码）→CLR(及时编译器JIT→平台专用语言→代码执行)\
3.使用泛型：system.collections.generic\
  对文件的基本操作：system.io\
  对网络协议进程编程：system.net\
  对数据库的访问:system.data\
  对基本图形的操作:system.drawing\
4.C#编程有两次编译：将C#语言通过C#编译器编译成MSIL中间代码/将MSIL中间代码通过及时编译器JIT编译成CPU可以解析执行的代码\
5.命名法：骆驼命名法：第一个单词的首字母小写：变量
         帕斯卡命名法：每一个单词的搜字母大写：类和方法