Welcome to the os-cpp wiki!

计划将写这个操作系统所学到的记录在这里，也算是讲解一下是怎么写的了

- 为什么使用 RISC-V
    - 因为我在之前通过 [MIT 6.1810](https://pdos.csail.mit.edu/6.828/) 对 xv6-riscv 有了一定的了解，所以决定使用 RISC-V 64 作为目标平台
- 编译工具链选择
    - 由于 Clang/LLVM 的模块化，本机安装的 Clang/LLVM 本身就有编译成 RISC-V 目标平台的可执行文件的能力，不需要像 xv6-riscv 那样还需要额外安装 riscv64-unknown-linux-gnu-gcc 等工具才能编译

## 项目结构

kernel 存放内核相关代码，mkfs 存放硬盘镜像文件构建的相关资源，ulibc++ 是一个小小小小小型 C++ 标准库，utils 是各种用户程序

- [内核讲解](https://github.com/suoyuan666/os-cpp/wiki/Kernel)
- [libc++ 讲解](https://github.com/suoyuan666/os-cpp/wiki/ulibcxx)