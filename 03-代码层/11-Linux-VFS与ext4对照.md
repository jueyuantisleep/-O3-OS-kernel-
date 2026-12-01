# 11 Linux VFS / ext4 对照表

## 一句话结论

读完 xv6 再看 Linux，只找三样：**多出来的缓存层（dentry/inode/page）、多出来的并发结构（per-inode/per-sb 锁与 journal 事务）、以及"日志换了实现但语义没变"**。

## 机制

### 结构对照

| 概念 | xv6 | Linux |
| --- | --- | --- |
| 超级块 | `struct superblock`（磁盘上） | `struct super_block`（内存）+ `ext4_super_block`（磁盘） |
| inode | `struct dinode`（64B，磁盘）/ `struct inode`（内存） | `struct inode`（内存，含 `i_mapping`/`i_op`）+ ext4 磁盘 inode |
| 目录项 | `struct dirent`（16B，名字 + inum） | `struct dentry`（dcache）+ 磁盘上的 `ext4_dir_entry_2` |
| 打开文件 | `struct file`（type/ref/off） | `struct file`（`f_op`/`f_pos`/`f_flags`） |
| 块映射 | `bmap`（直接 + 单级间接） | extent 树（`ext4_extent_header`）+ `iomap` |
| 日志 | `log.c`（30 块，单事务，全局锁） | jbd2（可多事务、每 fs 一个 journal、checkpoint） |
| 缓存 | 仅 30 块 buffer cache | dcache + inode cache + page cache + buffer_head（残留） |
| 锁 | 全局 `log.lock` + inode sleeplock | `inode->i_rwsem`、`i_lock`、`s_inode_list_lock`、per-cpu 计数器 |
| 崩溃恢复 | `recover_from_log`（十几行） | `jbd2_journal_recover` + fsck 兜底 |
| 权限 | owner + 9 bit | owner/group/other + ACL + capability + SELinux |

### 三处"语义相同、实现天差地别"

1. **log_write → jbd2 事务**：xv6 一个事务包住整个系统调用；Linux 允许并发事务、检查点（checkpoint）把日志内容回写原位，还有 `fast commit`（ext4 的一个优化，把小的元数据变更走更短的路径）。
2. **bmap → extent 树**：xv6 靠指针跳转，Linux 靠一棵 B 树描述"逻辑块 → 物理块"，大文件只需几个节点。
3. **buffer cache → page cache**：xv6 缓存的是"磁盘块"，Linux 缓存的是"文件页"，块只是页落盘时的形态。这也是为什么 Linux 的 `mmap` 与 `read` 能共享数据，而 xv6 根本做不到。

### 写入路径对照（同一件事的两种写法）

```
xv6：  filewrite → bread(数据块) → 改 → log_write → commit → bwrite（同步落盘）
Linux：write → generic_perform_write（改 page cache 页、标脏） → 返回
        之后：wb_workfn → ext4_writepages（延迟分配） → jbd2 提交 → bio → 设备
```

差别在**返回时刻**：xv6 返回时数据已经在盘上（语义接近同步）；Linux 返回时数据只在内存（快，但需 `fsync` 才持久）。**"谁更快、谁更安全"的答案完全由这一点决定。**

## 代码入口

- `include/linux/fs.h`：四个核心结构与 ops
- `fs/namei.c`：路径解析；`fs/dcache.c`：dcache；`fs/inode.c`：inode 缓存
- `fs/ext4/`：`file.c`（写入口）、`inode.c`（`ext4_writepages`）、`extents.c`、`mballoc.c`、`namei.c`、`super.c`
- `fs/jbd2/`：`journal.c`、`commit.c`、`recovery.c`
- `mm/filemap.c`：page cache 的读写入口

## 自检问题

1. dcache 与 inode cache 分别省掉哪次磁盘访问？命中 `open` 还要读盘吗？
2. xv6 的 buffer cache 与 Linux 的 page cache，缓存对象有什么本质不同？
3. jbd2 的 checkpoint 在做什么？不做会怎样？
4. 为什么 xv6 的 `write` 返回即落盘，而 Linux 不是？这个差异对应用意味着什么？
5. ext4 的 extent 树在大文件与小文件上的表现差异？为什么小文件可能更差？

## 我的补充

<!-- 挑一行深挖：比如 jbd2 的提交五步 vs xv6 的 commit 五步 -->
