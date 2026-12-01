# 13 实验：fsync 与崩溃一致性实测

## 目的

用数据证明三条：**`write` 不落盘**、**`fsync` 很贵但必要**、**崩溃后能丢的正是你没 fsync 的那部分**。

⚠️ **务必在虚拟机里做**，崩溃环节要能随时销毁快照。

## 步骤

**1. 量化 fsync 的代价**

```bash
# 每次写都 fsync vs 批量写后一次 fsync
fio --name=a --filename=/tmp/t1 --rw=write --bs=4k --size=64M --fsync=1   --ioengine=sync
fio --name=b --filename=/tmp/t2 --rw=write --bs=4k --size=64M --fsync=0   --ioengine=sync
```

记录 IOPS 与 `clat`（完成延迟）分别差多少倍。

**2. 观测"write 之后、fsync 之前"的磁盘状态**

```bash
dd if=/dev/zero of=/tmp/x bs=1M count=50 oflag=direct status=progress   # 对照 O_DIRECT
sync; echo 3 > /proc/sys/vm/drop_caches                                  # 清缓存
```

用 `iostat -x 1` 同时观察 `w/s`（写请求数）与 `wkB/s`：**普通 `write` 会先只涨内存（`/proc/meminfo` 的 `Dirty`），落盘延后**。

**3. 无人机崩溃实验（VM 快照法）**

```c
/* crash.c：写 10 个文件，每次 write 后不 fsync，最后打印 done */
```

流程：

1. 拍快照 A。
2. 运行程序，等它打印 `done` 后**立刻在 VM 里强制断电**（`virsh destroy` 或虚拟化平台的强制关机）。
3. 重启，检查 10 个文件的内容：**部分文件为空或长度不完整** —— 这就是"write 成功但没落盘"。
4. 恢复快照 A，把程序改成"每次 write 后 fsync"，重复：全部文件内容完整。

**5. 用 dm-flakey 模拟设备层错误（进阶）**

```bash
sudo dmsetup create flakey --table "0 2097152 flakey /dev/sdX 0 10"
```
让设备在指定时段返回错误，观察 `fsync` 的错误返回与文件系统反应（是否需要 `fsck`）。

## 要看到什么

- `fsync=1` 时 IOPS 掉一个数量级（受设备写缓存与屏障特性影响，NVMe 上差距小于机械盘）。
- 掉电后：**未 fsync 的文件可能 0 字节、可能部分写、也可能完好**（取决于回写时机，不确定性正是要点）。
- fsync 过的文件 100% 完好。
- 目录未 fsync 时，可能出现"文件内容在但名字不在"或相反。

## 要写下的结论

1. `fsync=1` 与 `fsync=0` 的 IOPS、平均延迟各差多少倍？为什么差这么多？
2. 掉电后 10 个文件的状态分布，和"回写是随机时机"这个事实如何对上？
3. `rename` + `fsync(目录)` 的两步为什么缺一不可？只做前者会怎样？
4. `O_DIRECT` 写入是否等价于 fsync？为什么？

## 常见坑

- 虚拟机的虚拟磁盘可能有自己的缓存层（`cache=writeback` 时"掉电"未必真的丢数据），要设成 `cache=none` 才能得到真实结果。
- 别在宿主真机上断电。
- `drop_caches` 只清干净页，脏页不会被清掉，别拿它当"模拟掉电"。
- `fio` 的 `--fsync=1` 是按 **每个 IO** 刷，粒度与应用的"每 N 条刷一次"不同。

## 我的补充

<!-- 贴 fio 两组数据 + 掉电后文件状态表 -->
