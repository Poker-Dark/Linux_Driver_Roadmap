一.什么是Makefile? 
Makefile是用来管理项目编译过程的文件，解决只重编该重编的内容，它告诉make工具: 
-哪些文件需要编译
-文件之间有什么依赖关系
-使用什么命令来编译文件
-什么情况下需要重新编译
-如何清理编译生成的文件
二.Makefile基本结构
Makefile基本结构为“规则"
目标:依赖文件
  命令
注意：命令前要用Tab而不是空格
如何判断是否需要重新编译呢?
即通过增量编译机制，根据文件的存在情况和修改时间来判断目标是否要重新更新
ex:
main:main.c
  gcc -g -wall main.c -o main
第一次make：生成目标
第二次make:依赖没有发生变化，不重新编译
第三次修改main.c，执行make，重新编译
三.clean清理文件
在编译过程中会产生很多中间文件和可执行文件
clean:
  rm -f main main.o
四.Makefile变量
1.常见变量
CC = gcc 表示使用的编译器
CFLAGS = -g -wall 表示C语言编译参数
TARGET = calculator 表示目标即最终生成的程序名称
SRCS = main.c 表示依赖文件(源文件)
OBJS = main.o 所有目标文件(输出文件)
2.怎么使用变量
$(  ) 来使用
3.常见编译参数
-g 添加GDB调试信息
-wall 开启常见警告
-c 只编译，不进行链接
-o 指定输出文件名称
