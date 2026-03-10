# Linux 2.6.39-rc7 内核模块接口与 API 文档

**版本:** 1.0
**日期:** 2026-03-10

---

## 一、内核模块开发基础

### 1.1 模块基本结构

```c
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/init.h>

/* 模块元信息 */
MODULE_LICENSE("GPL");
MODULE_AUTHOR("Your Name");
MODULE_DESCRIPTION("A simple kernel module");
MODULE_VERSION("1.0");

/* 模块参数 */
static int param_value = 100;
module_param(param_value, int, 0644);
MODULE_PARM_DESC(param_value, "A sample parameter");

/* 模块初始化函数 */
static int __init my_module_init(void)
{
    printk(KERN_INFO "Module loaded\n");
    return 0;
}

/* 模块退出函数 */
static void __exit my_module_exit(void)
{
    printk(KERN_INFO "Module unloaded\n");
}

/* 注册模块入口和出口 */
module_init(my_module_init);
module_exit(my_module_exit);
```

### 1.2 模块编译 (Makefile)

```makefile
obj-m := my_module.o

KERNEL_DIR := /lib/modules/$(shell uname -r)/build
PWD := $(shell pwd)

all:
	make -C $(KERNEL_DIR) M=$(PWD) modules

clean:
	make -C $(KERNEL_DIR) M=$(PWD) clean

install:
	cp my_module.ko /lib/modules/$(shell uname -r)/kernel/drivers/
	depmod -a
```

---

## 二、内存管理 API

### 2.1 内核内存分配

```c
/* ========== kmalloc/kfree (连续物理内存) ========== */
#include <linux/slab.h>

/* 分配内存 (原子上下文不能睡眠) */
void *kmalloc(size_t size, gfp_t flags);
void kfree(const void *objp);

/* GFP 标志 */
GFP_KERNEL      /* 可睡眠，普通上下文 */
GFP_ATOMIC      /* 不可睡眠，中断上下文 */
GFP_DMA         /* DMA 区域内存 */
GFP_NOIO        /* 不触发 I/O */
GFP_NOFS        /* 不触发文件系统操作 */

/* 示例 */
void *buf = kmalloc(1024, GFP_KERNEL);
if (!buf)
    return -ENOMEM;
/* ... 使用 buf ... */
kfree(buf);


/* ========== kzalloc (清零内存) ========== */
#include <linux/slab.h>

void *kzalloc(size_t size, gfp_t flags);  /* 分配并清零 */
void *kmem_cache_alloc(struct kmem_cache *s, gfp_t flags);


/* ========== vmalloc/vfree (虚拟连续内存) ========== */
#include <linux/vmalloc.h>

void *vmalloc(unsigned long size);
void *vzalloc(unsigned long size);        /* 分配并清零 */
void vfree(const void *addr);

/* 适用场景: 大块内存，不要求物理连续 */


/* ========== 页面分配 (底层接口) ========== */
#include <linux/gfp.h>
#include <linux/mm.h>

struct page *alloc_pages(gfp_t gfp_mask, unsigned int order);
struct page *alloc_page(gfp_t gfp_mask);  /* order=0 */
void free_pages(unsigned long addr, unsigned int order);
void free_page(unsigned long addr);

/* order: 2^order 个页面 (order=0 → 1 页，order=1 → 2 页) */
```

### 2.2 内存池

```c
#include <linux/mempool.h>

/* 创建内存池 */
mempool_t *mempool_create(int min_nr, mempool_alloc_t *alloc_fn,
                          mempool_free_t *free_fn, void *pool_data);

/* 分配/释放 (保证至少 min_nr 个元素可用) */
void *mempool_alloc(mempool_t *pool, gfp_t gfp_mask);
void mempool_free(void *element, mempool_t *pool);

/* 销毁内存池 */
void mempool_destroy(mempool_t *pool);
```

### 2.3 内存描述符操作

```c
#include <linux/mm.h>

/* 获取/释放 mm_struct */
struct mm_struct *get_task_mm(struct task_struct *task);
void mmput(struct mm_struct *mm);
void mmdrop(struct mm_struct *mm);

/* VMA 操作 */
struct vm_area_struct *find_vma(struct mm_struct *mm, unsigned long addr);
struct vm_area_struct *find_vma_prev(struct mm_struct *mm, unsigned long addr,
                                     struct vm_area_struct **pprev);

/* 内存区域映射 */
int remap_pfn_range(struct vm_area_struct *vma, unsigned long addr,
                    unsigned long pfn, unsigned long size, pgprot_t prot);
```

---

## 三、进程与线程 API

### 3.1 进程创建

```c
#include <linux/sched.h>
#include <linux/kthread.h>

/* 创建内核线程 */
struct task_struct *kthread_run(int (*threadfn)(void *data),
                                void *data,
                                const char namefmt[], ...);

/* 创建并启动 */
struct task_struct *kthread_create(int (*threadfn)(void *data),
                                   void *data,
                                   const char namefmt[], ...);
int wake_up_process(struct task_struct *p);

/* 停止内核线程 */
int kthread_should_stop(void);
void kthread_stop(struct task_struct *k);

/* 示例 */
static int my_thread(void *data)
{
    while (!kthread_should_stop()) {
        /* 工作 */
        set_current_state(TASK_INTERRUPTIBLE);
        schedule_timeout(HZ);  /* 睡眠 1 秒 */
    }
    return 0;
}

/* 启动 */
struct task_struct *task = kthread_run(my_thread, NULL, "my_thread");
```

### 3.2 进程信息查询

```c
#include <linux/sched.h>

/* 当前进程 */
current  /* macro, 指向当前 task_struct */

/* 进程信息 */
current->pid;           /* 进程 ID */
current->tgid;          /* 线程组 ID */
current->comm;          /* 进程名 */
current->state;         /* 进程状态 */
current->mm;            /* 内存描述符 */
current->files;         /* 打开文件表 */

/* 进程状态 */
TASK_RUNNING           /* 运行/就绪 */
TASK_INTERRUPTIBLE     /* 可中断睡眠 */
TASK_UNINTERRUPTIBLE   /* 不可中断睡眠 */
TASK_STOPPED           /* 已停止 */
TASK_ZOMBIE            /* 僵尸 */
TASK_DEAD              /* 终止 */

/* 信号处理 */
send_sig_info(int sig, struct siginfo *info, struct task_struct *t);
```

### 3.3 等待队列

```c
#include <linux/wait.h>

/* 定义等待队列 */
DECLARE_WAIT_QUEUE_HEAD(wait_queue);
wait_queue_head_t my_wait;
init_waitqueue_head(&my_wait);

/* 等待事件 */
wait_event(queue, condition);           /* 不可中断 */
wait_event_interruptible(queue, condition);  /* 可中断 */
wait_event_timeout(queue, condition, timeout);

/* 唤醒 */
wake_up(struct wait_queue_head *q);
wake_up_interruptible(struct wait_queue_head *q);

/* 示例 */
static wait_queue_head_t wq;
static int data_ready = 0;

/* 等待 */
wait_event_interruptible(wq, data_ready != 0);

/* 唤醒 */
data_ready = 1;
wake_up_interruptible(&wq);
```

---

## 四、同步机制 API

### 4.1 自旋锁 (Spinlock)

```c
#include <linux/spinlock.h>

/* 定义和初始化 */
DEFINE_SPINLOCK(my_lock);
spinlock_t my_lock;
spin_lock_init(&my_lock);

/* 加锁/解锁 */
void spin_lock(spinlock_t *lock);
void spin_unlock(spinlock_t *lock);

/* 中断安全版本 */
unsigned long flags;
spin_lock_irqsave(&my_lock, flags);
/* 临界区 */
spin_unlock_irqrestore(&my_lock, flags);

/* 禁用中断 */
spin_lock_irq(&my_lock);
spin_unlock_irq(&my_lock);

/* 注意: 自旋锁内不能睡眠 */
```

### 4.2 互斥锁 (Mutex)

```c
#include <linux/mutex.h>

/* 定义和初始化 */
DEFINE_MUTEX(my_mutex);
struct mutex my_mutex;
mutex_init(&my_mutex);

/* 加锁/解锁 */
void mutex_lock(struct mutex *lock);
int mutex_lock_interruptible(struct mutex *lock);
void mutex_unlock(struct mutex *lock);

/* 尝试加锁 */
int mutex_trylock(struct mutex *lock);

/* 注意: mutex 可以睡眠，不能在中断中使用 */
```

### 4.3 信号量 (Semaphore)

```c
#include <linux/semaphore.h>

/* 定义和初始化 */
DECLARE_SEMAPHORE(my_sem);  /* 初始值为 1 */
struct semaphore my_sem;
sema_init(&my_sem, int value);

/* P/V 操作 */
void down(struct semaphore *sem);
int down_interruptible(struct semaphore *sem);
int down_trylock(struct semaphore *sem);
void up(struct semaphore *sem);

/* 读写信号量 */
DECLARE_RWSEM(my_rwsem);
void down_read(struct rw_semaphore *sem);
void down_write(struct rw_semaphore *sem);
void up_read(struct rw_semaphore *sem);
void up_write(struct rw_semaphore *sem);
```

### 4.4 完成量 (Completion)

```c
#include <linux/completion.h>

/* 定义和初始化 */
DECLARE_COMPLETION(my_comp);
struct completion my_comp;
init_completion(&my_comp);

/* 等待完成 */
void wait_for_completion(struct completion *c);
unsigned long wait_for_completion_timeout(struct completion *c,
                                          unsigned long timeout);

/* 完成通知 */
void complete(struct completion *c);
void complete_all(struct completion *c);
```

---

## 五、时间管理 API

### 5.1 时间获取

```c
#include <linux/jiffies.h>
#include <linux/ktime.h>

/* Jiffies (系统启动以来的滴答数) */
extern unsigned long volatile jiffies;

/* 时间转换 */
#define HZ  /* 每秒滴答数，通常 100/250/1000 */
#define msecs_to_jiffies(m)
#define jiffies_to_msecs(j)

/* 获取当前时间 */
struct timespec current_kernel_time(void);
void getnstimeofday(struct timespec *tv);

/* 纳秒级时间 */
ktime_t ktime_get(void);
s64 ktime_to_ns(ktime_t kt);
```

### 5.2 延时函数

```c
#include <linux/delay.h>

/* 忙等待 (精确，不释放 CPU) */
void udelay(unsigned long usecs);
void ndelay(unsigned long nsecs);

/* 休眠等待 (释放 CPU) */
void mdelay(unsigned long msecs);
void msleep(unsigned int msecs);
unsigned long msleep_interruptible(unsigned int msecs);

/* 相对延时 */
set_current_state(TASK_INTERRUPTIBLE);
schedule_timeout(HZ);  /* 睡眠 1 秒 */

/* 绝对延时 */
unsigned long timeout = jiffies + HZ * 5;  /* 5 秒后 */
while (time_before(jiffies, timeout)) {
    /* 等待 */
}
```

### 5.3 定时器

```c
#include <linux/timer.h>

/* 定义定时器 */
struct timer_list my_timer;

/* 初始化并设置 */
void setup_timer(struct timer_list *timer,
                 void (*function)(unsigned long),
                 unsigned long data);

/* 添加/修改定时器 */
int mod_timer(struct timer_list *timer, unsigned long expires);
int del_timer(struct timer_list *timer);
int del_timer_sync(struct timer_list *timer);  /* 同步删除 */

/* 示例 */
static void timer_handler(unsigned long data)
{
    /* 定时器回调 */
    pr_info("Timer expired\n");
}

struct timer_list my_timer;
setup_timer(&my_timer, timer_handler, 0);
mod_timer(&my_timer, jiffies + HZ);  /* 1 秒后触发 */
```

### 5.4 高精度定时器 (hrtimer)

```c
#include <linux/hrtimer.h>

/* 定义 */
struct hrtimer my_hrtimer;

/* 初始化 */
hrtimer_init(&my_hrtimer, clock_id, mode);
/* clock_id: CLOCK_MONOTONIC, CLOCK_REALTIME, etc. */
/* mode: HRTIMER_MODE_ABS, HRTIMER_MODE_REL */

/* 设置回调 */
my_hrtimer.function = my_hrtimer_func;

/* 启动 */
enum hrtimer_restart my_hrtimer_func(struct hrtimer *timer)
{
    /* 回调函数 */
    return HRTIMER_NORESTART;  /* 或 HRTIMER_RESTART */
}

ktime_t kt = ktime_set(0, 1000000);  /* 1ms */
hrtimer_start(&my_hrtimer, kt, HRTIMER_MODE_REL);

/* 取消 */
hrtimer_cancel(&my_hrtimer);
```

---

## 六、中断处理 API

### 6.1 申请/释放中断

```c
#include <linux/interrupt.h>

/* 申请中断 */
int request_irq(unsigned int irq,
                irq_handler_t handler,
                unsigned long flags,
                const char *name,
                void *dev_id);

/* 中断处理函数原型 */
irqreturn_t (*irq_handler_t)(int irq, void *dev_id);
/* 返回值: IRQ_NONE, IRQ_HANDLED, IRQ_WAKE_THREAD */

/* 标志位 */
IRQF_SHARED         /* 共享中断 */
IRQF_TRIGGER_RISING /* 上升沿触发 */
IRQF_TRIGGER_FALLING/* 下降沿触发 */
IRQF_TRIGGER_HIGH   /* 高电平触发 */

/* 示例 */
static irqreturn_t my_isr(int irq, void *dev_id)
{
    /* 中断处理 */
    return IRQ_HANDLED;
}

request_irq(IRQ_LINE, my_isr, IRQF_SHARED, "my_device", dev_id);

/* 释放中断 */
void free_irq(unsigned int irq, void *dev_id);
```

### 6.2 中断禁用/启用

```c
/* 本地 CPU 中断控制 */
local_irq_disable();
local_irq_enable();

/* 保存状态 */
unsigned long flags;
local_irq_save(flags);
/* 临界区 */
local_irq_restore(flags);

/* 带自旋锁 */
spin_lock_irq(&lock);
spin_unlock_irq(&lock);

spin_lock_irqsave(&lock, flags);
spin_unlock_irqrestore(&lock, flags);
```

### 6.3 软中断与 Tasklet

```c
#include <linux/interrupt.h>

/* Tasklet (轻量级软中断) */
DECLARE_TASKLET(my_tasklet, tasklet_func, data);

void tasklet_func(unsigned long data);

/* 调度执行 */
tasklet_schedule(&my_tasklet);
tasklet_hi_schedule(&my_tasklet);  /* 高优先级 */

/* 禁用/启用 */
tasklet_disable(&my_tasklet);
tasklet_enable(&my_tasklet);

/* 同步等待 */
tasklet_kill(&my_tasklet);
```

### 6.4 工作队列

```c
#include <linux/workqueue.h>

/* 定义工作 */
DECLARE_WORK(my_work, work_handler);
struct work_struct my_work;

/* 初始化 */
INIT_WORK(&my_work, work_handler);

/* 工作处理函数 */
void work_handler(struct work_struct *work);

/* 调度执行 */
schedule_work(&my_work);
schedule_work_on(cpu, &my_work);

/* 延迟工作 */
DECLARE_DELAYED_WORK(my_dwork, work_handler);
schedule_delayed_work(&my_dwork, HZ);  /* 1 秒后 */

/* 取消 */
cancel_work_sync(&my_work);
cancel_delayed_work_sync(&my_dwork);

/* 自定义工作队列 */
struct workqueue_struct *my_wq;
my_wq = create_singlethread_workqueue("my_wq");
queue_work(my_wq, &my_work);
destroy_workqueue(my_wq);
```

---

## 七、设备驱动 API

### 7.1 字符设备

```c
#include <linux/cdev.h>
#include <linux/fs.h>

/* 设备号 */
dev_t devno;
alloc_chrdev_region(&devno, first, count, name);  /* 动态分配 */
register_chrdev_region(devno, count, name);       /* 静态分配 */

/* 字符设备结构 */
struct cdev my_cdev;
cdev_init(&my_cdev, &fops);
cdev_add(&my_cdev, devno, count);

/* 文件操作 */
struct file_operations fops = {
    .owner = THIS_MODULE,
    .open = my_open,
    .release = my_release,
    .read = my_read,
    .write = my_write,
    .unlocked_ioctl = my_ioctl,
    .mmap = my_mmap,
};

/* 注销 */
cdev_del(&my_cdev);
unregister_chrdev_region(devno, count);
```

### 7.2 设备类创建

```c
#include <linux/device.h>

/* 创建设备类 */
struct class *my_class;
my_class = class_create(THIS_MODULE, "my_class");

/* 创建设备 */
device_create(my_class, NULL, devno, NULL, "my_device%d", 0);

/* 销毁 */
device_destroy(my_class, devno);
class_destroy(my_class);
```

### 7.3 平台设备驱动

```c
#include <linux/platform_device.h>

/* 平台设备 */
static struct platform_device my_pdev = {
    .name = "my_device",
    .id = -1,
    .resource = my_resources,
    .num_resources = ARRAY_SIZE(my_resources),
};

/* 平台驱动 */
static int my_probe(struct platform_device *pdev)
{
    /* 探测设备 */
    return 0;
}

static int my_remove(struct platform_device *pdev)
{
    /* 移除设备 */
    return 0;
}

static struct platform_driver my_driver = {
    .probe = my_probe,
    .remove = my_remove,
    .driver = {
        .name = "my_device",
        .owner = THIS_MODULE,
    },
};

/* 注册 */
platform_driver_register(&my_driver);
platform_driver_unregister(&my_driver);
```

### 7.4 设备树 (Device Tree)

```c
#include <linux/of.h>
#include <linux/of_platform.h>

/* 匹配表 */
static const struct of_device_id my_of_match[] = {
    { .compatible = "vendor,device-name" },
    { }
};
MODULE_DEVICE_TABLE(of, my_of_match);

/* 获取资源 */
struct device_node *np = pdev->dev.of_node;
int irq = irq_of_parse_and_map(np, 0);
const char *label = of_get_property(np, "label", NULL);

/* 解析属性 */
u32 value;
of_property_read_u32(np, "property-name", &value);
```

---

## 八、I/O 内存与 DMA API

### 8.1 I/O 内存映射

```c
#include <linux/io.h>
#include <linux/ioport.h>

/* 请求 I/O 内存区域 */
request_mem_region(start, len, name);

/* 映射到内核空间 */
void __iomem *ioremap(resource_size_t offset, unsigned long size);
void __iomem *ioremap_nocache(resource_size_t offset, unsigned long size);

/* I/O 内存访问 */
u8 readb(const void __iomem *addr);
u16 readw(const void __iomem *addr);
u32 readl(const void __iomem *addr);
u64 readq(const void __iomem *addr);

void writeb(u8 value, void __iomem *addr);
void writew(u16 value, void __iomem *addr);
void writel(u32 value, void __iomem *addr);
void writeq(u64 value, void __iomem *addr);

/* 解除映射 */
iounmap(void __iomem *addr);

/* 释放区域 */
release_mem_region(start, len);
```

### 8.2 DMA 映射

```c
#include <linux/dma-mapping.h>

/* 一致性 DMA 分配 */
void *dma_alloc_coherent(struct device *dev, size_t size,
                         dma_addr_t *dma_handle, gfp_t flag);
void dma_free_coherent(struct device *dev, size_t size,
                       void *vaddr, dma_addr_t dma_handle);

/* 流式 DMA 映射 */
dma_addr_t dma_map_single(struct device *dev, void *cpu_addr,
                          size_t size, enum dma_data_direction dir);
void dma_unmap_single(struct device *dev, dma_addr_t dma_addr,
                      size_t size, enum dma_data_direction dir);

/* DMA 方向 */
DMA_TO_DEVICE     /* CPU → 设备 */
DMA_FROM_DEVICE   /* 设备 → CPU */
DMA_BIDIRECTIONAL /* 双向 */
```

---

## 九、日志与调试 API

### 9.1 打印日志

```c
#include <linux/kernel.h>

/* 打印级别 */
KERN_EMERG    /* 紧急 */
KERN_ALERT    /* 需要立即行动 */
KERN_CRIT     /* 严重 */
KERN_ERR      /* 错误 */
KERN_WARNING  /* 警告 */
KERN_NOTICE   /* 正常但重要 */
KERN_INFO     /* 信息 */
KERN_DEBUG    /* 调试 */

/* 使用 */
printk(KERN_INFO "Info message\n");
pr_info("Info message\n");
pr_err("Error message\n");
pr_warn("Warning message\n");
pr_debug("Debug message\n");  /* 需要定义 DEBUG 宏 */

/* 动态调试 */
pr_err("%s: error %d\n", __func__, ret);
dev_err(dev, "Device error\n");
```

### 9.2 BUG 与 WARN

```c
#include <linux/bug.h>

BUG();              /* 致命错误，内核崩溃 */
BUG_ON(condition);  /* 条件为真时崩溃 */

WARN(condition, fmt, ...);           /* 警告 */
WARN_ON(condition);                  /* 条件为真时警告 */
WARN_ON_ONCE(condition);             /* 只警告一次 */

dump_stack();       /* 打印当前栈 */
show_stack(NULL, NULL);  /* 显示栈回溯 */
```

---

## 十、内核链表 API

### 10.1 基本链表操作

```c
#include <linux/list.h>

/* 定义链表头 */
struct list_head my_list;
INIT_LIST_HEAD(&my_list);

/* 定义节点 */
struct my_struct {
    int data;
    struct list_head list;  /* 链表节点 */
};

/* 插入 */
list_add(struct list_head *new, struct list_head *head);      /* 头部 */
list_add_tail(struct list_head *new, struct list_head *head); /* 尾部 */

/* 删除 */
list_del(struct list_head *entry);
list_del_init(struct list_head *entry);

/* 遍历 */
struct list_head *pos;
list_for_each(pos, &my_list) {
    /* pos 是 struct list_head* */
}

/* 遍历并获取容器 */
struct my_struct *entry;
list_for_each_entry(entry, &my_list, list) {
    /* entry 是 struct my_struct* */
}

/* 安全遍历 (允许删除) */
struct list_head *pos, *n;
list_for_each_safe(pos, n, &my_list) {
    /* 可以删除 pos */
}

struct my_struct *entry, *tmp;
list_for_each_entry_safe(entry, tmp, &my_list, list) {
    /* 可以删除 entry */
}
```

### 10.2 容器宏

```c
/* 通过成员指针获取结构体指针 */
#define container_of(ptr, type, member) ({          \
    const typeof(((type *)0)->member) *__mptr = (ptr); \
    (type *)((char *)__mptr - offsetof(type, member)); })

/* 示例 */
struct my_data {
    int value;
    struct list_head list;
};

struct list_head *node;
struct my_data *data = container_of(node, struct my_data, list);
```

---

## 十一、常用工具函数

### 11.1 字符串处理

```c
#include <linux/string.h>

/* 内存操作 */
void *memcpy(void *dest, const void *src, size_t n);
void *memset(void *s, int c, size_t n);
int memcmp(const void *cs, const void *ct, size_t count);

/* 字符串操作 */
size_t strlen(const char *s);
char *strcpy(char *dest, const char *src);
int strcmp(const char *cs, const char *ct);
char *strchr(const char *s, int c);
char *strstr(const char *s1, const char *s2);
```

### 11.2 格式化输出

```c
#include <linux/kernel.h>

/* sprintf 系列 */
sprintf(buf, format, ...);
snprintf(buf, size, format, ...);
vsnprintf(buf, size, format, va_list args);

/* printk 特殊格式 */
%p  - 指针地址
%pK - 指针地址 (kptr_restrict)
%px - 指针地址 (真实值)
%pf - 函数指针 (带符号名)
%ps - 函数指针 (不带偏移)
%pr - struct resource
%prI - IP 地址
%pm - MAC 地址
%ph - 十六进制打印 (小)
%pH - 十六进制打印 (大)
%*ph - 缓冲区十六进制打印
```

### 11.3 数学运算

```c
#include <linux/math64.h>

/* 64 位运算 */
u64 div64_u64(u64 dividend, u64 divisor);
u32 div64_u64_rem(u64 dividend, u64 divisor, u32 *remainder);
s64 div_s64(s64 dividend, s32 divisor);

/* 乘法 */
u64 mul_u64_u64_div_u64(u64 a, u64 b, u64 c);

/* 位运算 */
#include <linux/bitops.h>
set_bit(nr, addr);
clear_bit(nr, addr);
change_bit(nr, addr);
test_bit(nr, addr);
test_and_set_bit(nr, addr);
test_and_clear_bit(nr, addr);

__set_bit(nr, addr);  /* 非原子版本 */
```

---

## 十二、 proc 和 sysfs 接口

### 12.1 proc 文件系统

```c
#include <linux/proc_fs.h>
#include <linux/seq_file.h>

/* 创建 proc 条目 (简单方式) */
proc_create(name, mode, parent, proc_ops);

/* proc_ops 结构 */
static const struct proc_ops my_proc_ops = {
    .proc_open = my_open,
    .proc_read = seq_read,
    .proc_lseek = seq_lseek,
    .proc_release = single_release,
};

/* seq_file 接口 */
static int my_show(struct seq_file *m, void *v)
{
    seq_printf(m, "Value: %d\n", my_value);
    return 0;
}

static int my_open(struct inode *inode, struct file *file)
{
    return single_open(file, my_show, NULL);
}

/* 创建目录 */
proc_mkdir(name, parent);
```

### 12.2 sysfs 接口

```c
#include <linux/sysfs.h>
#include <linux/kobject.h>

/* 定义属性 */
static ssize_t attr_show(struct kobject *kobj,
                         struct kobj_attribute *attr,
                         char *buf)
{
    return sprintf(buf, "%d\n", value);
}

static ssize_t attr_store(struct kobject *kobj,
                          struct kobj_attribute *attr,
                          const char *buf, size_t count)
{
    sscanf(buf, "%d", &value);
    return count;
}

static struct kobj_attribute my_attr =
    __ATTR(my_attr, 0644, attr_show, attr_store);

/* 注册属性 */
sysfs_create_file(kobj, &my_attr.attr);
sysfs_remove_file(kobj, &my_attr.attr);

/* 创建 kobject */
struct kobject *my_kobj;
my_kobj = kobject_create_and_add("my_dir", kernel_kobj);
kobject_put(my_kobj);
```

---

## 十三、错误处理最佳实践

### 13.1 错误码规范

```c
#include <linux/errno.h>

/* 常见错误码 */
-EINVAL     /* 无效参数 */
-ENOMEM     /* 内存不足 */
-ENODEV     /* 设备不存在 */
-ENXIO      /* 无此设备或地址 */
-EIO        /* I/O 错误 */
-EBUSY      /* 设备忙 */
-ETIMEDOUT  /* 超时 */
-EINTR      /* 中断 */
-ERANGE     /* 超出范围 */
-EFAULT     /* 地址错误 */
-EPERM      /* 无权限 */
-EACCES     /* 拒绝访问 */
-ENOTSUPP   /* 不支持 */
```

### 13.2 错误处理模式

```c
static int my_function(void)
{
    int ret;
    void *ptr1 = NULL, *ptr2 = NULL;

    ptr1 = kmalloc(100, GFP_KERNEL);
    if (!ptr1) {
        ret = -ENOMEM;
        goto err_alloc1;
    }

    ptr2 = kmalloc(200, GFP_KERNEL);
    if (!ptr2) {
        ret = -ENOMEM;
        goto err_alloc2;
    }

    /* ... 正常处理 ... */

    kfree(ptr2);
err_alloc2:
    kfree(ptr1);
err_alloc1:
    return ret;
}
```

---

**文档版本:** 1.0
**维护者:** 开发团队
**最后更新:** 2026-03-10
