# Kernel

目前只有内核的初始化工作都没有完成

```cpp
#define UART0_BASE 0x10000000

__attribute__((aligned(16))) char stack0[4096];

extern "C" void start() {
  ...
}
```

这里 `extern "C"` 为了防止编译时使用 C++ 的符号修饰从而导致我的 start.s 的 `call start` 不起作用，我省略了函数内部的工作，这部分会在 RISC-V 的讲解部分中说到

```asm
.section .text
.global _start
_start:
    la sp, stack0
    li a0, 4096
    add sp, sp, a0
    call start
spin:
    j spin
```

start.s 没什么东西，初始化了一个栈空间（初始化 sp 寄存器）之后就正常调用 `start` 函数

链接时需要指定内核的入口是 `_start`，我通过链接脚本实现这一点（链接器本身有选项可以支持这一点）

```ld
OUTPUT_ARCH("riscv")
ENTRY(_start)

SECTIONS {
  . = 0x80000000;

  .text : {
    *(.text .text.*)
    . = ALIGN(0x1000);
  }

  .rodata : {
    . = ALIGN(16);
    *(.srodata .srodata.*) /* do not need to distinguish this from .rodata */
    . = ALIGN(16);
    *(.rodata .rodata.*)
  }

  .data : {
    . = ALIGN(16);
    *(.sdata .sdata.*) /* do not need to distinguish this from .data */
    . = ALIGN(16);
    *(.data .data.*)
  }

  .bss : {
    . = ALIGN(16);
    *(.sbss .sbss.*) /* do not need to distinguish this from .bss */
    . = ALIGN(16);
    *(.bss .bss.*)
  }

  PROVIDE(end = .);
}
```

## 初始化

`start` 执行后会跳转到 `main` 函数开始执行，并且此时 CPU 的运行模式也从 machine 到了 supervisor，开始做内核应该做的初始化工作了，也就是 `main` 函数的工作

```cpp
auto main() -> void {
  if (proc::cpuid() == 0) {
    console::init();
    fmt::print("\n");
    fmt::print_log(fmt::log_level::INFO, "console init successful\n");
    vm::kinit();
    vm::init();
    vm::inithart();
    fmt::print_log(fmt::log_level::INFO, "vm init successful\n");
    proc::init();
    fmt::print_log(fmt::log_level::INFO, "proc init successful\n");
    trap::init();
    trap::inithart();
    fmt::print_log(fmt::log_level::INFO, "trap init successful\n");
    plic::init();
    plic::inithart();
    fmt::print_log(fmt::log_level::INFO, "plic init successful\n");
    bio::init();
    fs::iinit();
    file::init();
    fmt::print_log(fmt::log_level::INFO, "file system init successful\n");
    virtio_disk::init();
    fmt::print_log(fmt::log_level::INFO, "disk init successful\n");
    proc::user_init();
    __sync_synchronize();
    started = true;
  } else {
    while (started == false);
    __sync_synchronize();
    fmt::print("hart {} starting\n", proc::cpuid());
    vm::inithart();
    trap::inithart();
    plic::inithart();
  }

  proc::scheduler();
}
```

在模块初始化之后就会调用 `proc::scheduler()`，这是进程调度器，由于在进程模块初始化的时候，就已经设定好了一个进程，所以调度器会直接开始执行该进程。