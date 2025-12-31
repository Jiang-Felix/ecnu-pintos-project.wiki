# Pintos Project 2 实验报告

Written by [Felix_Jiang](https://github.com/Jiang-Felix)

## 一、实验介绍

Pintos项目二的核心目标是扩展操作系统内核，使其能够加载并运行用户程序，并通过系统调用提供基本的操作系统服务。在项目一实现的线程管理基础上，本项目需要实现用户进程的创建与管理、参数传递、系统调用处理、文件系统交互以及进程间同步等功能。

根据官方文档要求，我们设计本项目需要完成的任务如下：
1. 设计用户进程并初始化
2. 实现用户程序参数传递
3. 实现安全的用户内存访问机制
4. 实现系统调用相关函数
5. 添加进程终止输出信息
6. 保障进程间加载与等待同步
7. 防止对正在执行的文件进行写操作

## 二、实现分析

### 2.1 进程设计

#### 2.1.1 数据结构

在`process.h`中定义了进程控制块`struct process`，这是进程管理的核心数据结构：

```c
struct process
{
    struct thread *thread;      /* 指向关联的内核线程 */
    pid_t pid;                  /* 进程标识符 */
    enum process_status status; /* 进程状态：加载中/失败/正常/已退出 */
    int exit_code;              /* 退出码 */
    struct list_elem allelem;   /* 全局进程链表元素 */
    struct list_elem elem;      /* 子进程链表元素 */
    struct list children;       /* 子进程列表 */
    struct process *parent;     /* 父进程指针 */
    struct semaphore sema_load; /* 加载同步信号量 */
    struct semaphore sema_wait; /* 等待同步信号量 */
    struct list files;          /* 打开文件列表 */
    int fd;                     /* 下一个可用的文件描述符 */
    struct file *file;          /* 可执行文件指针 */
};
```

这个结构体保存了进程的完整生命周期信息，包括父子关系、同步机制和资源管理。

其中`process_status`也在`process.h`中定义，一共分为四种进程状态，是后续函数实现的重要参考标志：

```c
enum process_status
{
    PROCESS_LOADING, /* 默认状态 */
    PROCESS_FAILED,  /* 加载失败 */
    PROCESS_NORMAL,  /* 正常运行 */
    PROCESS_EXITED,  /* 正常退出 */
};
```

在`process.c`中声明并定义了`all_list`作为所有用户进程的链表结构，用`process_num`维护总进程数：

```c
static struct list all_list;
static int process_num = 1;
```

#### 2.1.2 初始化

在`process.c`中实现了进程系统的初始化：

```c
void process_init(void)
{
    list_init(&all_list);
}
```

该函数在系统启动时被调用（在`init.c`的`main()`函数中），初始化全局进程链表。

线程创建时自动关联进程结构：

`thread.h`中的`struct thread`定义（部分）：

```c
#ifdef USERPROG
   /* Owned by userprog/process.c. */
   struct process *process; /* Process structure. */
   uint32_t *pagedir;       /* Page directory. */
```

`thread.c`中的`thread_create()`函数体（部分）：

```c
#ifdef USERPROG
    t->process = process_create(t);
    if (t->process == NULL)
        return TID_ERROR;
#endif
```

### 2.2 参数传递

该部分对应`pintos.pdf`中的 `3.3.3 Argument Passing` 要求：目前，`process_execute()`函数不支持向新进程传递参数。为了实现这一功能，可以通过扩展`process_execute()`函数来实现，使其不再仅仅接受程序文件名作为参数，而是将其按空格分割成单词。第一个单词是程序名，第二个单词是第一个参数，以此类推。

针对该部分的测试请参考：[3.1 参数传递测试](###3.1 参数传递测试)；

#### 2.2.1 名称分离

官方文档中提示我们可以使用`strtok_r()`函数对字符串进行处理，具体原理可以参考`pintos/src/lib/string.c`中`char* strtok_r(char* str, char* sep, char** last)`的实现。我们注意到`strtok_r`函数会修改第一个参数指向的内容，因此我们需要先对`file_name`进行复制，再拿其副本进行操作，并且`thread_create`和`load`同时需要程序名需要避免竞争，保险起见我们需要准备两个副本；

在`process_execute`中：

```c
fn_copy0 = palloc_get_page(0);	// 作为 strtok_r 的第一个参数
if (fn_copy0 == NULL) // 创建失败则直接返回
  return TID_ERROR;

fn_copy1 = palloc_get_page(0);
if (fn_copy1 == NULL)	// 创建失败则释放前一个副本再返回
{
  palloc_free_page(fn_copy0);
  return TID_ERROR;
}

strlcpy(fn_copy0, file_name, PGSIZE);
strlcpy(fn_copy1, file_name, PGSIZE);
```

`process_execute`函数修改为支持带参数的命令，使用`strtok_r`函数解析命令行参数，第一个 token 作为程序名存到`cmd`中，以其为程序名调用`thread_create`函数创建线程，并将`start_process`作为其启动函数，将`file_name`的另一个副本`fn_copy1`作为参数传入：

```c
char *save_ptr;
char *cmd = strtok_r(fn_copy0, " ", &save_ptr);
tid = thread_create(cmd, PRI_DEFAULT, start_process, fn_copy1);
```

`start_process`中，再次分离程序名，此处后续 tokens 作为参数保留在`save_ptr`指向的字符串中，将程序名传入`load`加载程序：

```c
char *save_ptr;
char *cmd = strtok_r(file_name, " ", &save_ptr);
success = load(cmd, &if_.eip, &if_.esp);
```

#### 2.2.2 栈帧构建

通过观察`start_process`和`load`函数，得知`start_process`函数中的`struct intr_frame if_`结构成员`if_.esp`代表用户栈指针，其在`load`函数中被赋值并分配空间；

当`load`函数加载程序成功后，`start_process`将会调用自建的`arg_pass`函数设置栈帧；参考`pintos.pdf`中 `3.5.1 Program Startup Details` 对栈帧结构的解释，栈布局从高地址到低地址依次为：参数字符串（argv表项指向的字符串值）、字对齐填充（模4填充）、argv结束标记NULL、各参数指针（argv表项）、argv指针（参数表头指针）、argc（参数个数）、返回地址（针对`_start()`函数的伪返回地址`NULL`，以保持栈帧结构统一）；我们按照该规则传入参数：

```c
static void *arg_pass(esp_t esp, char *cmd, char *save_ptr)
{
    /* 1. 将参数字符串压栈 */
  	/* There is an unrelated limit of 128 bytes 
  	   on command-line arguments that the pintos 
  	   utility can pass to the kernel. */
    char *arg_ptrs[1024]; // 存储 参数字符串 的指针 的数组 其中 arg_ptrs 本身是 char **
  	
    size_t i = 0; // arg_ptrs 数组动态边界
    for (char *arg = cmd; arg != NULL; arg = strtok_r(NULL, " ", &save_ptr))	// 再次使用 strtok_r 首个参数写 NULL
    {		// 存放参数数据字符串
        size_t size = strlen(arg) + 1;	// 注意包含 '\0'
        esp.cp -= size;	// 留出恰好该参数字符串大小的空间 并指向到字符串头位置
        strlcpy(esp.cp, arg, size); // 复制字符串到对应位置
        arg_ptrs[i++] = esp.cp; // 记录字符串头指针值 并移动边界
    }
    int argc = i; // 记录参数个数
    arg_ptrs[i++] = NULL;	// 标记 arg_ptrs 数组结尾为 NULL
    
    /* 2. 字对齐 */
    esp.u -= esp.u % 4; // 模4地址填充
    
    /* 3. 压入argv数组 */
    esp.cpp -= i;	// 留出 arg_ptrs 的空间大小 并定位到头
    memcpy(esp.cpp, arg_ptrs, i * sizeof(char *));	// 复制 arg_ptrs 数组内容到对应位置
    char **argv = esp.cpp; // 记录 arg_ptrs 的值 即一个 arg_ptrs 的头地址
    
    /* 4. 压入argv指针 */
    *(--esp.cppp) = argv; // 存储 arg_ptrs 的头地址
    
    /* 5. 压入argc */
    *(--esp.ip) = argc; // 存储 arg_ptrs 的数组长度
    
    /* 6. 压入伪返回地址 */
    *(--esp.rap) = NULL; // 最后压入(伪)返回地址 保证统一栈结构
    
    return esp.vp;	// 最后返回 void * 形式的 esp
}
```

`esp_t`类型设计参见：[5.3 栈指针联合类型](###5.3 栈指针联合类型)，注意`esp`始终保持为其地址指向变量类型的指针类型；

最后在`start_process`中赋值给`if_.esp`，让用户栈指向新的栈顶位置：

```c
if_.esp = arg_pass((esp_t)if_.esp, cmd, save_ptr);
```

### 2.3 安全访问

下面是几个对用户访问内存参数的安全检查，方便后续实现各项功能函数。
主要针对该部分的测试内容请参考：[3.2 系统调用边界测试](###3.2 系统调用边界测试)。

#### 2.3.1 访问验证

所有从用户空间传入的指针在解引用前都必须验证合法性；

在`syscall.c`中加入验证函数`is_valid_ptr`：

```c
static bool is_valid_ptr(const void *ptr)
{
    return ptr != NULL &&	// 地址非空
           is_user_vaddr(ptr) && // 必须落在用户区内 (ptr < PHYS_BASE)
           pagedir_get_page(thread_current()->pagedir, ptr) != NULL; // 确保 ptr 所在地址存在物理页映射
}
```

#### 2.3.2 范围检查

基于`is_valid_ptr`函数，对于需要访问的内存区域，检查整个范围的合法性：

```c
static bool is_user_mem(const void *start, size_t size)
{
    for (const void *ptr = start; ptr < start + size; ptr += PGSIZE) // 按页大小遍历内存区域 逐个检查每页起始地址合法性
    {
        if (!is_valid_ptr(ptr)) // 若当前页起始地址非法，直接判定内存区域不合法
            return false;
    }
    
    if (size > 1 && !is_valid_ptr(start + size - 1)) // 检查 size 和 内存区域最后一个字节地址 合法性
        return false;
    
    return true;
}
```

这种实现方式既保证了安全性，又通过按页检查提高了效率。

#### 2.3.3 字符串检查

同样基于`is_valid_ptr`函数，如果`str`是一个合法的用户区字符串，即其各位字符所在地址均合法，则返回`true`：

```c
static bool is_valid_str(const char *str)
{
  if (!is_valid_ptr(str)) // 先校验字符串起始地址的合法性
    return false;

  for (const char *c = str; *c != '\0';) // 遍历字符串每个字符，直至遇到终止符'\0'
  {
    ++c; // 移动指针到下一个字符地址
    if (c - str + 2 == PGSIZE || !is_valid_ptr(c)) // 检查是否跨页 或当前字符地址非法
      return false;
  }

  return true; // 字符串所有字符地址均合法，返回校验通过
}
```

### 2.4 系统调用

结合官方文档中的`3.3.4 System Calls`部分的详尽说明，并检查`pintos/src/lib/user/syscall.h`：

```c
/* Projects 2 and later. */
void halt (void) NO_RETURN;
void exit (int status) NO_RETURN;
pid_t exec (const char *file);
int wait (pid_t);
bool create (const char *file, unsigned initial_size);
bool remove (const char *file);
int open (const char *file);
int filesize (int fd);
int read (int fd, void *buffer, unsigned length);
int write (int fd, const void *buffer, unsigned length);
void seek (int fd, unsigned position);
unsigned tell (int fd);
void close (int fd);
```

确定需要实现的系统调用函数签名及其具体功能，接下来予以实现；

与该部分有关的测试请参考：[3.3 基本功能测试](###3.3 基本功能测试)、[3.5 文件系统测试](###3.5 文件系统测试)；

#### 2.4.1 处理程序

在`syscall_handler`中统一处理所有系统调用；其中系统调用号定义在`pintos/src/lib/syscall-nr.h`中：

```c
static void syscall_handler(struct intr_frame *f)
{
    /* 验证栈指针有效性 */
    USER_ASSERT(is_user_mem(f->esp, sizeof(void *)));
    
    /* 获取系统调用号和参数 */
    void *args[4];
    for (size_t i = 0; i != 4; ++i)
        args[i] = f->esp + i * sizeof(void *);
    
    int syscall_num = *(int *)args[0];
    
    /* 根据系统调用号验证参数合法性 */
    switch (syscall_num)
    {
    case SYS_READ:
    case SYS_WRITE:
        USER_ASSERT(is_user_mem(args[3], sizeof(void *)));
    /* ... 其他 case 对应的系统调用参数验证 */
    }
    
    /* 分发到具体的系统调用处理函数 */
    switch (syscall_num)
    {
    case SYS_HALT:
        halt();
        NOT_REACHED();
    case SYS_EXIT:
        exit(*(int *)args[1]);
        NOT_REACHED();
    /* ... 其他 case 对应的系统调用处理 */
    }
}
```

其中有关`USER_ASSERT`宏详见：[5.2 自建断言](###5.2 自建断言)

#### 2.4.2 关键系统调用

**halt系统调用**：直接调用对应借口（之后很多部分的核心同样如此）；

```c
static void halt(void)
{
  shutdown_power_off();
}
```

**exit系统调用**：

```c
static void exit(int status)
{
    struct process *self = thread_current()->process;
    
    /* 关闭所有打开的文件 */
    while (!list_empty(&self->files))
    {
        struct open_file *f = list_entry(list_back(&self->files),
                                         struct open_file, elem);
        close(f->fd);	// 关闭文件 (实现见后文)
    }
    
    self->exit_code = status; // 设置返回值
    thread_exit(); // 在 USERPROG 下调用 process_exit
}
```

**exec系统调用**（包含进程间同步）：
```c
static pid_t exec(const char *cmd_line)
{
    USER_ASSERT(is_valid_str(cmd_line)); // 验证命令行字符串合法性

    lock_acquire(&file_lock); // process_execute 内部涉文件操作 加锁避免多进程并发操作文件的竞态
    pid_t pid = process_execute(cmd_line); // 创建子进程 尝试加载命令行指定的程序 返回子进程PID
    lock_release(&file_lock); // 释放文件锁

    // 若子进程创建失败返回-1
    if (pid == TID_ERROR)
      return -1;

    struct process *child = get_child(pid); // 通过 PID 获取子进程的 process 结构体
    sema_down(&child->sema_load); // 对加载信号量进行P操作 等待子进程加载完成

    if (child->status == PROCESS_FAILED) // 子进程加载失败
    {
      sema_down(&child->sema_wait); // 等待子进程资源释放
      palloc_free_page(child); // 释放子进程 process 结构体占用的内存页
      return -1; // 返回 -1 表示执行失败
    }
    else
    {
      ASSERT(child->status == PROCESS_NORMAL); // 断言子进程状态为正常 加载成功
      return pid; // 返回子进程 PID 表示执行成功
    }
}
```

**wait系统调用**：
```c
static int wait(pid_t pid)
{
    return process_wait(pid);
}
```

对应`process.c`中的`process_wait`及相关功能函数`get_process`、`get_child`实现：
```c
int process_wait(tid_t child_tid)
{
    bool cur_init = thread_current()->tid == 1;  // 判断当前进程是否为初始化进程
  	// 若为初始进程则通过 get_process 获取进程 否则通过 get_child 获取当前进程的子进程
    struct process *child = cur_init ? get_process(child_tid) : get_child(child_tid);  
  
    if (child == NULL)  // 若子进程不存在 返回 -1
        return -1;
  
    sema_down(&child->sema_wait);  // 等待子进程退出
  
    if (!cur_init)  // 若不是初始进程 从当前进程的子进程列表中移除该子进程项
        list_remove(&child->elem);
    list_remove(&child->allelem);  // 从全局进程列表中移除该子进程项
    int exit_code = child->exit_code;  // 保存子进程的退出码
    palloc_free_page(child);  // 释放子进程结构体占用的内存页资源
  
    return exit_code;  // 返回子进程的退出码
}

/* 从 ALL_LIST 中 根据 pid 获取进程结构 */
struct process *get_process(pid_t pid)
{
  ASSERT(pid != TID_ERROR);

  struct list *l = &all_list;

  for (struct list_elem *e = list_begin(l); e != list_end(l); e = list_next(e))
  {
    struct process *p = list_entry(e, struct process, allelem);
    if (p->pid == pid)
      return p;
  }

  NOT_REACHED();
}

/* 从父进程的 children列表 中根据 pid 查找孩子进程
	 如果查找不到则返回 NULL */
struct process *get_child(pid_t pid)
{
  ASSERT(pid != TID_ERROR);

  struct list *l = &thread_current()->process->children;

  for (struct list_elem *e = list_begin(l); e != list_end(l); e = list_next(e))
  {
    struct process *p = list_entry(e, struct process, elem);
    if (p->pid == pid)
      return p;
  }

  return NULL;
}
```

#### 2.4.3 文件系统调用

所有文件操作都通过统一的文件锁保证线程安全，并在`syscall_init`中实现初始化：

```c
static struct lock file_lock; // 统一文件锁

void syscall_init(void)
{
    intr_register_int(0x30, 3, INTR_ON, syscall_handler, "syscall");
    lock_init(&file_lock);  /* 初始化文件锁 */
}
```

参考官方文档中对`open`函数返回值`fd`参数的介绍：“打开名为`file`的文件后，返回一个非负整数句柄，称为‘文件描述符（file descripter）’`fd`，如果文件无法打开，则返回-1；其中编号为0和1的文件描述符被保留给控制台使用，`fd` 0（STDIN_FILENO）表示标准输入，`fd` 1（STDOUT_FILENO）表示标准输出”；

此处我们使用链表实现对文件描述符`fd`的管理，引入以下结构`open_file`：

```c
static struct open_file
{
    int fd; // file descripter
    struct file *file; // file head address
    struct list_elem elem; // list element
};
```

并引入从`fd`值转换成为`struct open_file`类型的功能函数`get_file_by_fd`：

```c
static struct open_file *get_file_by_fd(const int fd)
{
  struct list *l = &thread_current()->process->files;

  for (struct list_elem *e = list_begin(l); e != list_end(l); e = list_next(e))	// 遍历查找 fd值 对应的 open_file 项
  {
    struct open_file *f = list_entry(e, struct open_file, elem);
    if (f->fd == fd)
      return f;
  }

  USER_ASSERT(false);	// 如果无法找到直接自建断言失败
}
```

**create系统调用**：创建指定大小的新文件，它验证文件名有效性后，在文件锁保护下调用底层文件系统`filesys_create`函数创建文件，并返回创建结果。

```c
static bool create(const char *file, unsigned initial_size)
{
    USER_ASSERT(is_valid_str(file));      // 验证文件名是有效的用户空间字符串
    lock_acquire(&file_lock);             // 获取文件锁
    bool ret = filesys_create(file, initial_size);  // 调用文件系统创建文件接口 filesys_create
    lock_release(&file_lock);             // 释放文件锁
    return ret;                           // 返回创建结果
}
```

**remove系统调用**：删除指定文件，即使文件已被打开也能删除，已打开的文件仍可继续访问直到关闭。

```c
static bool remove(const char *file)
{
    USER_ASSERT(is_valid_str(file));      // 验证文件名
    lock_acquire(&file_lock);             // 获取文件锁
    bool ret = filesys_remove(file);      // 移除文件目录项 调用 filesys_remove
    lock_release(&file_lock);             // 释放文件锁
    return ret;                           // 返回删除结果
}
```

**open系统调用**：打开文件并返回文件描述符。

```c
static int open(const char *file)
{
    USER_ASSERT(is_valid_str(file));      // 验证文件名
    
    lock_acquire(&file_lock);
    struct file *f = filesys_open(file);  // 打开文件 调用 filesys_open
    lock_release(&file_lock);
    
    if (f == NULL)
        return -1;                        // 打开失败返回 -1
    
    struct process *self = thread_current()->process;
    
    // 分配文件描述符结构
    struct open_file *open_file = malloc(sizeof(struct open_file));
    open_file->fd = self->fd++;           // 分配递增的文件描述符编号
    open_file->file = f;                  // 关联文件对象
    list_push_back(&self->files, &open_file->elem);  // 加入进程文件列表
    
    return open_file->fd;                 // 返回文件描述符
}
```

**filesize系统调用**：返回打开文件的大小，其在文件锁保护下获取文件长度信息。

```c
static int filesize(int fd)
{
    struct open_file *f = get_file_by_fd(fd);  // 通过文件描述符查找文件对象
    
    lock_acquire(&file_lock);             // 获取文件锁
    int ret = file_length(f->file);       // 获取文件长度 调用 file_length
    lock_release(&file_lock);             // 释放文件锁
    
    return ret;                           // 返回文件大小
}
```

**read系统调用**：从文件或标准输入读取数据，它区分标准输入和普通文件的不同处理方式。

```c
static int read(int fd, void *buffer, unsigned size)
{
    USER_ASSERT(is_user_mem(buffer, size));  // 验证缓冲区内存有效
    USER_ASSERT(fd != STDOUT_FILENO);        // 不能从标准输出读取
    
    if (fd == STDIN_FILENO)                  // 标准输入处理
    {
        uint8_t *c = buffer;
        for (unsigned i = 0; i != size; ++i)
            *c++ = input_getc();             // 逐个字符读取键盘输入
        return size;
    }
    
    struct open_file *f = get_file_by_fd(fd);  // 查找文件对象
    
    lock_acquire(&file_lock);                 // 获取文件锁
    int ret = file_read(f->file, buffer, size);  // 从文件读取数据 调用 file_read
    lock_release(&file_lock);                 // 释放文件锁
    
    return ret;                               // 返回实际读取字节数
}
```

**write系统调用**：向文件或标准输出写入数据，标准输出使用原子性写入确保输出完整性。

```c
static int write(int fd, const void *buffer, unsigned size)
{
    USER_ASSERT(is_user_mem(buffer, size));  // 验证缓冲区内存有效
    USER_ASSERT(fd != STDIN_FILENO);         // 不能向标准输入写入
    
    if (fd == STDOUT_FILENO)                 // 标准输出处理
    {
        putbuf((const char *)buffer, size);  // 原子性写入控制台，避免输出交错
        return size;
    }
    
    struct open_file *f = get_file_by_fd(fd);  // 查找文件对象
    
    lock_acquire(&file_lock);                 // 获取文件锁
    int ret = file_write(f->file, buffer, size);  // 向文件写入数据 调用 file_write
    lock_release(&file_lock);                 // 释放文件锁
    
    return ret;                               // 返回实际写入字节数
}
```

**seek系统调用**：改变文件的读写位置，它允许随机访问文件的不同部分。

```c
static void seek(int fd, unsigned position)
{
    struct open_file *f = get_file_by_fd(fd);  // 查找文件对象
    
    lock_acquire(&file_lock);             // 获取文件锁
    file_seek(f->file, position);         // 设置新的文件位置 调用 file_seek
    lock_release(&file_lock);             // 释放文件锁
}
```

**tell系统调用**：返回文件的当前读写位置。

```c
static unsigned tell(int fd)
{
    struct open_file *f = get_file_by_fd(fd);  // 查找文件对象
    
    lock_acquire(&file_lock);             // 获取文件锁
    int ret = file_tell(f->file);         // 获取当前文件位置 调用 file_tell
    lock_release(&file_lock);             // 释放文件锁
    
    return ret;                           // 返回当前位置
}
```

**close系统调用**：关闭文件描述符并释放相关资源。

```c
static void close(int fd)
{
    struct open_file *f = get_file_by_fd(fd);  // 查找文件对象
    
    lock_acquire(&file_lock);             // 获取文件锁
    file_close(f->file);                  // 关闭文件 调用 file_close
    lock_release(&file_lock);             // 释放文件锁
    
    list_remove(&f->elem);                // 从进程文件列表移除
    free(f);                              // 释放文件描述符结构内存
}
```

### 2.5 进程同步

在进程加载和等待过程中，进程和系统调用的关系需要通过同步机制来组织，以下将着重强调实现这种同步机制的关键变量和函数实现。

#### 2.5.1 加载同步

父进程需要等待子进程加载完成才能从`exec`返回正确的`pid`，我们通过在进程结构体中定义信号量`sema_load`以实现这种同步，定义请回顾：[2.1.1 数据结构](####2.1.1 数据结构)；

```c
// 在进程创建时初始化信号量
struct process *process_create(struct thread *t)
{
    // ... 其他初始化代码
    sema_init(&p->sema_load, 0);  // 加载信号量初始化为0 父进程将阻塞在此
    sema_init(&p->sema_wait, 0);  // 等待信号量初始化为0 父进程将阻塞在此
    // ...
}

// 父进程在exec中的同步等待
static pid_t exec(const char *cmd_line)
{
    // ... 创建子进程
    struct process *child = get_child(pid);
    sema_down(&child->sema_load);  // 等待子进程加载完成
    
    if (child->status == PROCESS_FAILED)
    {
        // 加载失败的处理
        sema_down(&child->sema_wait);  // 等待子进程完全退出
        palloc_free_page(child);
        return -1;
    }
    else
    {
        // 加载成功 返回pid
        return pid;
    }
}
```

在`start_process`函数中完善`load`函数加载后续处理，附带相关功能函数实现：

```c
/* A thread function that loads a user process and starts it
   running. */
static void start_process(void *file_name_)
{
  // ... 其他代码
  /* Load executable. */
  char *save_ptr;
  char *cmd = strtok_r(file_name, " ", &save_ptr);
  success = load(cmd, &if_.eip, &if_.esp);

  if (success)
  {
    if_.esp = arg_pass((esp_t)if_.esp, cmd, save_ptr);
    process_load_success(cmd);
  }

  /* Free file_name whether successed or failed. */
  palloc_free_page(file_name);

  if (!success)
  {
    process_load_fail();
    NOT_REACHED();
  }
  // ... 其他代码
}

// 子进程加载成功后的信号量操作
static void process_load_success(const char *cmd)
{
    struct process *self = thread_current()->process;
    self->status = PROCESS_NORMAL;
    self->file = filesys_open(cmd);
  	file_deny_write(self->file);
    sema_up(&self->sema_load);  // 唤醒父进程 告知加载成功
}

// 子进程加载失败后的信号量操作
static void process_load_fail(void)
{
    struct process *self = thread_current()->process;
    self->status = PROCESS_FAILED;
    sema_up(&self->sema_load);  // 唤醒父进程 告知加载失败
    thread_exit();  // 子进程退出
}
```

**加载流程：**

1. 父进程调用`exec`创建子进程后，立即在子进程的`sema_load`信号量上等待；
2. 子进程开始加载，如果加载成功，调用`process_load_success`，通过`sema_up`唤醒父进程；
3. 如果加载失败，调用`process_load_fail`，设置状态为`FAILED`后唤醒父进程；
4. 父进程被唤醒后检查子进程状态，如果是`FAILED`则进行清理并返回-1，如果是`NORMAL`则返回`pid`；

#### 2.5.2 等待同步

父进程调用`wait`时需要等待子进程退出并获取其退出状态，我们使用`sema_wait`信号量实现这种同步，定义请回顾：[2.1.1 数据结构](####2.1.1 数据结构)；

```c
// 父进程的wait实现
int process_wait(tid_t child_tid)
{
    // 查找子进程
    struct process *child = get_child(child_tid);
    if (child == NULL)
        return -1;  // 不是直接子进程
    
    sema_down(&child->sema_wait);  // 等待子进程退出
    
    // 清理资源
    list_remove(&child->elem);
    list_remove(&child->allelem);
    int exit_code = child->exit_code;
    palloc_free_page(child);
    
    return exit_code;  // 返回子进程的退出码
}

// 子进程退出时的信号量操作
void process_exit(void)
{
    struct process *self = thread_current()->process;
    // ... 其他清理工作
    sema_up(&self->sema_wait);  // 唤醒等待的父进程
}
```

**流程：**

1. 父进程调用`wait(pid)`时，在子进程的`sema_wait`信号量上等待；
2. 子进程在退出时（无论是正常退出还是异常退出），都会在`process_exit`中调用`sema_up(&self->sema_wait)`；
3. 父进程被唤醒，获取子进程的退出码，清理子进程资源，然后返回退出码；
4. 这种机制确保了父进程能够正确获取子进程的退出状态，无论子进程何时退出；

### 2.6 终止信息

该部分对应`pintos.pdf`中的 `3.3.2 Process Termination Messages` 要求。

`process_exit`函数处理进程退出的所有清理工作，在其中选择合适位置添加符合格式要求的输出语句：

```c
void process_exit(void)
{
    --process_num;
    
    struct thread *cur = thread_current();
    uint32_t *pd;
    
    /* 页目录清理 */
    pd = cur->pagedir;
    if (pd != NULL)
    {
        /* 输出终止信息 置于 pd!=NULL 下 保证针对用户进程 */
        printf("%s: exit(%d)\n", cur->name, cur->process->exit_code);
      
        cur->pagedir = NULL;
        pagedir_activate(NULL);
        pagedir_destroy(pd);
    }
    
    struct process *self = cur->process;
    
    self->thread = NULL;
    self->status = PROCESS_EXITED;
    
    /* 处理可执行文件写保护 */
    if (self->file != NULL)
    {
        file_allow_write(self->file);
        file_close(self->file);
    }
    
    /* 唤醒等待的父进程 */
    sema_up(&self->sema_wait);
}
```

### 2.7 防止写入

该部分对应官方文档中`3.3.5 Denying Writes to Executables`，可以利用`pintos/src/filesys/file.c`提供的函数`file_deny_write`、`file_allow_write`实现文件的写权限控制；具体实现只需要我们加载成功后`filesys_open`并`file_deny_write`自己的可执行文件，退出时`file_allow_write`并`file_close`即可；若加载失败，则退出时无需处理；

在进程加载成功后立即对可执行文件启用写保护：

```c
static void process_load_success(const char *cmd)
{
    struct process *self = thread_current()->process;
    
    self->status = PROCESS_NORMAL;
    self->file = filesys_open(cmd);
    file_deny_write(self->file);  /* 禁止写入 */
    
    sema_up(&self->sema_load);
}
```

进程退出时恢复写权限：
```c
if (self->file != NULL)
{
    file_allow_write(self->file);
    file_close(self->file);
}
```

### 2.8 收尾工作

完成这个Lab项目需要注意以下收尾或检察工作：

- 头文件依赖引用正确；

- 头文件不遗漏应有的函数签名；

- 补充完整`thread.c`中`thread_create`函数中涉及到的函数调用，请回顾：[2.1.2 初始化](####2.1.2 初始化)；

  ```c
  /* 创建用户进程并设置当前线程的 process 指针 */
  
  #ifdef USERPROG
    t->process = process_create(t);
    if (t->process == NULL)
      return TID_ERROR;
  #endif
  ```

- 完成`process.c`中的`process_create`函数，实现对`process`结构的初始化：

  ```c
  struct process *process_create(struct thread *t)
  {
    struct process *p = palloc_get_page(PAL_ZERO);
    if (p == NULL)
      return NULL;
  
    p->thread = t;
    p->pid = t->tid;
    p->status = PROCESS_LOADING;
    p->exit_code = -1;
  
    list_push_back(&all_list, &p->allelem);
    list_init(&p->children);
    p->parent = NULL;
  
    sema_init(&p->sema_load, 0);
    sema_init(&p->sema_wait, 0);
  
    list_init(&p->files);
    p->fd = 2;
  
    return p;
  }
  ```

- 在`process.c`中的`process_execute`函数中，当子进程创建成功后，对进程父子关系的数据结构进行维护：

  ```c
  if (thread_current()->tid != 1 && tid != TID_ERROR)
  {
    struct process *self = thread_current()->process;
    struct process *child = get_process(tid);
    child->parent = self;
    list_push_back(&self->children, &child->elem);
  }
  ```

- 补充完整`init.c`中`main`函数中对用户进程数据结构`all_list`的初始化，请回顾：[2.1.1 数据结构](####2.1.1 数据结构)；

  ```c
  #ifdef USERPROG
    process_init(); // 初始化用户进程列表
    exception_init();
    syscall_init();
  ```

- 着重注意一个关键同步操作的实现，具体请参考：[5.4 关键同步问题](###5.4 关键同步问题)；

## 三、全测试用例概览

### 3.1 参数传递测试

- **args-none**：测试无参数程序执行，验证基本的参数传递框架
- **args-single**：测试单个参数传递
- **args-multiple**：测试多个参数传递
- **args-many**：测试大量参数传递（验证参数数量限制处理）
- **args-dbl-space**：测试连续空格处理（验证`strtok_r`的正确使用）

这些测试验证了参数解析和栈帧构建的正确性，特别是对参数字符串的存储、指针数组的构建以及栈对齐的处理。

相关实现回顾：[2.2 参数传递](###2.2 参数传递)；

### 3.2 系统调用边界测试

- **sc-bad-sp**：测试无效栈指针（验证用户内存访问保护）
- **sc-bad-arg**：测试无效参数指针
- **sc-boundary**/-2/-3：测试边界条件，如PHYS_BASE附近的指针

这些测试验证了内存访问安全机制的健壮性，确保非法指针不会导致内核崩溃。

相关实现回顾：[2.3 安全访问](###2.3 安全访问)；

### 3.3 基本功能测试

- **halt**/**exit**：验证基本的进程控制功能
- **create-***系列：测试文件创建的各种边界条件
- **open-***/**close-***系列：测试文件打开关闭的完整功能
- **read-***/**write-***系列：测试I/O操作，包括标准输入输出

具体实现回顾：[2.4 系统调用](###2.4 系统调用)；

### 3.4 进程管理测试

- **exec-***系列：测试进程创建和参数传递
- **wait-***系列：测试进程等待和退出状态获取
- **multi-***系列：测试多进程并发和递归创建

特别是`multi-oom`测试验证了在内存不足情况下的健壮性，我们的实现通过限制最大进程数（`PROCESS_NUM_LIMIT = 32`）避免了资源耗尽。

过程分析参见：[4.1 用户程序加载过程分析](###4.1 用户程序加载过程分析)；

### 3.5 文件系统测试

这些测试验证了文件系统操作的完整性和并发安全性，我们的文件锁机制确保了多进程访问文件系统时的正确性。

具体实现回顾：[2.4.3 文件系统调用](####2.4.3 文件系统调用)；

### 3.6 安全性测试

- **rox-simple**/**rox-child**/**rox-multichild**：验证执行中文件写保护功能

这些测试确保正在执行的程序文件不能被修改，防止代码在运行时被篡改。

具体实现回顾：[2.7 防止写入](###2.7 防止写入)；

### 3.7 错误处理测试

- **bad-read**/**bad-write**/**bad-jump**等：测试各种非法操作的处理

我们的实现通过统一的用户内存验证机制，能够正确捕获这些错误并终止违规进程，而不影响内核稳定性。

## 四、调用流程分析

### 4.1 用户程序加载过程分析

#### 4.1.1 创建新进程的入口

`process_execute`：启动新线程运行用户程序，建立父子进程关系，返回新进程的线程ID（TID）或错误。

```c
tid_t process_execute(const char *file_name)
```
执行步骤：

1. **进程数检查**：若已达`PROCESS_NUM_LIMIT`，直接返回`TID_ERROR`。
2. **进程数计数**：`process_num++`（全局进程数加1）。
3. **文件名防竞态复制**：
   - 分配`fn_copy0`：避免`strtok_r`修改原`const char *file_name`（`strtok_r`会修改输入字符串）；
   - 分配`fn_copy1`：避免调用者释放`file_name`导致后续`load`函数访问无效内存（新线程可能异步执行，存在竞态）；
   - 若任一复制失败，释放已分配页并返回错误。
4. **创建新线程**：
   - 用`strtok_r`分割`fn_copy0`取命令名`cmd`（分割空格，仅保留可执行文件名）；
   - 调用`thread_create(cmd, PRI_DEFAULT, start_process, fn_copy1)`：
     - 线程入口函数为`start_process`，参数为`fn_copy1`（复制后的文件名）；
     - 若线程创建失败，释放`fn_copy1`。
5. **清理临时内存**：释放`fn_copy0`（`fn_copy1`由`start_process`最终释放）。
6. **建立父子进程关系**：
   - 若当前线程非主线程（`tid!=1`）且新线程创建成功，将新进程（`child`）的父进程设为当前进程（`self`），并把`child`加入`self`的子进程列表。
7. **返回结果**：返回新线程的TID（或`TID_ERROR`）。

#### 4.1.2 创建内核线程并关联进程

`thread_create`：分配线程结构体，初始化栈帧（为线程切换做准备），创建进程结构体，将线程加入就绪队列。

```c
tid_t thread_create(const char *name, int priority, thread_func *function, void *aux)
```
执行步骤：

1. **参数校验**：断言`function`非空（必须指定线程入口）。
2. **分配线程结构体**：调用`palloc_get_page(PAL_ZERO)`分配页并清零，失败则返回`TID_ERROR`。
3. **线程初始化**：
   - `init_thread`初始化线程名、优先级；
   - `allocate_tid()`分配唯一TID，赋值给`t->tid`；
   - 自定义字段`block_check=0`（用于阻塞检查）。
4. **构建内核栈帧**（关键：线程切换后能执行到`start_process`）：
   - `kernel_thread_frame`（kf）：保存目标函数`function`（`start_process`）和参数`aux`（`fn_copy1`）；
   - `switch_entry_frame`（ef）：`eip`指向`kernel_thread`（内核线程入口，负责调用`function`）；
   - `switch_threads_frame`（sf）：`eip`指向`switch_entry`（线程切换入口），`ebp=0`；
   - 栈帧层级：`switch_threads_frame → switch_entry_frame → kernel_thread_frame`，线程切换后依次执行`switch_entry → kernel_thread → start_process`。
5. **创建进程结构体**（USERPROG模式下）：
   - 调用`process_create(t)`为线程创建关联的`struct process`，赋值给`t->process`；
   - 若创建失败，返回`TID_ERROR`。
6. **加入就绪队列**：`thread_unblock(t)`将线程加入调度器的运行队列。
7. **优先级调度优化**：若当前线程优先级低于新线程，调用`thread_yield()`主动让出CPU（让新线程优先执行）。
8. **返回结果**：返回新线程的TID。

#### 4.1.3 初始化进程结构体

`process_create`：为线程创建进程结构体，初始化进程资源（列表、信号量、文件描述符等）。

```c
struct process *process_create(struct thread *t)
```
执行步骤：

1. **分配进程结构体**：`palloc_get_page(PAL_ZERO)`分配页并清零，失败返回`NULL`。
2. **初始化进程字段**：
   - 关联线程：`p->thread = t`，`p->pid = t->tid`（进程ID复用线程TID）；
   - 初始状态：`PROCESS_LOADING`（加载中），退出码`-1`；
   - 全局进程列表：加入`all_list`；
   - 子进程列表：`list_init(&p->children)`，父进程`parent=NULL`；
   - 信号量初始化：`sema_load`（等待加载完成）、`sema_wait`（等待进程退出），初始值均为0；
   - 文件资源：初始化文件列表`files`，文件描述符`fd=2`（0=标准输入，1=标准输出）。
3. **返回结果**：返回初始化后的进程结构体。

#### 4.1.4 新线程被调度执行

线程被`thread_unblock`加入就绪队列后，调度器会在合适时机切换到该线程，执行栈帧链最终进入`start_process`。

`start_process(void *file_name_)`执行步骤：

1. **参数解析**：取出`file_name`（即`fn_copy1`，复制后的可执行文件名）。
2. **初始化用户态中断帧**（`struct intr_frame if_`）：
   - 段寄存器：`gs/fs/es/ds/ss`设为用户数据段`SEL_UDSEG`，`cs`设为用户代码段`SEL_UCSEG`；
   - 标志位：`eflags = FLAG_IF | FLAG_MBS`（开中断+保护模式）；
   - 该中断帧模拟“从中断返回用户态”的上下文，最终通过`intr_exit`进入用户程序。
3. **加载可执行文件**：
   - 分割`file_name`取`cmd`（可执行文件名）；
   - 调用`load(cmd, &if_.eip, &if_.esp)`：加载ELF文件，成功则设置`if_.eip`（用户程序入口）和`if_.esp`（用户栈指针）。
4. **加载成功处理**：
   - 调用`arg_pass`：将命令行参数压入用户栈，更新`if_.esp`；
   - 调用`process_load_success(cmd)`：
     - 进程状态设为`PROCESS_NORMAL`；
     - 打开可执行文件并`file_deny_write`（禁止写，防止被修改）；
     - `sema_up(&self->sema_load)`：唤醒等待加载完成的线程。
5. **资源清理（无论成败）**：释放`file_name`（`fn_copy1`）。
6. **加载失败处理**：
   - 调用`process_load_fail()`：
     - 进程状态设为`PROCESS_FAILED`；
     - `sema_up(&self->sema_load)`：唤醒等待加载的线程；
     - 调用`thread_exit()`退出线程。
7. **执行用户程序**：
   - 汇编代码：将`%esp`指向中断帧`if_`，跳转到`intr_exit`（汇编函数）；
   - `intr_exit`会恢复中断帧的寄存器（`cs/eip/eflags`等），从内核态切换到用户态，执行`if_.eip`（ELF入口）的用户代码。

#### 4.1.5 加载ELF可执行文件到用户地址空间

`load`：解析ELF文件，加载代码/数据段到用户虚拟地址空间，设置用户栈和程序入口。

```c
bool load(const char *file_name, void (**eip)(void), void **esp)
```
执行步骤：

1. **页目录初始化**：
   - 调用`pagedir_create()`为当前线程创建页目录（`t->pagedir`），失败则跳转到`done`；
   - 调用`process_activate()`：激活当前页目录（切换CR3寄存器），更新TSS（设置内核栈，处理中断时用）。
2. **打开可执行文件**：`filesys_open(file_name)`，失败则打印错误并跳转到`done`。
3. **验证ELF头**：
   - 读取ELF头`ehdr`，检查魔数（`\177ELF`）、类型（可执行文件）、机器架构（x86）、版本等，无效则跳转到`done`。
4. **加载ELF段（LOAD段）**：
   - 遍历ELF程序头`phdr`，仅处理`PT_LOAD`段（可加载段）；
   - 调用`validate_segment`校验段合法性：
     - 偏移/虚拟地址页内偏移一致；
     - 段在用户地址空间（非内核区）；
     - 不映射0页（防止空指针攻击内核）；
   - 对合法段，计算`read_bytes`（从文件读取的字节数）、`zero_bytes`（需要清零的字节数），调用`load_segment`将段加载到用户虚拟地址；
   - 加载失败则跳转到`done`。
5. **设置用户栈**：调用`setup_stack(esp)`分配用户栈页并映射，失败则跳转到`done`。
6. **设置程序入口**：`*eip = ehdr.e_entry`（ELF文件的入口地址）。
7. **清理与返回**：关闭文件，返回加载结果（`success`）。

关键辅助函数：

- `validate_segment`：校验LOAD段的合法性，防止非法地址/越界；
- `process_activate`：切换到当前进程的页目录，更新TSS（内核栈）；
- `load_segment`：分配物理页，调用`install_page`映射用户虚拟页到物理页，将文件数据写入页并清零剩余部分。

#### 4.1.6 处理命令行参数并压入用户栈

`arg_pass`：按照约定，将`argc/argv`压入用户栈，保证栈对齐。

```c
static void *arg_pass(esp_t esp, char *cmd, char *save_ptr)
```
执行步骤：

1. **分割参数并压栈**：遍历所有参数（`cmd`及后续参数），逐个将参数字符串压入用户栈（`esp`递减），保存参数指针到`arg_ptrs`；
2. **参数收尾**：`arg_ptrs`最后添加`NULL`（符合C语言`argv`规范），计算`argc`（参数个数）；
3. **栈对齐**：调整`esp`到4字节边界（x86要求栈对齐）；
4. **压入argv数组**：将`arg_ptrs`（argv数组）压入栈；
5. **压入argv/argc**：依次压入`argv`指针、`argc`值；
6. **压入假返回地址**：压入`NULL`（模拟函数调用的返回地址，用户程序入口无需返回）；
7. **返回新栈指针**：返回调整后的`esp`（用户程序入口的栈指针）。

#### 4.1.7 加载失败与进程退出处理

执行步骤：

1. `process_load_fail()`（加载失败）

   - 设置进程状态为`PROCESS_FAILED`；

   - `sema_up(&self->sema_load)`：唤醒等待加载完成的线程；

   - 调用`thread_exit()`退出线程。


2. `thread_exit()`（线程退出）

   - 调用`process_exit()`清理进程资源；

   - 关中断，将线程从全局列表移除，设置状态为`THREAD_DYING`；

   - 调用`schedule()`调度新线程（当前线程会被后续调度器清理）。

3. `process_exit()`（进程资源清理）

   - 全局进程数`process_num--`；
     - 销毁页目录：
       - 清空`thread->pagedir`（防止中断切换回无效页目录）；
       - 激活内核页目录（`pagedir_activate(NULL)`）；
       - 调用`pagedir_destroy`释放页目录；


   - 进程状态设为`PROCESS_EXITED`；

   - 清理文件资源：打开写权限并关闭进程关联的可执行文件；

   - `sema_up(&self->sema_wait)`：唤醒等待进程退出的线程（如`wait`系统调用）。

#### 4.1.8 成功执行用户程序

`start_process`的汇编代码将`%esp`指向中断帧`if_`，跳转到`intr_exit`（汇编函数）：

```asm
"movl %0, %%esp; \
 jmp intr_exit"
```
- `intr_exit`会恢复中断帧的寄存器（`cs`/`eip`/`eflags`等），从内核态切换到用户态；
- 执行`if_.eip`（ELF入口地址）的用户代码，正式进入用户程序执行阶段。

### 4.2 系统调用过程分析

#### 4.2.1 用户态下系统调用的发起

用户程序通过封装好的函数（如`exit`、`write`等）发起系统调用，这些函数通过宏定义（`syscall0`~`syscall3`）完成参数传递和中断触发。

1. **系统调用宏定义（`syscall0`~`syscall3`）** 
   源码中定义了针对不同参数数量的宏（0~3个参数），用于标准化系统调用的触发流程。以`syscall1`（1个参数）为例：
   
   ```c
   #define syscall1(NUMBER, ARG0)                                   \
   ({                                                              \
     int retval;                                                   \
     asm volatile                                                  \
       ("pushl %[arg0]; pushl %[number]; int $0x30; addl $8, %%esp" \
          : "=a" (retval)                                          \
          : [number] "i" (NUMBER), [arg0] "g" (ARG0)               \
          : "memory");                                             \
     retval;                                                       \
   })
   ```
   - 功能：将系统调用号（`NUMBER`）和参数（`ARG0`）按顺序压入用户栈（栈是“先入后出”的，因此参数压栈顺序与传递顺序相反）。
   - 触发中断：执行`int $0x30`指令，触发软中断，CPU从用户态切换到内核态，并跳转到中断向量表中`0x30`对应的处理函数。
   - 清理栈空间：中断返回后，通过`addl $8, %%esp`调整栈指针，释放压入的参数和系统调用号（8字节=4字节参数+4字节调用号）。
   - 返回值：通过`"=a" (retval)`将返回值存入`eax`寄存器，最终返回给用户程序。


2. **用户态封装函数** 
   用户程序调用的`exit`、`write`等函数本质是对上述宏的封装，例如：
   
   ```c
   void exit(int status) {
     syscall1(SYS_EXIT, status);  // 调用syscall1宏，传递系统调用号SYS_EXIT和参数status
     NOT_REACHED();  // 系统调用不会返回，标记为不可达
   }
   ```
   这些函数将用户传入的参数转换为宏所需的格式，并指定对应的系统调用号（如`SYS_EXIT`、`SYS_WRITE`，定义在`syscall-nr.h`中）。

#### 4.2.2 内核态的中断处理与参数解析

中断触发后，CPU进入内核态，执行`syscall_init`注册的`syscall_handler`函数（中断处理入口）。

1. **中断处理函数初始化** 
   `syscall_init`函数通过`intr_register_int`注册中断向量`0x30`的处理函数为`syscall_handler`，并初始化文件操作锁（`file_lock`）用于同步：
   
   ```c
   void syscall_init(void) {
     intr_register_int(0x30, 3, INTR_ON, syscall_handler, "syscall");
     lock_init(&file_lock);
   }
   ```


2. **`syscall_handler`：系统调用分发核心** 
   该函数负责从用户栈中提取系统调用号和参数，验证合法性，并分发到对应的内核处理函数。

   - **步骤1：提取用户栈中的参数** 
     用户态的栈指针（`f->esp`，`intr_frame`结构体中保存的用户态栈指针）指向系统调用号和参数的位置。代码通过`args`数组提取栈中的数据：
     
     ```c
     void *args[4];
     for (size_t i = 0; i != 4; ++i)
       args[i] = f->esp + i * sizeof(void *);  // args[0]是系统调用号，args[1..3]是参数
     int syscall_num = *(int *)args[0];  // 获取系统调用号
     ```
     
   - **步骤2：参数合法性验证**  
     为防止用户程序访问内核地址空间或非法内存，需验证参数的有效性：
     - `is_valid_ptr`：检查指针是否为非空、属于用户地址空间（`is_user_vaddr`）且已映射到物理内存（`pagedir_get_page`）。
     - `is_user_mem`：检查一段内存区间（如缓冲区）是否全部合法。
     - `is_valid_str`：检查字符串是否以`\0`结尾且所有字符都在合法用户内存中。  
     例如，对`SYS_WRITE`的验证确保其参数（文件描述符、缓冲区、大小）的内存地址合法：
     ```c
     case SYS_WRITE:
       USER_ASSERT(is_user_mem(args[3], sizeof(void *)));  // 验证size参数地址
       USER_ASSERT(is_user_mem(args[2], sizeof(void *)));  // 验证buffer参数地址
       USER_ASSERT(is_user_mem(args[1], sizeof(void *)));  // 验证fd参数地址
     ```
   
   - **步骤3：分发到具体处理函数** 
     根据`syscall_num`（系统调用号）跳转到对应的内核处理函数，并将结果存入`f->eax`（用户态的`eax`寄存器，用于返回值）：
     
     ```c
     switch (syscall_num) {
       case SYS_EXIT:
         exit(*(int *)args[1]);  // 调用内核的exit函数
         break;
       case SYS_WRITE:
         f->eax = write(*(int *)args[1], *(const void **)args[2], *(unsigned *)args[3]);
         break;
       // 其他系统调用...
     }
     ```

#### 4.2.3 内核态系统调用的具体执行

内核处理函数（如`exit`、`write`、`read`等）实现系统调用的核心逻辑，以下是典型例子：

1. **`exit`：进程退出**  
   ```c
   static void exit(int status) {
     struct process *self = thread_current()->process;
     // 关闭所有打开的文件
     while (!list_empty(&self->files)) {
       struct open_file *f = list_entry(list_back(&self->files), struct open_file, elem);
       close(f->fd);
     }
     self->exit_code = status;  // 保存退出状态
     thread_exit();  // 终止当前线程
   }
   ```
   功能：关闭进程所有打开的文件，记录退出状态，最终终止线程。


2. **`write`：写入数据**  
   ```c
   static int write(int fd, const void *buffer, unsigned size) {
     USER_ASSERT(is_user_mem(buffer, size));  // 验证缓冲区合法性
     USER_ASSERT(fd != STDIN_FILENO);  // 禁止向标准输入写数据
   
     if (fd == STDOUT_FILENO) {  // 标准输出（控制台）
       putbuf((const char *)buffer, size);  // 调用控制台输出函数
       return size;
     }
   
     // 写入文件
     struct open_file *f = get_file_by_fd(fd);  // 通过fd查找打开的文件
     lock_acquire(&file_lock);  // 加锁保证同步
     int ret = file_write(f->file, buffer, size);  // 调用文件系统接口
     lock_release(&file_lock);
     return ret;
   }
   ```
   功能：区分控制台输出（`STDOUT_FILENO`）和文件写入，文件操作通过加锁保证多进程安全。


3. **`exec`：加载并执行程序**  
   ```c
   static pid_t exec(const char *cmd_line) {
     USER_ASSERT(is_valid_str(cmd_line));  // 验证命令行字符串合法性
   
     lock_acquire(&file_lock);
     pid_t pid = process_execute(cmd_line);  // 创建子进程并加载程序
     lock_release(&file_lock);
   
     if (pid == TID_ERROR) return -1;
   
     struct process *child = get_child(pid);
     sema_down(&child->sema_load);  // 等待子进程加载完成
   
     if (child->status == PROCESS_FAILED) {  // 加载失败
       sema_down(&child->sema_wait);
       palloc_free_page(child);
       return -1;
     }
     return pid;
   }
   ```
   功能：创建子进程并加载可执行程序，通过信号量（`sema_load`）同步父进程和子进程，确保父进程等待子进程加载完成后再返回。

#### 4.2.4 返回用户态

内核处理函数执行完毕后，结果被存入`intr_frame`的`eax`字段（如`f->eax = ...`）。中断返回时，CPU从内核态切换回用户态，用户程序从`eax`寄存器获取系统调用的返回值，继续执行后续逻辑。

## 五、设计优化

### 5.1 进程数限制

为了避免资源耗尽（特别是在`multi-oom`测试中），我们设置了进程数上限：
```c
enum
{
    PROCESS_NUM_LIMIT = 32
};
```

这个限制既保证了系统的稳定性，又足够支持大多数测试用例。

### 5.2 自建断言

使用`USER_ASSERT`宏统一处理用户空间错误，如果不符合断言将直接返回-1并退出：
```c
#define USER_ASSERT(CONDITION) \
    if (CONDITION) {} else { exit(-1); }
```

这种设计简化了错误处理代码，确保了一致的错误行为；具体应用见章节：[2.4.1 处理程序](####2.4.1 处理程序)

### 5.3 栈指针联合类型

栈指针的地址值对应的类型会随时变化，并且地址的增减单位大小，即其指向类型的大小，也会随之变化；

因此我们使用`union`类型处理栈指针，避免了类型转换，只需要定义其联合的解释类型即可：

```c
typedef union
{
    void *vp;
    char *cp;
    unsigned u;
    char **cpp;
    char ***cppp;
    int *ip;
    ret_addr_t *rap;
} esp_t;
```

具体应用参见：[2.2.2 栈帧构建](####2.2.2 栈帧构建)

### 5.4 关键同步问题

在系统启动的早期阶段，内核需要完成一系列关键初始化工作，包括硬件设备初始化、中断控制器设置、文件系统加载等。如果在这个阶段允许线程调度器随意进行线程切换，可能会导致严重问题：线程可能尝试访问尚未初始化的数据结构，或者中断处理例程可能在不恰当的时候被调用。

在项目二中，我们引入了一个关键的全局变量`ready_to_run`，这个变量用于控制系统在初始化阶段是否允许线程调度器执行线程切换。这个设计决策深刻影响了系统启动过程的稳定性和线程调度的正确性。

```c
// 在init.h中声明全局变量
extern bool ready_to_run;  /* 标志系统是否已准备好进行线程调度 */

// 在init.c中定义和初始化
bool ready_to_run = false;  /* 初始化为false，表示系统未准备好 */

// 在main函数开始时设置为false
int main(void)
{
    ready_to_run = false;  // 明确初始化为false
    
    // ... 各种初始化代码
    
    // 当所有关键初始化完成后，设置为true
    ready_to_run = true;
    
    // ... 后续代码
}
```

ready_to_run变量的主要应用场景是在信号量的up操作中，用于控制是否在释放信号量后立即进行线程切换：

```c
void sema_up(struct semaphore *sema)
{
		// ... sema_up 的实现
    sema->value++;
    intr_set_level(old_level);
    
    // 关键修改：只有在系统准备好且不在中断上下文中才调用 thread_yield
    if (ready_to_run && !intr_context())
        thread_yield();
}
```

ready_to_run变量在系统启动过程中被设置为真：

```c
// 在main函数开始执行用户任务前设置为true
run_task(char **argv)
{
    const char *task = argv[1];
    printf("Executing '%s':\n", task);
    ready_to_run = true;  // 此时系统已完全初始化，可以安全调度
#ifdef USERPROG
    process_wait(process_execute(task));
#endif
}
```

在引入该变量之前，我们甚至无法通过任何测试；经过恰当设计之后才得以通过全部测试。

## 六、实验总结

通过本项目，我完整实现了Pintos操作系统的用户程序支持功能，包括：

1. **参数传递机制**：正确解析命令行参数并按照标准调用约定构建栈帧；
2. **内存保护机制**：实现了完整的用户内存访问验证，防止非法访问导致内核崩溃；
3. **系统调用框架**：实现了13个关键系统调用，提供了进程控制、文件操作等基本服务；
4. **进程管理**：实现了完整的进程生命周期管理，包括创建、等待、退出和资源回收；
5. **同步机制**：使用信号量实现了进程间的正确同步；
6. **安全性**：实现了执行中文件写保护，确保系统安全性；

本项目最大的挑战在于正确处理进程间的同步关系和资源管理，特别是在`exec`和`wait`系统调用的实现中，需要仔细设计信号量的使用时机，避免竞争条件和资源泄漏。通过合理的数据结构设计和同步原语使用，最终实现了正确且高效的进程管理机制。

在整个实现过程中，我深入理解了操作系统如何管理用户进程、如何处理系统调用、如何保护内核安全等重要概念，这些知识对理解操作系统的工作原理具有重要意义。