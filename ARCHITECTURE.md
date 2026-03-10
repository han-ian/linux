# Linux 2.6.39-rc7 内核技术架构文档

**版本:** 1.0
**日期:** 2026-03-10

---

## 一、系统架构图

### 1.1 整体架构层次

```
┌─────────────────────────────────────────────────────────────────┐
│                        用户空间 (User Space)                      │
│         应用程序、库函数 (glibc)、Shell 工具                      │
├─────────────────────────────────────────────────────────────────┤
│                          系统调用接口                             │
│              (System Call Interface - arch/x86/)                │
├─────────────────────────────────────────────────────────────────┤
│                            内核空间                              │
├─────────────┬─────────────┬─────────────┬───────────────────────┤
│   文件系统   │   网络栈    │  进程管理   │      内存管理         │
│    (fs/)    │   (net/)    │  (kernel/)  │        (mm/)          │
│  - VFS      │  - Socket   │  - 调度器   │   - 页面分配          │
│  - ext4     │  - TCP/IP   │  - 信号     │   - 页表管理          │
│  - Btrfs    │  - Netfilter│  - 同步     │   - 交换管理          │
│  - NFS      │  - 无线     │             │   - 内存控制          │
├─────────────┴─────────────┴─────────────┴───────────────────────┤
│                       设备驱动层 (drivers/)                      │
│   块设备 │ 字符设备 │ 网络设备 │ USB │ PCI │ GPU │ 音频 │ 网络  │
├─────────────────────────────────────────────────────────────────┤
│                    架构相关层 (arch/x86/)                        │
│        中断处理 │ 异常处理 │ 上下文切换 │ 汇编优化               │
├─────────────────────────────────────────────────────────────────┤
│                         硬件抽象层                               │
│              ACPI │ APM │ 平台特定代码                           │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│                         硬件层 (Hardware)                        │
│        CPU (x86/ARM/...) │ 内存 │ 设备 │ 存储 │ 网络接口        │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 内核初始化流程

```
系统上电/重启
      ↓
┌─────────────────┐
│   arch_start()  │  arch/x86/kernel/head_*.S
│   (入口汇编)    │  - 设置页表
│                 │  - 初始化 IDT
└────────┬────────┘
         ↓
┌─────────────────┐
│  start_kernel() │  init/main.c
│                 │  - 中断初始化
│                 │  - 计时器初始化
│                 │  - sched_init()
│                 │  - mm_init()
│                 │  - vfs_caches_init()
│                 │  - sock_init()
└────────┬────────┘
         ↓
┌─────────────────┐
│ kernel_init()   │
│                 │  - 启动 init 进程
│                 │  - 加载 rootfs
└────────┬────────┘
         ↓
┌─────────────────┐
│   init_main()   │  第一个用户空间进程
│   (/sbin/init)  │
└─────────────────┘
```

---

## 二、核心子系统架构

### 2.1 内存管理子系统 (mm/)

```
┌─────────────────────────────────────────────────────────────┐
│                     用户空间 API                             │
│    malloc()/free(), mmap(), brk(), vmalloc()                │
├─────────────────────────────────────────────────────────────┤
│                      内核分配器                             │
│  ┌─────────────┬─────────────┬─────────────┐               │
│  │    SLAB     │    SLUB     │    SLOB     │               │
│  │  (通用)     │  (默认)     │  (嵌入式)   │               │
│  └─────────────┴─────────────┴─────────────┘               │
│                         ↓                                    │
│  ┌──────────────────────────────────────────┐               │
│  │           vmalloc() / vfree()            │               │
│  │          ( vmalloc.c - 虚拟连续)          │               │
│  └──────────────────────────────────────────┘               │
├─────────────────────────────────────────────────────────────┤
│                    页面分配器                               │
│  ┌──────────────────────────────────────────┐               │
│  │      page_alloc.c - 伙伴系统            │               │
│  │      - 空闲页管理                        │               │
│  │      - 内存区域 (ZONE_DMA/NORMAL/HIGHMEM)│               │
│  │      - 每 CPU 页面集                      │               │
│  └──────────────────────────────────────────┘               │
├─────────────────────────────────────────────────────────────┤
│                   页面回收器                                │
│  ┌──────────────────────────────────────────┐               │
│  │      vmscan.c - kswapd 守护进程          │               │
│  │      - LRU 链表管理                       │               │
│  │      - 页面换出                          │               │
│  │      - 交换管理 (swap.c)                 │               │
│  └──────────────────────────────────────────┘               │
├─────────────────────────────────────────────────────────────┤
│                    内存映射                                 │
│  ┌──────────────────────────────────────────┐               │
│  │      mmap.c - 内存区域管理               │               │
│  │      - VMA (vm_area_struct)              │               │
│  │      - 页表管理                          │               │
│  │      - 缺页处理                          │               │
│  └──────────────────────────────────────────┘               │
└─────────────────────────────────────────────────────────────┘
```

**关键数据结构:**
```c
// 内存描述符
struct mm_struct {
    struct vm_area_struct *mmap;  // VMA 链表
    pgd_t *pgd;                    // 页全局目录
    atomic_t mm_users;             // 用户数
    atomic_t mm_count;             // 引用计数
    // ...
};

// 虚拟内存区域
struct vm_area_struct {
    unsigned long vm_start;        // 起始地址
    unsigned long vm_end;          // 结束地址
    struct mm_struct *vm_mm;       // 所属 mm
    unsigned long vm_flags;        // 标志位
    // ...
};

// 页面描述符
struct page {
    unsigned long flags;           // 页面标志
    struct address_space *mapping; // 映射信息
    pgoff_t index;                 // 页索引
    struct list_head lru;          // LRU 链表
    // ...
};
```

### 2.2 进程调度子系统 (kernel/)

```
┌─────────────────────────────────────────────────────────────┐
│                    进程创建/退出                            │
│  ┌─────────────┬─────────────┬─────────────┐               │
│  │  fork()     │  exec()     │  exit()     │               │
│  │  (fork.c)   │  (exec.c)   │  (exit.c)   │               │
│  └─────────────┴─────────────┴─────────────┘               │
├─────────────────────────────────────────────────────────────┤
│                      信号处理                               │
│  ┌──────────────────────────────────────────┐               │
│  │      signal.c - 信号发送/处理            │               │
│  │      - 实时信号                         │               │
│  │      - 信号掩码                         │               │
│  └──────────────────────────────────────────┘               │
├─────────────────────────────────────────────────────────────┤
│                       调度器                                │
│  ┌──────────────────────────────────────────┐               │
│  │      sched.c - 调度核心                  │               │
│  │         ↓                                │               │
│  │  ┌────┴────┬────────────┬──────────┐    │               │
│  │  ↓         ↓            ↓          ↓    │               │
│  │ CFS    实时    空闲    停止            │               │
│  │(fair.c) (rt.c) (idle.c) (stop.c)      │               │
│  └──────────────────────────────────────────┘               │
├─────────────────────────────────────────────────────────────┤
│                     同步原语                                │
│  ┌───────┬────────┬──────────┬────────┐                    │
│  │ Mutex │ Semaphore│ Spinlock│ Futex │                    │
│  └───────┴────────┴──────────┴────────┘                    │
└─────────────────────────────────────────────────────────────┘
```

**进程状态转换:**
```
                    ┌──────────────┐
                    │   TASK_NEW   │
                    └──────┬───────┘
                           ↓
    ┌──────────────────────┴──────────────────────┐
    ↓                                             ↓
┌──────────────┐  schedule()  ┌──────────────┐    │
│ TASK_RUNNING │─────────────→│ TASK_RUNNING │    │
│  (就绪)      │←─────────────│  (运行)      │    │
└──────┬───────┘              └──────┬───────┘    │
       │                             │             │
       │ wait_event()                │ wake_up()   │
       ↓                             ↓             │
┌─────────────────┐           ┌─────────────────┐ │
│ TASK_UNINTERRUPT│           │  TASK_INTERRUPT │ │
│   (不可中断)     │           │    (可中断)      │ │
└────────┬────────┘           └────────┬────────┘ │
         │                             │          │
         └──────────────┬──────────────┘          │
                        ↓                         ↓
                 ┌──────────────┐           ┌──────────┐
                 │ TASK_STOPPED │           │TASK_ZOMBIE│
                 └──────┬───────┘           └────┬─────┘
                        │                        │
                        └────────────┬───────────┘
                                     ↓
                              ┌──────────────┐
                              │  TASK_DEAD   │
                              │   (终止)      │
                              └──────────────┘
```

### 2.3 虚拟文件系统 (fs/)

```
┌─────────────────────────────────────────────────────────────┐
│                    系统调用层                               │
│    open(), read(), write(), close(), mmap(), ioctl()       │
├─────────────────────────────────────────────────────────────┤
│                    VFS 抽象层                               │
│  ┌─────────────┬─────────────┬─────────────┬─────────────┐ │
│  │  file       │  inode      │ dentry      │ super_block │ │
│  │  操作表     │  操作表     │  操作表     │   操作表    │ │
│  └─────────────┴─────────────┴─────────────┴─────────────┘ │
├─────────────────────────────────────────────────────────────┤
│                    页面缓存                                 │
│  ┌──────────────────────────────────────────┐               │
│  │      page_cache.c / filemap.c            │               │
│  │      - 读预取 (readahead)                │               │
│  │      - 写回 (writeback)                  │               │
│  └──────────────────────────────────────────┘               │
├─────────────────────────────────────────────────────────────┤
│                   具体文件系统                              │
│  ┌──────┬──────┬──────┬──────┬──────┬──────┐              │
│  │ ext4 │ btrfs│ xfs  │ nfs  │ cifs │ tmpfs│              │
│  └──────┴──────┴──────┴──────┴──────┴──────┘              │
├─────────────────────────────────────────────────────────────┤
│                    块设备层                                 │
│  ┌──────────────────────────────────────────┐               │
│  │      block/ - 请求队列、I/O 调度          │               │
│  └──────────────────────────────────────────┘               │
└─────────────────────────────────────────────────────────────┘
```

**VFS 关键结构:**
```c
// 超级块 - 文件系统实例
struct super_block {
    struct list_head s_list;
    dev_t s_dev;
    unsigned char s_blocksize;
    struct file_system_type *s_type;
    struct super_operations *s_op;
    // ...
};

// inode - 文件元数据
struct inode {
    struct hlist_node i_hash;
    struct list_head i_list;
    umode_t i_mode;
    uid_t i_uid;
    gid_t i_gid;
    struct inode_operations *i_op;
    struct super_block *i_sb;
    // ...
};

// dentry - 目录项缓存
struct dentry {
    atomic_t d_count;
    unsigned int d_flags;
    struct dentry *d_parent;
    struct qstr d_name;
    struct inode *d_inode;
    // ...
};

// file - 打开的文件
struct file {
    struct path f_path;
    struct inode *f_inode;
    const struct file_operations *f_op;
    unsigned int f_flags;
    void *private_data;
    // ...
};
```

### 2.4 网络子系统 (net/)

```
┌─────────────────────────────────────────────────────────────┐
│                    Socket API                               │
│    socket(), bind(), listen(), accept(), send(), recv()    │
├─────────────────────────────────────────────────────────────┤
│                    Socket 层 (socket.c)                     │
│  ┌──────────────────────────────────────────┐               │
│  │  struct socket → struct sock             │               │
│  └──────────────────────────────────────────┘               │
├─────────────────────────────────────────────────────────────┤
│                   传输层                                    │
│  ┌─────────────┬─────────────┬─────────────┐               │
│  │    TCP      │    UDP      │    ICMP     │               │
│  │ (ipv4/tcp.c)│ (ipv4/udp.c)│(ipv4/icmp.c)│               │
│  └─────────────┴─────────────┴─────────────┘               │
├─────────────────────────────────────────────────────────────┤
│                   网络层                                    │
│  ┌──────────────────────────────────────────┐               │
│  │      ipv4/route.c - 路由查找             │               │
│  │      ipv4/ip_input.c - IP 输入           │               │
│  │      ipv4/ip_output.c - IP 输出          │               │
│  └──────────────────────────────────────────┘               │
├─────────────────────────────────────────────────────────────┤
│                   链路层                                    │
│  ┌──────────────────────────────────────────┐               │
│  │      dev.c - 网络设备接口                │               │
│  │      ethernet.c - 以太网处理             │               │
│  └──────────────────────────────────────────┘               │
├─────────────────────────────────────────────────────────────┤
│                   设备驱动层                                 │
│  ┌──────────────────────────────────────────┐               │
│  │      drivers/net/ - 网卡驱动             │               │
│  └──────────────────────────────────────────┘               │
└─────────────────────────────────────────────────────────────┘
```

**网络数据结构:**
```c
// sk_buff - 网络数据包
struct sk_buff {
    union {
        struct {
            struct sk_buff *next;
            struct sk_buff *prev;
        };
    };
    union {
        struct net_device *dev;
        unsigned long dev_scratch;
    };
    unsigned long len;
    unsigned long data_len;
    __u16 mac_len;
    __u16 hdr_len;
    union {
        __u32 mark;
    };
    __u16 queue_mapping;
    struct sk_buff *next, *prev;
    unsigned char *head, *data;
    unsigned int tail, end;
    // ...
};

// sock - 套接字
struct sock {
    struct sk_buff_head sk_write_queue;
    atomic_t sk_refcnt;
    struct sock_common __sk_common;
    struct sk_buff_head sk_receive_queue;
    socket_lock_t sk_lock;
    struct sk_buff *sk_send_head;
    // ...
};
```

---

## 三、模块依赖关系

### 3.1 核心依赖图

```
                    init/main.c (start_kernel)
                           │
         ┌─────────────────┼─────────────────┐
         ↓                 ↓                 ↓
    arch_setup()      trap_init()      console_init()
         │                 │                 │
         └─────────────────┼─────────────────┘
                           ↓
                    rest_init()
                           │
         ┌─────────────────┼─────────────────┐
         ↓                 ↓                 ↓
   kernel_thread()   cpu_idle()      kernel_thread()
   (kthreadd)        (idle 进程)      (init 进程)
         │
         └────→ 创建各种内核线程
                ┌─ ksoftirqd (软中断)
                ├─ kworker (工作队列)
                ├─ kswapd (页面回收)
                ├─ pdflush (写回)
                └─ ...
```

### 3.2 初始化调用层次

```c
/* init/main.c 中的核心初始化序列 */
start_kernel()
├── setup_arch()           // 架构设置
├── trap_init()            // 陷阱初始化
├── init_IRQ()             // 中断初始化
├── sched_init()           // 调度器初始化
├── softirq_init()         // 软中断初始化
├── time_init()            // 时间初始化
├── console_init()         // 控制台初始化
├── profile_init()         // 性能分析初始化
├── kmemcache_init()       // SLAB 缓存初始化
├── mm_init()              // 内存管理初始化
│   ├── mm_init_owner()
│   ├── pgtable_cache_init()
│   └── page_alloc_init()
├── vfs_caches_init()      // VFS 缓存初始化
│   ├── mnt_init()
│   ├── bdev_cache_init()
│   └── chrdev_init()
├── signals_init()         // 信号初始化
├── buffer_init()          // 缓冲初始化
├── pagecache_init()       // 页面缓存初始化
├── sock_init()            // 网络初始化
└── rest_init()            // 剩余初始化
    └── kernel_thread()    // 启动 init 进程
```

---

## 四、系统调用接口

### 4.1 x86 系统调用表 (部分)

| 编号 | 系统调用 | 处理函数 | 文件位置 |
|------|----------|----------|----------|
| 0 | read | sys_read | fs/read_write.c |
| 1 | write | sys_write | fs/read_write.c |
| 2 | open | sys_open | fs/open.c |
| 3 | close | sys_close | fs/open.c |
| 4 | stat | sys_stat | fs/stat.c |
| 5 | fstat | sys_fstat | fs/stat.c |
| 10 | lseek | sys_lseek | fs/read_write.c |
| 12 | getpid | sys_getpid | kernel/sys.c |
| 20 | writev | sys_writev | fs/read_write.c |
| 25 | ptrace | sys_ptrace | kernel/ptrace.c |
| 41 | socket | sys_socket | net/socket.c |
| 42 | connect | sys_connect | net/socket.c |
| 49 | mmap | sys_mmap | arch/x86/mm/mmap.c |
| 55 | munmap | sys_munmap | mm/mmap.c |
| 57 | brk | sys_brk | mm/mmap.c |
| 59 | execve | sys_execve | fs/exec.c |
| 63 | uname | sys_uname | kernel/sys.c |
| 120 | clone | sys_clone | kernel/fork.c |
| 157 | prctl | sys_prctl | kernel/sys.c |
| 186 | gettid | sys_gettid | kernel/sys.c |

### 4.2 系统调用实现示例

```c
/* fs/read_write.c - sys_read 实现 */
SYSCALL_DEFINE3(read, unsigned int, fd, char __user *, buf,
                size_t, count)
{
    struct file *file;
    ssize_t ret = -EBADF;

    // 获取文件结构
    file = fget_light(fd, &fput_needed);
    if (file) {
        // 检查读权限
        if (!(file->f_mode & FMODE_READ))
            goto bad;
        // 调用文件读操作
        ret = vfs_read(file, buf, count, &file->f_pos);
        fput_light(file, fput_needed);
    }
    return ret;
bad:
    fput_light(file, fput_needed);
    return ret;
}
```

---

## 五、内存布局

### 5.1 x86_32 内存布局

```
虚拟地址空间 (4GB):

0xFFFFFFFF  ┌───────────────────────┐
            │     内核空间 (1GB)     │
            │  - 高端内存映射        │
            │  - vmalloc 区域        │
            │  - 持久内核映射        │
            │  - 内核代码/数据       │
0xC0000000  ├───────────────────────┤
            │     用户空间 (3GB)     │
            │  - 堆 (向上增长)       │
            │  - 内存映射区域        │
            │  - 栈 (向下增长)       │
            │  - 命令行/环境变量     │
0x08048000  ├───────────────────────┤
            │     保留区域          │
0x00000000  └───────────────────────┘
```

### 5.2 x86_64 内存布局

```
0xFFFFFFFFFFFFFFFF  ┌───────────────────────┐
                    │   内核空间 (128TB)     │
                    │  - 直接映射 (64TB)     │
                    │  - vmalloc (32TB)      │
                    │  - 模块区域 (2TB)      │
0xFFFF880000000000  ├───────────────────────┤
                    │      未使用           │
                    │                       │
0x00007FFFFFFFFFFF  ├───────────────────────┤
                    │   用户空间 (128TB)     │
                    │  - 栈                  │
                    │  - 共享库              │
                    │  - 堆                  │
                    │  - BSS/Data            │
                    │  - 代码段              │
0x0000000000000000  └───────────────────────┘
```

---

## 六、性能优化点

### 6.1 内存管理优化

| 优化点 | 文件 | 描述 |
|--------|------|------|
| 伙伴系统 | mm/page_alloc.c | 减少内存碎片 |
| SLUB 分配器 | mm/slub.c | 快速对象分配 |
| 页面回收 | mm/vmscan.c | LRU 分级管理 |
| 写回策略 | mm/page-writeback.c | 延迟写优化 |
| 读预取 | mm/readahead.c | 顺序读优化 |

### 6.2 调度器优化

| 优化点 | 文件 | 描述 |
|--------|------|------|
| CFS | kernel/sched_fair.c | 完全公平调度 |
| 实时调度 | kernel/sched_rt.c | 优先级保证 |
| 负载均衡 | kernel/sched.c | 多核平衡 |
| 组调度 | kernel/sched.c | cgroup 支持 |

### 6.3 I/O 优化

| 优化点 | 文件 | 描述 |
|--------|------|------|
| I/O 调度 | block/elevator.c | CFQ/Deadline/Noop |
| 预读 | mm/readahead.c | 文件预读 |
| 合并 | block/blk-merge.c | 请求合并 |
| 回写 | fs/fs-writeback.c | 延迟写回 |

---

## 七、安全机制

### 7.1 访问控制

| 机制 | 文件 | 描述 |
|------|------|------|
| capabilities | kernel/capability.c | 细粒度权限 |
| SELinux | security/selinux/ | 强制访问控制 |
| AppArmor | security/apparmor/ | 路径访问控制 |
| audit | kernel/audit*.c | 安全审计 |

### 7.2 内存保护

| 机制 | 文件 | 描述 |
|------|------|------|
| NX 位 | arch/x86/mm/ | 数据段不可执行 |
| ASLR | fs/binfmt_elf.c | 地址随机化 |
| KASLR | - | 内核地址随机化 (2.6.39 未完全支持) |
| Stack Protector | kernel/ | 栈保护 |

---

## 八、调试架构

### 8.1 调试层次

```
用户调试
    │
    ├─→ strace/ltrace (系统调用追踪)
    │
    ↓
内核调试
    │
    ├─→ printk (日志)
    ├─→ /proc, /sys (状态查看)
    ├─→ ftrace (函数追踪)
    ├─→ kprobes (动态探针)
    ├─→ KGDB (远程调试)
    │
    ↓
硬件调试
        │
        ├─→ JTAG
        └─→ 硬件追踪 (LBR, BTS)
```

### 8.2 调试接口

| 接口 | 配置 | 描述 |
|------|------|------|
| printk | CONFIG_PRINTK | 内核日志 |
| /proc | CONFIG_PROC_FS | 进程信息 |
| /sys | CONFIG_SYSFS | 系统信息 |
| debugfs | CONFIG_DEBUG_FS | 调试文件系统 |
| ftrace | CONFIG_FTRACE | 函数追踪 |
| kprobes | CONFIG_KPROBES | 动态探针 |
| KGDB | CONFIG_KGDB | GDB 远程调试 |

---

**文档版本:** 1.0
**维护者:** 开发团队
**最后更新:** 2026-03-10
