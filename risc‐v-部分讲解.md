首先贴一下 RISC-V ISA 手册的链接: https://github.com/riscv/riscv-isa-manual

RISC-V 分为三种运行模式：machine、supervisor 和 user，内核启动时会先在 machine 做一些初始化工作，之后切换到 supervisor 模式下继续做其他初始化的工作，之后让用户程序在 user 模式下执行

目前在我看来，machine 模式下的寄存器都以 `m` 为前缀，如 `mstatus`，而 supervisor 模式下操作的寄存器这是以 `s` 开头