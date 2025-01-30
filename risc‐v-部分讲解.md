首先贴一下 RISC-V ISA 手册的链接: https://github.com/riscv/riscv-isa-manual

RISC-V 分为三种运行模式：machine、supervisor 和 user，内核启动时会先在 machine 做一些初始化工作，之后切换到 supervisor 模式下继续做其他初始化的工作，之后让用户程序在 user 模式下执行

目前在我看来，machine 模式下的寄存器都以 `m` 为前缀，如 `mstatus`，而 supervisor 模式下操作的寄存器这是以 `s` 开头

## 模式切换

RISC-V 三种运行模式的切换是通过 `mret`/`sret` 完成的，它们会分别读取 `mstatus` 和 `sstatus` 寄存器的值来切换模式，并且会把 `pc` 指针指向 `mepc` 和 `sepc` 的值。

在 `start()` 函数中

```cpp
extern "C" void start() {
  auto mstatus = r_mstatus();
  mstatus &= ~MSTATUS_MPP_MASK;
  mstatus |= MSTATUS_MPP_S;

  w_mstatus(mstatus);

  w_mepc((uint64_t)main);

  w_satp(0);
  
  w_medeleg(0xffff);
  w_mideleg(0xffff);
  w_sie(r_sie() | SIE_SEIE | SIE_STIE | SIE_SSIE);

  w_pmpaddr0(0x3fffffffffffffULL);
  w_pmpcfg0(0xf);

  asm volatile("mret");
}
```

其中的 `w_mepc((uint64_t)main);` 就是将 `main()` 函数的地址赋给 `mepc` 寄存器，并且在函数开始就通过 `w_mstatus()` 将 `mstatus` 寄存器的值写成了 supervisor 模式对应的值，这样在函数结尾调用 `mret` 的时候，就会将模式切换到 supervisor 貌似，并且将 `pc` 也指向了 `main`