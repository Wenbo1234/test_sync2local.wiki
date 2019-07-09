如何向linux kernel的中断子系统注册中断处理函数？
一/中断线程化
二/和中断相关的linux 实时性分析以及中断线程化的背景介绍

和中断相关的linux实时性分析及中断线程化的背景介绍
1.非抢占式linux内核的实时性
2.抢占式linux内核的实时性
实时性更关注的是：无论在任何的负载情况下，任务响应时间是确定的。因此，更需要
关注的是worst-case的任务响应时间。
1）为了同步，内核总有些代码需要持有自旋锁资源，或者显示的调用preempt_disable来
禁止抢占。
2）中断上下文（并非只是中断handler，还包括softirq，timer，tasklet）总是可以抢占进程上下文。


3.进一步提高linux内核的实时性
有一款RTOS中，中断handler非常简单，就是发送一个inter-task message到该
driver thread，对于任何一个驱动都是如此处理。这样，每个中断上下文都变得非常
简短，而且每一个中断都是一致的。在这样的设计中，外设中断的处理线程化了。然后系统设计师要仔细为每个系统中的task分配优先级，确保整个系统的实时性。

在linux kernel中，一个外设的中断处理被分为top half 和 bottom half。
top half进行最关键和基本处理，而比较耗时间的操作被放到bottom half（softirq/tasklet）
中延迟执行。虽然bottom half被延迟执行，但始终都是先于进程执行的。

request_threaded_irq
parameters
irq
handler 
thread_fn
irqflags
devname 
dev_id

2.注册irqaction
1）nested IRQ的处理代码
2）forced irq threading处理

二 为何有softirq和tasklet
1.为何有top half和bottom half

mask and ack interrupt controller
-》ack NIC  ---》 copy FIFO to ram 
-》handle data in the ram
--》unmask interrupt controller






