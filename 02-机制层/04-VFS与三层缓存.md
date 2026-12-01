# 04 VFS 与三层缓存

## 一句话结论

VFS 是**"用一组函数指针把各种文件系统抽象成同一种对象"**。它带来三样东西：统一的系统调用语义、可插拔的文件系统、以及三层缓存（dentry / inode / page）——**缓存是性能的全部来源，也是正确性风险的全部来源**。

## 机制

### 四个核心对象

| 对象 | 生命周期 | 一份还是多份 | 缓存位置 |
| --- | --- | --- | --- |
| `super_block` | 挂载期间 | 每个挂载一份（同一设备多次挂载可共享） | 内存中常驻 |
| `inode` | 有引用或缓存时 | **每个文件一份**（跨进程共享） | inode cache（哈希 + LRU） |
| `dentry` | 路径被解析后 | 每个"路径分量"一份 | dcache |
| `struct file` | `open` 到 `close` | **每次 `open` 一份** | 文件表（进程 fd 表指向它） |

**最容易搞错的点**：`inode` 是共享的，`file` 不是。两个进程 `open` 同一个文件，得到两个 `file`（各自的偏移、各自的 flags），但指向同一个 `inode`。`fork` 之后父子共享同一个 `file`，所以**共享文件偏移**——这是 `fork` 后读写位置互相影响的根因。

### 四组操作向量

`super_operations`（分配 inode、同步、卸载）、`inode_operations`（lookup、create、link、mkdir、setattr）、`file_operations`（read、write、mmap、fsync、ioctl）、`dentry_operations`。VFS 调这些钩子，具体文件系统只实现自己关心的。

所以"ext4 的 write 实现在哪"的答案是：先到 `fs/ext4/file.c` 的 `ext4_file_write_iter`，最终落到 `iomap` 或 `buffer_head` 路径——**没有一层是"写磁盘"，全是"改内存里的页，然后等回写"**。

### 三层缓存的分工

1. **dcache**：把"路径分量名 → dentry"记住，避免每次 `open` 都读目录块。命中率高时，`open` 几乎不碰磁盘。
2. **inode cache**：把元数据留在内存（`i_state`、`i_mapping`），`stat` 基本不碰磁盘。
3. **page cache**：文件数据唯一副本（O2 已讲）。**读也走它，写也走它**。

一致性靠什么：`address_space`（`i_mapping`）把 inode 与 page cache 绑在一起；`mmap` 与 `read` 共享同一批页，所以"读到旧数据"这类问题在 Linux 上很少见（除非用了 `O_DIRECT` 或跨机共享）。

### `O_DIRECT` 是逃生口，不是加速器

它绕过 page cache，直接在用户缓冲区与块设备之间传数据。代价：

- 要求缓冲区对齐、长度对齐（通常 512B 或 4KB 对齐）。
- 失去 readahead 与写合并，小 IO 性能反而更差。
- **与缓冲 IO 混用不保证一致性**（同一文件两条路径，缓存与磁盘可能不同步）。

数据库之所以偏爱 `O_DIRECT`，是因为它们有自己的缓存与一致性策略，不想被内核再缓存一遍（双重缓存浪费内存）。

### `file` 与 `inode` 的引用计数

- `file` 由 fd 表持有，`close` 减一，归零才调 `release`（ext4 在此处提交未完成写）。
- `inode` 由 dentry、打开的文件、缓存共同持有；`i_count` 归零才可能被回收。
- **软链接/挂载/硬链接都只是"多一个指针"，不改变数据**，这正是引用计数模型的直接结果。

## 代码入口

- Linux：`include/linux/fs.h`（四个结构 + ops）、`fs/namei.c`（`path_lookupat`、`walk_component`）、`fs/dcache.c`（`d_lookup`、`dput`）、`fs/inode.c`（`iget`、`iput`）、`mm/filemap.c`（`generic_file_read_iter`）
- xv6：`kernel/file.c`（`filealloc`/`filedup`/`fileread`）；**xv6 只有 buffer cache，没有 dentry/inode/page 三层缓存**

## 自检问题

1. 两个进程 `open` 同一文件，哪些结构共享？`lseek` 会互相影响吗？
2. `fork` 之后父子共享文件偏移，为什么？怎么避免（提示：`O_CLOEXEC` 与重新 `open`）？
3. dcache 命中时，`open("a/b/c")` 还需要读磁盘吗？什么情况必须读？
4. `O_DIRECT` 与 buffered IO 混用为什么危险？
5. `close` 返回成功后，数据一定落盘了吗？

## 我的补充

<!-- 用 strace -e trace=openat,close 走一次深路径，数数命中了几次磁盘 -->
