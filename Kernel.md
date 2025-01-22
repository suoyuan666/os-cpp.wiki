# Kernel

目前只有内核还有点东西（有一个输出形式的测试）

```cpp
#define UART0_BASE 0x10000000

__attribute__((aligned(16))) char stack0[4096];

extern "C" void main() {
  char str[24] = "test for start kernel\n";
  for (const auto& val : str) {
    *(volatile char*)UART0_BASE = val;
  }
  while (true) {
  };
}
```

这里 `extern "C"` 为了防止编译时使用 C++ 的符号修饰从而导致我的 start.s 的 `call main` 不起作用

```asm
.section .text
.global _start
_start:
    la sp, stack0
    li a0, 4096
    add sp, sp, a0
    call main
spin:
    j spin
```

start.s 没什么东西，初始化了一个栈空间（初始化 sp 寄存器）之后就正常调用 main 函数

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