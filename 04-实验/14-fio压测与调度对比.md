# 14 实验：fio 压测与 I/O 调度对比

## 目的

建立"**吞吐 / IOPS / 延迟**三个指标不能同时看"的直觉，并亲手验证"调度器选择、队列深度、IO 大小"如何改变结果。

## 步骤

**1. 先看清设备底子**

```bash
lsblk -f ; cat /sys/block/sdX/queue/{scheduler,nr_requests,read_ahead_kb}
sudo hdparm -Tt /dev/sdX        # 仅机械盘/部分 SATA 有意义
sudo nvme id-ns /dev/nvme0n1    # NVMe 队列数
```

**2. 顺序 vs 随机**

```bash
fio --name=seq --filename=/tmp/f --rw=write --bs=1M --size=1G --numjobs=1 --ioengine=libaio --iodepth=8 --runtime=30
fio --name=rand --filename=/tmp/f --rw=randwrite --bs=4k --size=1G --numjobs=1 --ioengine=libaio --iodepth=32 --runtime=30
```

记录 `bw`、`iops`、`lat (clat)` 三列。

**3. 队列深度的影响**

```bash
for d in 1 4 16 64; do
  fio --name=q$d --filename=/tmp/f --rw=randread --bs=4k --size=512M \
      --ioengine=libaio --iodepth=$d --runtime=20 --output-format=json \
    | jq '.jobs[0] | {iops: .read.iops, lat: .read.clat.mean}'
done
```

**4. 换调度器**

```bash
echo mq-deadline | sudo tee /sys/block/sdX/queue/scheduler
# 重跑第 2、3 步；再换 none、bfq，记录差异
```

**5. 缓冲 vs 直写**

```bash
fio --name=buf  --filename=/tmp/g --rw=read --bs=4k --size=512M --direct=0
fio --name=dir  --filename=/tmp/g --rw=read --bs=4k --size=512M --direct=1
```

**6. 同步视角**

跑 fio 的同时另开终端：

```bash
iostat -x 1        # %util、await、aqu-sz
```

## 要看到什么

- 顺序 1M 写：`bw` 高、`iops` 低；随机 4K 写：`iops` 高、`bw` 低——同一设备两个指标反着走。
- 队列深度从 1 到 64：`iops` 上升、平均延迟也上升——**并发换吞吐，延迟是代价**。
- 调度器差异：NVMe 上 `none` 常最优；`bfq` 会降低峰值但让多任务更公平。
- `%util` 接近 100% 时，`await` 是否也涨？如果 util 高而 await 低，说明设备还有余量（`util` 对闪存不可靠，这是老指标）。

## 要写下的结论

1. 你的设备上，顺序写与随机写的带宽比是多少？这个比值对机械盘与 SSD 分别意味着什么？
2. 队列深度翻倍时，iops 与延迟各怎么变？从哪个深度开始收益递减？
3. 三种调度器在你设备上的 iops 差异？为什么 NVMe 上 `none` 常常最好？
4. `%util 100%` 但 iops 不高，你会先怀疑什么（提示：队列深度、合并、预读）？
5. buffered 与 direct 读的差异来自哪一层？为什么 direct 在小块随机时可能更慢？

## 常见坑

- fio 会**真的写数据**，务必指定独立目录或临时盘，别写满根分区。
- 第一次跑包含文件系统元数据分配开销，用 `--runtime` 固定时长并丢掉预热段（`--ramp_time`）。
- 容器里的 `iodepth` 可能被 cgroup io 限额压制，先看 `io.max`。
- NVMe 上 `hdparm` 无意义，别拿它测 SSD。

## 我的补充

<!-- 贴三组 iops/延迟数据，画一张"深度-吞吐-延迟"的折线 -->
