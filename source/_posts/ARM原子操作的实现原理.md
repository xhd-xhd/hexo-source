---
title: 从计数器到自旋锁：ARM 原子操作的实现原理
date: 2026-12-03 09:30:00
tags: [ARM, 原子操作, 并发, Cortex-M]
categories:
  - 嵌入式
author: xhd
---

<p style="font-size:1.4em;font-weight:600;line-height:1.6;margin-bottom:1.5em;">两个线程各加一百次，为什么结果可能不是两百？</p>

<!-- more -->

主要是前几天学习 linux 驱动开发的时候，用到了原子操作、自旋锁，于是好奇，但是正点原子的资料根本讲不清，或者大部分人都是在说怎么用 api，没人讲原理，好奇就搜到了一些视频，还问了 chatgpt，整理出了这篇博客。

其实这篇博客很浅，很多东西也没提到，不过算是解答了我的一些困惑，浅尝辄止的了解一下就够了。

## 一、先看一个"莫名其妙少加一次"的例子

```c
#include <pthread.h>
#include <stdio.h>

#define N 100              /* 每个线程加一百次 */

volatile int counter = 0;    /* volatile 只是别让编译器把这次访问优化掉 */

void *worker(void *arg)
{
    for (int i = 0; i < N; i++) {
        counter++;           /* 读-改-写 */
    }
    return NULL;
}

int main(void)
{
    pthread_t t1, t2;

    pthread_create(&t1, NULL, worker, NULL);
    pthread_create(&t2, NULL, worker, NULL);
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);

    printf("counter = %d，期望 %d\n", counter, 2 * N);
    return 0;
}
```

两个线程各加一百次，逻辑上结果就该是两百。编译跑一下（`gcc race.c -pthread`），你多半会看到类似：

```text
counter = 187，期望 200
```

数字每次都不一样，但**多半小于 200**。程序没崩溃、没报错，就是少加了。这是最典型的并发 bug：**结果错了，而且错得不明不白。**

而且 N 这么小的时候，很可能连着跑好几次，结果又恰好是对的 —— 这恰恰是这类 bug 最烦人的地方：**它不稳定复现**。把 N 调大一点、或者多跑几次，它迟早会露馅。

因为 `counter++` 在 CPU 那里不是一条指令，而是三步：

```text
LOAD    R0, [counter]     ; 读
ADD     R0, R0, #1        ; 算
STORE   [counter], R0     ; 写
```

把其中任意一次放大看，两个线程的交错就是这样：

| 步骤 | 任务 A | 任务 B | counter |
| --- | --- | --- | --- |
| 1 | LOAD，读到 0 | | 0 |
| 2 | | LOAD，读到 0 | 0 |
| 3 | ADD，得到 1 | | 0 |
| 4 | | ADD，得到 1 | 0 |
| 5 | STORE，写入 1 | | 1 |
| 6 | | STORE，写入 1 | 1 |

两边都"加了一次"，但最后是 1。B 读到的是 A 写入之前的旧值，A 的那次更新被覆盖掉了 —— 这就是**丢失更新**。

问题不在于加法，而在于：**"读-改-写"这三步不是一体的**。原子操作要解决的，就是让这三步要么全做完、要么全看不出中间状态。

---

## 二、ARM 的答案：LDREX / STREX

ARM 的 Cortex-M3/M4/M7 提供了一组指令：

| 指令 | 作用 |
| --- | --- |
| `LDREX` | 独占读取，读的同时"记一笔" |
| `STREX` | 尝试独占写入，写之前先问一句"这期间有人动过吗" |
| `CLREX` | 主动抹掉这一笔记录 |

用大白话说这套机制：

> 我先读一下 counter，并且在心里记一笔："我读的是这个地址"；
> 然后我慢慢算；
> 写回之前我问一句："从我开始读到现在，有人动过这块内存吗？"
> 没人动 → 写进去，成功；
> 有人动过 → 这次写的作废，从头再来。

用汇编写出来就是一个循环：

```asm
retry:
    LDREX   R1, [R0]        ; 读 counter，并建立独占标记
    ADD     R1, R1, #1      ; 计算新值
    STREX   R2, R1, [R0]    ; 尝试写回
    CMP     R2, #0
    BNE     retry           ; 返回值非 0 = 写失败，重来
```

`STREX` 的返回值很关键：

- `R2 == 0`：写入成功；
- `R2 != 0`：写入失败，**这次写根本没发生**，内存还是别人写的那个值。

所以这段代码不会"把旧值算出来的结果强行盖回去"，它只会不停地重读、重算、重试。

说到底，**两个线程对同一个变量的操作本来就是会交叉的** —— 而且往往就交叉在"我读完了、还没写回"的那一小段里。这组指令禁止不了别人插进来，但它能让我**发现这一次被打扰过**，于是这次作废、从头再来。一次不行就两次，两次不行就三次，直到某一次，从 `LDREX` 到 `STREX` 之间没有任何人插进来。

**那一次，这几个步骤是我一个人按顺序做完的，没有任何人有机会看到半成品，这一次才配叫'不可分割'的原子操作。**

> 所以我对原子操作最朴素的理解是：不是靠"锁住不让别人碰"，而是靠"发现被人碰过就重来"，用重试换原子性。

### 单核上也管用吗？

管用，而且这里有个很妙的点。

Cortex-M4 是单核，但任务执行到一半可能被中断打断。ISR 也把 counter 加了 1，然后返回。按 ARM 的规定，**异常进出会清掉本地独占标记**，所以任务回来执行 `STREX` 时必然失败，它重读一遍拿到新值，再算再写。

结果正确，**而且全程没有关过一次中断**。这就是在我们这种单核 MCU 上，`LDREX/STREX` 真正的价值：不用关中断，也不会丢更新。

> 顺带一句：`STREX` 失败不一定是因为有人跟你抢，也可能是中途进了异常、或者被 `CLREX` 抹掉了标记。所以"失败"只代表这次没写成，不代表发生了竞争。

---

## 三、从指令到 CAS

`LDREX/STREX` 能实现"加一"，但实际开发里更常见的是另一种需求：

> "如果这个值现在还是 A，就把它改成 B；如果不是，就什么都别做。"

这就是 **CAS（Compare And Swap，比较并交换）**。它有三个参数：地址、期望值、新值，返回成功或失败，整个过程是原子的。

用 `LDREX/STREX` 封装一个：

```c
#include <stdint.h>
#include <stdbool.h>
#include "cmsis_gcc.h"

/* 如果 *addr == expected，就把 *addr 改成 desired
 * 返回 true 表示改成功，false 表示当前值不是 expected
 */
bool cas(volatile uint32_t *addr, uint32_t expected, uint32_t desired)
{
    uint32_t old;
    uint32_t status;

    do {
        old = __LDREXW(addr);          /* 独占读 */

        if (old != expected) {
            __CLREX();                 /* 值不对，放弃这次独占 */
            return false;
        }

        status = __STREXW(desired, addr);  /* 条件写 */
    } while (status != 0);             /* 写失败就重来 */

    return true;
}
```

注意 `STREX` 失败时不能直接返回 `false`。因为失败可能只是"标记被清了"，目标值其实还是 `expected`，所以必须重新读、重新比、重新试，这才是 CAS 的语义。

CAS 好用在哪儿？它只有一个字的空间，却能表达"有条件地更新"，于是计数器、状态机、标志位、无锁队列、锁，全都能长在它上面。**这也是为什么说 CAS 是并发编程里最基础的那块砖。**

---

## 四、用 CAS 做一个自旋锁

有了 CAS，锁就很好写了。用一个变量表示锁：`0` 是空闲，`1` 是占用。

```c
#include <stdint.h>
#include "cmsis_gcc.h"

typedef struct {
    volatile uint32_t lock;
} spinlock_t;

static inline void spin_lock(spinlock_t *l)
{
    while (!cas(&l->lock, 0, 1)) {
        /* 抢不到就继续抢，直到抢到为止 */
    }
}

static inline void spin_unlock(spinlock_t *l)
{
    __DMB();              /* 临界区里的写入先落地，再放锁 */
    l->lock = 0;
}
```

用法：

```c
spinlock_t lock;

void task_a(void)
{
    spin_lock(&lock);
    counter++;            /* 临界区 */
    spin_unlock(&lock);
}
```

`cas(&lock, 0, 1)` 的意思是：**只有当锁是 0（没人占用）时，才把它原子地改成 1**。两个任务同时抢，硬件保证只有一个能成功，另一个拿到失败结果，继续转圈重试。

这里 `cas` 只保护"锁变量本身"，而 `spin_lock`/`spin_unlock` 之间保护的是**整段代码**——这就是原子操作和锁的区别：原子操作管一个变量，锁管一段逻辑。

### 一个必须知道的坑

在单核 MCU 上，这个锁如果被中断里的代码使用，会死锁：

> 任务 A 拿到锁 → 中断来了 → ISR 也想拿这把锁 → ISR 一直转圈 → 但能释放锁的任务 A 已经被中断冻住了 → 永远转下去。

所以单核上更常见的做法其实是**关中断**：

```c
__disable_irq();
counter++;
__enable_irq();
```

单核、只防中断时，关中断既简单又直接，`LDREX/STREX` 的优势是不影响其他中断的响应时间。**而"自旋"这件事，真正的用武之地是多核**：一个核在转圈时，另一个核正在跑，能真的把锁释放掉。

---

## 五、写在最后

上面这套东西，理解原理有一个明确的用处：**知道上层 API 的代价和边界**。

日常写业务代码，没必要手写 `LDREX/STREX`：

| 场景 | 该用的东西 |
| --- | --- |
| 裸机 / RTOS 里保护临界区 | 关中断、`taskENTER_CRITICAL()` |
| C 语言里做原子加减、标志位 | C11 `<stdatomic.h>` 或 GCC `__atomic_*` |
| Linux 驱动 | `atomic_t`、`spin_lock`、`mutex` |

这些 API 底下就是这篇文章讲的指令和循环，编译器会替你生成。知道它们是"重试出来的"、"一个字一个字保证的"，你才不会把 `volatile` 当原子用，也不会指望一个 `counter++` 在没有保护的情况下是对的。

再往远看一层：x86 用的是 `LOCK` 前缀，ARM 是 `LDREX/STREX` 循环，RISC-V 是 `LR/SC`，各家指令都不一样；但 C 标准、POSIX、Linux 这些规范把它们统一成了同一套接口，语义是定死的。所以跨平台写代码时，**我们真正该关心的是 API 的语义**——它是不是原子的、有没有内存序保证、失败时返回什么——而不是它在你手上这块芯片里到底编成了哪条指令。

> 一句话：**原子操作不是魔法，是 CPU 给了一条"能发现这次操作有没有被打扰"的指令，软件用重试把它变成了一次"不可分割"的修改。**

---

## 参考视频

- [从原子操作到 CPU 乱序执行：代码层面的锁，为什么锁不住 Bug](https://www.bilibili.com/video/BV1dFf7BpEgY/)
- [拒绝并发噩梦：硬件如何拯救多线程编程 —— 竞态条件 / 内存屏障 / 原子指令 / 现代硬件架构](https://www.bilibili.com/video/BV1XBQ3B2EPG/)

---

> 这篇是我理解 ARM 原子操作的一个整理，为了讲清楚主线，省略了不少细节（内存序、多核监视器、ABA 之类），不追求严谨，只求把"从指令到锁"这条路走通。
