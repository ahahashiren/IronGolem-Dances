这个程序是基于C语言的一个动画。

# 效果

该程序将重复输出。

<img width="512" height="550" alt="图片" src="https://github.com/user-attachments/assets/6cf655ee-d20b-4719-bb06-3b10bf900869" />

在0.8秒后输出。

<img width="512" height="550" alt="图片" src="https://github.com/user-attachments/assets/9465be09-54a5-4d84-af67-8e5a62c335ae" />

# 编译

*由于该程序无CMake文件，因此无需使用CMake。*

*如果未下载C/C++的编译器，请下载一个编译器，建议选择LLVMd的Clang编译器*

*下载请参见https://releases.llvm.org/*

## 编译命令

在 Windows 系统，Clang编译器，使用该代码编译：

``` PowerShell
clang --std=c23 -g main.c -o main.exe
```

在 Linux 上，Clang编译器，使用该代码编译：

``` Shell
clang --std=c23 -g main.c -o main
```
