Welcome to the os-cpp wiki!

> [!IMPORTANT]
>
> 文档目前被移动到 doc 文件夹内，wiki 界面不再维护

计划将写这个操作系统所学到的记录在这里，也算是讲解一下是怎么写的了

- 为什么使用 RISC-V
    - 因为我在之前通过 [MIT 6.1810](https://pdos.csail.mit.edu/6.828/) 对 xv6-riscv 有了一定的了解，所以决定使用 RISC-V 64 作为目标平台
- 编译工具链选择
    - 由于 Clang/LLVM 的模块化，本机安装的 Clang/LLVM 本身就有编译成 RISC-V 目标平台的可执行文件的能力，不需要像 xv6-riscv 那样还需要额外安装 riscv64-unknown-linux-gnu-gcc 等工具才能编译

## 项目结构

```txt
.
├── CMakeLists.txt
├── kernel/
├── LICENSE
├── Makefile
├── mkfs
│   ├── CMakeLists.txt
│   └── mkfs.cpp
├── README.md
├── ulibc
│   ├── arch/
│   ├── CMakeLists.txt
│   ├── crt/
│   ├── include/
│   ├── obj/
│   └── src/
├── ulibc++
│   ├── CMakeLists.txt
│   ├── include/
│   └── src/
└── utils/
```

其中，

- kernel
  - 存放内核部分的代码
- mkfs
  - 用于生成系统运行所需的硬盘镜像
- ulibc++
  - C++ 标准库部分，目前的实现没有什么进展
- ulibc
  - include 是 C 标准库中用于让用户程序 include 的头文件
  - src 是 C 标准库的具体实现
  - crt 是 C 程序运行时的实现
  - arch 是 C 标准库中和 CPU 架构相关的代码
  - obj 存放了 C 标准库实现时使用的一些数据结构等代码
- utils
  - 存放了用户程序的实现，包括 init 程序