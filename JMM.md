# 1. 基础

## 1.1 硬件抽象

### 1.1.1 CPU指令执行及其重排序

cpu在执行指令的过程中，为了提高执行速度，会遵循一定的规则，在不影响结果的前提下对指定进行重排序。
> [CPU重排序](https://blog.lovezhy.cc/2020/03/09/%E6%90%9E%E6%87%82%E5%86%85%E5%AD%98%E5%B1%8F%E9%9A%9C-CPU%E9%87%8D%E6%8E%92%E5%BA%8F/)
>
> [is-a-memory-barrier-an-instruction-that-the-cpu-executes-or-is-it-just-a-marker](https://stackoverflow.com/questions/42714599/is-a-memory-barrier-an-instruction-that-the-cpu-executes-or-is-it-just-a-marker/50300284)
>
> [does-an-x86-cpu-reorder-instructions](https://stackoverflow.com/questions/50307693/does-an-x86-cpu-reorder-instructions)

### 1.1.2 CPU的演进
cache，MESI，store-buffer, invalidate-queue, memoryfence
1. [Why Memory Barriers？中文翻译](http://www.wowotech.net/kernel_synchronization/Why-Memory-Barriers.html)

## 1.2 Memory Model 一致性模型

### 1.2.1 

> [多处理器编程中的一致性问题](https://zhuanlan.zhihu.com/p/48157076)
>
> [x86-TSO : 适用于x86体系架构并发编程的内存模型](https://www.cnblogs.com/lqlqlq/p/13693876.html)
### 1.2.1 线性一致性 Linearizability

### 1.2.2 顺序一致性 Sequential Consistency
* a. 代码序 === 内存序（代码a在代码b前，则a产生的内存效果在b产生内存效果前）
* b. 每一个load操作必定是读取到同一个内存地址的上一个最近的store操作内容

### 1.2.3 TSO
* a. 因为缓存有MESI协议保证一致性，所以缓存可以和主存合并抽象成共享存储
* b. 指令重排序只允许 **读提前**，store load可能会被重排序
* c. 内存操作：存在writer buffer（FIFO，写操作遵循FIFO），不存在InvalidatedQueue，写为异步，可能导致可见性问题，读可以store forwading
* d. 对比Sequential Consistency，只存在StoreLoad重排序，且读不一定是最新的
* e. 提供 lock ins 和 mfence，可以禁止重排序，以及flush write buffer

## 1.3 特性
三大基本特征：Atomicity, Ordering and Visibility
两大层面: Compiler and Hardware
### 1.3.1

