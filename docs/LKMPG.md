# LKMPG

## Hello Word

1. insmod hello.ko

2. rmmod hello

3. modinfo hello

4. lsmod 

   ```
   lkmpg:/mnt/lkmpg/test/hello# cat /proc/modules 
   hello 12288 0 - Live 0xffffffffa0000000 (O)
   
   hello  12288  0  -  Live  0xffffffffa0000000  (O)
     │      │    │  │    │           │            │
     1      2    3  4    5           6            7
   
   1 模块名 hello
   2 模块在内核内存中占用的字节数 不是 `.ko` 文件大小
   3 引用计数
      当前有多少地方在使用它（`Used by`）。`0` 表示没人用，可以安全 `rmmod hello`
   4 依赖
     它依赖的其他模块列表；`-` 表示不依赖任何模块（内核里也没有其他模块依赖它）
   5 状态
     模块状态：`Live`=已加载并正常运行；其他可能是 `Loading`/`Unloading`
   6 地址
     模块代码被加载到内核虚拟地址空间的基址（模块加载区，每次加载可能不同）
   7 标记
     内核 taint 标记：`O` = __out-of-tree，树外模块__，即不在内核源码树内编译的模块
     常见 taint 标记还有：
           - `P` — 专有（proprietary）模块
           - `G` — 纯 GPL 模块（某些内核/工具会显示）
           - `F` — 被 `insmod -f` 强制加载
           - `E` — 未签名模块
   
   
   
   ```

   

## 系统调用

你想看看 `printf()` 进行了哪些系统调用吗？

 [strace](https://strace.io/) 是一个方便的程序，能告诉你程序正在发出哪些系统调用，包括调用的是哪个、参数是什么以及返回什么。

``` c
#include <stdio.h>

int main(void)
{
    printf("hello");
    return 0;
}
```

```
gcc -Wall -o hello hello.c
strace ./hello

execve("./hello", ["./hello"], 0x7ffd14dce6b0 /* 42 vars */) = 0
newfstatat(AT_FDCWD, "/etc/ld.so.cache", {st_mode=S_IFREG|0644, st_size=104011, ...}, 0) = 0
openat(AT_FDCWD, "/etc/ld.so.cache", O_RDONLY|O_CLOEXEC) = 3
fstat(3, {st_mode=S_IFREG|0644, st_size=104011, ...}) = 0
mmap(NULL, 104011, PROT_READ, MAP_PRIVATE, 3, 0) = 0x7efc74b2f000
close(3)                                = 0
brk(NULL)                               = 0x55e22603e000
mmap(NULL, 8192, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x7efc74b2d000
access("/etc/ld.so.preload", R_OK)      = -1 ENOENT (No such file or directory)
newfstatat(AT_FDCWD, "/etc/ld.so.cache", {st_mode=S_IFREG|0644, st_size=104011, ...}, 0) = 0
openat(AT_FDCWD, "/usr/lib/libc.so.6", O_RDONLY|O_CLOEXEC) = 3
read(3, "\177ELF\2\1\1\3\0\0\0\0\0\0\0\0\3\0>\0\1\0\0\0\300y\2\0\0\0\0\0"..., 1024) = 1024
fstat(3, {st_mode=S_IFREG|0755, st_size=2215072, ...}) = 0
mmap(NULL, 2239312, PROT_READ, MAP_PRIVATE|MAP_DENYWRITE, 3, 0) = 0x7efc74800000
mmap(0x7efc74824000, 1552384, PROT_READ|PROT_EXEC, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x24000) = 0x7efc74824000
mmap(0x7efc7499f000, 483328, PROT_READ, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x19f000) = 0x7efc7499f000
mmap(0x7efc74a15000, 24576, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_DENYWRITE, 3, 0x214000) = 0x7efc74a15000
mmap(0x7efc74a1b000, 31568, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_FIXED|MAP_ANONYMOUS, -1, 0) = 0x7efc74a1b000
close(3)                                = 0
mmap(NULL, 12288, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x7efc74b2a000
arch_prctl(ARCH_SET_FS, 0x7efc74b2a740) = 0
set_tid_address(0x7efc74b2ad68)         = 464384
set_robust_list(0x7efc74b2aa20, 24)     = 0
rseq({cpu_id_start=0, cpu_id=RSEQ_CPU_ID_UNINITIALIZED, rseq_cs=NULL, flags=0, node_id=0, mm_cid=0, slice_ctrl={request=0, granted=0, __reserved=0}, __reserved=0}, 33, 0, 0x53053053) = 0
getrandom("\x3f\x92\x42\x13\xf1\x40\xa0\x08\xe3\xc0\xfe\xae\x71\x51\x16\x28", 16, GRND_NONBLOCK) = 16
mprotect(0x7efc74a15000, 16384, PROT_READ) = 0
mprotect(0x55e205f4a000, 4096, PROT_READ) = 0
mprotect(0x7efc74b8e000, 8192, PROT_READ) = 0
prlimit64(0, RLIMIT_STACK, NULL, {rlim_cur=8192*1024, rlim_max=RLIM64_INFINITY}) = 0
getrandom("\x38\x2f\x78\x29\xac\xdc\x28\xe4", 8, GRND_NONBLOCK) = 8
fstat(1, {st_mode=S_IFCHR|0600, st_rdev=makedev(0x88, 0x2), ...}) = 0
brk(NULL)                               = 0x55e22603e000
brk(0x55e22605f000)                     = 0x55e22605f000
write(1, "hello world", 11hello world)             = 11
exit_group(0)                           = ?
+++ exited with 0 +++

```

内核代码响应三类事件：**系统调用、硬件中断或处理器异常**）。 系统调用是通常的用户到内核转换，由正在运行的进程发起。 中断和异常可能在 CPU 已处于内核模式时到达，因此它们严格来说不是用户到内核的跨越



## 并发

| Operation                         | Process ctx <br />进程上下文 | Softirq/tasklet ctx<br />软中断 | Hardirq ctx<br />硬中断 |
| --------------------------------- | ---------------------------- | ------------------------------- | ----------------------- |
|                                   |                              |                                 |                         |
| Sleep / schedule                  | Yes                          | No                              | No                      |
| Access user memory (copy_to_user) | Yes                          | No                              | No                      |
| kmalloc(GFP_KERNEL)               | Yes                          | No                              | No                      |
| kmalloc(GFP_ATOMIC)               | Yes                          | Yes                             | Yes                     |
| Acquire mutex      互斥锁         | Yes                          | No                              | No                      |
| Acquire spinlock    自旋锁        | Yes                          | Yes                             | Yes                     |
| current pointer meaningful        | Yes                          | No                              | No                      |

## /proc

/proc/kallsyms	保存了内核知道的所有符号



## 字符设备驱动

### file_operations

``` c
struct file_operations {
    struct module *owner;
    loff_t (*llseek) (struct file *, loff_t, int);
    ssize_t (*read) (struct file *, char __user *, size_t, loff_t *);
    ssize_t (*write) (struct file *, const char __user *, size_t, loff_t *);
    ssize_t (*read_iter) (struct kiocb *, struct iov_iter *);
    ssize_t (*write_iter) (struct kiocb *, struct iov_iter *);
    int (*iopoll)(struct kiocb *kiocb, bool spin);
    int (*iterate) (struct file *, struct dir_context *);
    int (*iterate_shared) (struct file *, struct dir_context *);
    __poll_t (*poll) (struct file *, struct poll_table_struct *);
    long (*unlocked_ioctl) (struct file *, unsigned int, unsigned long);
    long (*compat_ioctl) (struct file *, unsigned int, unsigned long);
    int (*mmap) (struct file *, struct vm_area_struct *);
    unsigned long mmap_supported_flags;
    int (*open) (struct inode *, struct file *);
    int (*flush) (struct file *, fl_owner_t id);
    int (*release) (struct inode *, struct file *);
    int (*fsync) (struct file *, loff_t, loff_t, int datasync);
    int (*fasync) (int, struct file *, int);
    int (*lock) (struct file *, int, struct file_lock *);
    ssize_t (*sendpage) (struct file *, struct page *, int, size_t, loff_t *, int);
    unsigned long (*get_unmapped_area)(struct file *, unsigned long, unsigned long, unsigned long, unsigned long);
    int (*check_flags)(int);
    int (*flock) (struct file *, int, struct file_lock *);
    ssize_t (*splice_write)(struct pipe_inode_info *, struct file *, loff_t *, size_t, unsigned int);
    ssize_t (*splice_read)(struct file *, loff_t *, struct pipe_inode_info *, size_t, unsigned int);
    int (*setlease)(struct file *, long, struct file_lock **, void **);
    long (*fallocate)(struct file *file, int mode, loff_t offset,
        loff_t len);
    void (*show_fdinfo)(struct seq_file *m, struct file *f);
    ssize_t (*copy_file_range)(struct file *, loff_t, struct file *,
        loff_t, size_t, unsigned int);
    loff_t (*remap_file_range)(struct file *file_in, loff_t pos_in,
             struct file *file_out, loff_t pos_out,
             loff_t len, unsigned int remap_flags);
    int (*fadvise)(struct file *, loff_t, loff_t, int);
} __randomize_layout;
```

``` c
struct file_operations fops = {
    .read = device_read,
    .write = device_write,
    .open = device_open,
    .release = device_release
};
```

### 注册设备

####  1. 分配设备号

```c
# 静态分配
int register_chrdev_region(dev_t from, unsigned count, const char *name);
# 动态分配
int alloc_chrdev_region(dev_t *dev, unsigned baseminor, unsigned count, const char *name);
```

#### 2. 初始化数据结构 struct  cdev 与设备号关联

```c
struct cdev *my_cdev = cdev_alloc();
my_cdev->ops = &my_fops;
```

常见的使用模式是把 `struct cdev` 嵌入到你自己的设备专用结构中

```
void cdev_init(struct cdev *cdev, const struct file_operations *fops);
int cdev_add(struct cdev *p, dev_t dev, unsigned count);
```



### 注销设备

```
device_destroy(cls, MKDEV(major, 0));
    class_destroy(cls);

    /* Unregister the device */
    unregister_chrdev(major, DEVICE_NAME);
```