# Linux排障

> 服务器排障、网络与连接诊断
> 共 20 篇 · 整理于 2026-12-28

## 目录

- [[#窍门 565：CPU 飙到 100%？四步定位到具体代码行]]
- [[#窍门 566：rm 删了文件，磁盘却没腾出来——df 和 du 打架]]
- [[#窍门 567：nohup + & 启动的服务，SSH 一断就死了？]]
- [[#窍门 568：Address already in use——端口不是进程，查清楚"谁绑了哪个地址"]]
- [[#窍门 569：free 里内存只剩几百 MB 就要扩容？先看 available 再下结论]]
- [[#窍门 570：Permission denied 三连排查——身份、权限位、路径上每一层目录]]
- [[#窍门 571：一条管道统计日志 Top 10 访问 IP——awk 五剑客组合]]
- [[#窍门 572：tail -f 盯日志太吵？双管道实时过滤只看你在等的那一行]]
- [[#窍门 573：tar --exclude 排除目录不生效？九成是尾部斜杠的锅]]
- [[#窍门 574：传 10 万个小文件到服务器——scp 全量覆盖 vs rsync 增量断点续传]]
- [[#窍门 575：接口「很慢」，后端日志只有 20ms——curl -w 把一次请求拆成七段]]
- [[#窍门 576：几千个 CLOSE_WAIT，最后报 too many open files——是应用忘了 close]]
- [[#窍门 577：connection reset by peer——先抓 RST 是谁发的，再数全连接队列]]
- [[#窍门 578：TIME_WAIT 堆到 3 万，客户端开始报 Cannot assign requested address]]
- [[#窍门 579：备份脚本手动跑得飞起，挂进 crontab 就装死]]
- [[#窍门 580：改了 limits.conf 的 nofile，重启服务还是 Too many open files]]
- [[#窍门 581：df -h 显示还有 50G，却报 No space left on device —— inode 被吃光了]]
- [[#窍门 582：cat 卡、页面 6 秒、iowait 20%——iostat 三列拆开设备饱和与后端存储]]
- [[#窍门 583：ssh 登录卡十秒才出密码提示——不是网慢，是 sshd 在等 DNS]]
- [[#窍门 584：进程「假死」日志不动——strace 看它卡在哪个系统调用上]]

---

## 窍门 565：CPU 飙到 100%？四步定位到具体代码行

**📍 场景还原**
掘金一篇实战帖（juejin.cn/post/7530582483067355199）里，开发者的 Spring Boot 服务在压测上线后，监控面板 CPU 直接拉满 100%，接口 RT 翻了 10 倍。服务器上跑着一堆容器，`top` 一看不知道是哪个进程——是 GC 风暴？死循环？还是正则回溯？第一反应往往是"重启就好了"，但重启后第二天照样复发。

**🔍 问题定位**
四步定位法，每一步都缩小一圈范围：

```bash
# 第1步：找最耗CPU的Java进程（top按P排序，%CPU列）
top                          # P = 按CPU排序，记下PID，如 12345

# 第2步：找该进程内最耗CPU的线程
top -Hp 12345                # -H 显示线程，记下最高的线程TID，如 12378

# 第3步：线程号转十六进制（jstack输出里是16进制）
printf "%x\n" 12378          # 输出 305a

# 第4步：抓线程栈，搜这个16进制 nid
jstack 12345 | grep -A 30 "nid=0x305a"
```

输出里直接就是这条线程正在执行的代码栈。腾讯云一篇排查记（developer.cloud.tencent.com/article/1614125）里，作者就是这么定位到压测代码里用了 `TimeUnit.MILLISECONDS.sleep(1)` 频繁挂起唤醒——单看业务日志毫无头绪，线程栈一抓就现形。

**💡 解决方案**

```
┌─────────┐   ┌──────────────┐   ┌───────────────┐   ┌──────────────┐
│ top 找   │ → │ top -Hp 找    │ → │ printf %x 线程 │ → │ jstack grep   │
│ 进程PID  │   │ 最耗CPU线程TID│   │ 号转16进制     │   │ nid 看代码栈  │
└─────────┘   └──────────────┘   └───────────────┘   └──────────────┘
   5秒            5秒                1秒                直接定位到行
```

jstack 输出中 `nid=0x305a` 就是十进制 12378 的十六进制。常见三类元凶在栈里长相不同：

| 栈特征 | 元凶 |
|---|---|
| 大量线程卡在 `GC task` / `Unsafe.allocate` | GC 风暴，配合 `jstat -gcutil PID 1000` 看 Full GC 频率 |
| 业务代码 while/递归没有退出条件 | 死循环 |
| 卡在 `java.util.regex.Pattern$...` | 正则回溯爆炸 |

**🧠 记忆锚点**
下次 CPU 飙高就想到"top → top -Hp → printf %x → jstack"四连，线程栈直接把凶手拍在脸上。

**⚠️ 踩坑提醒**
- 忘了转十六进制是新手第一大坑，在 jstack 里搜十进制线程号永远搜不到。
- jstack 会短暂 STW，生产大堆服务先摘流量再抓；连抓 3 次对比，只抓 1 次可能恰好落在空闲点。
- 容器环境先 `docker top <容器>` 拿宿主机 PID，否则 jstack 报"Unable to open socket file"。

**难度标签**：⭐⭐ 进阶

---


---

## 窍门 566：rm 删了文件，磁盘却没腾出来——df 和 du 打架

**📍 场景还原**
金山云文档（docs.ksyun.com/documents/44968）记录的经典场景：运维告警磁盘 95%，开发者找到几十 GB 的旧日志文件，`rm` 干净利落，然后 `df -h` 一看——使用率纹丝不动！再用 `du -sh /*` 统计，加起来却远小于 df 报的值。文件明明删了，空间去哪了？

**🔍 问题定位**
根因：Linux 下 `rm` 只是从目录结构里移除文件引用，只要**还有进程持有这个文件的句柄**（比如 Java 服务还在往里写日志），内核就不会真正释放磁盘块。于是：
- `du` 走目录树遍历，文件已"消失"，统计不到；
- `df` 看的是文件系统超级块，空间仍被占用。

验证只需一条命令：

```bash
lsof | grep deleted
# 或更精准（只看还在被写的大文件）
lsof +L1 /var | grep deleted
```

输出里 `(deleted)` 标记 + 巨大的 SIZE 列，就是真凶。cnblogs 的案例（cnblogs.com/Small-sunshine/p/11133460.html）里就是 Nginx/Java 应用持有被删的日志句柄。

**💡 解决方案**

| 方案 | 命令 | 适用 |
|---|---|---|
| ✗ 错误做法 | 再删别的文件 | 空间永远不会释放 |
| ✓ 杀进程释放句柄 | `kill <PID>` 或重启服务 | 允许短暂停服（根治） |
| ✓ 清空而非删除 | `> /path/big.log` | 服务不能停（文件还在，句柄继续有效，内容清零） |

```
rm 文件 ──→ 目录结构移除 ✓
              │
        进程还持有fd？──否──→ 空间释放 ✓
              │是
        磁盘块仍被占用（df大du小）──→ kill进程 或 > 清空
```

**🧠 记忆锚点**
下次"删了文件磁盘不释放"就想到 `lsof | grep deleted`——文件死没死，看进程手里还有没有它的"号码牌"。

**⚠️ 踩坑提醒**
- 定时切割日志用 copytruncate 而不是先 rm 后建新文件，否则写日志的进程会一直写向旧句柄（新文件为空、旧句柄继续膨胀）。
- 顺手把 `lsof | grep deleted` 加进巡检，别等告警才发现。

**难度标签**：⭐⭐ 进阶

---


---

## 窍门 567：nohup + & 启动的服务，SSH 一断就死了？

**📍 场景还原**
CSDN 与 cnblogs 多个帖子（blog.csdn.net/li_dabo/article/details/137301819、cnblogs.com/zdz8207/p/Linux-shell-java-nohup.html）描述的场景：开发者在 SSH 里敲 `java -jar app.jar &` 部署，测试一切正常，关掉终端回家。第二天同事说服务挂了——进程在 SSH 断开的瞬间被杀了。加了 `&` 只是把进程放到后台，并没有让它" immortal"。

**🔍 问题定位**
根因是 SIGHUP 信号：终端关闭/SSH 断开时，会话会给它启动的所有子进程发 HUP（hangup）信号。`&` 只解决"不占着当前终端"，不解决"忽略挂断信号"。验证：`jobs` 能看到刚启动的任务，断线重连后 jobs 空了、进程没了。

**💡 解决方案**
四个方案按推荐度排：

| 方案 | 写法 | 说明 |
|---|---|---|
| ✓ nohup + & | `nohup java -jar app.jar > app.log 2>&1 &` | 进程忽略 SIGHUP，输出重定向到文件 |
| ✓ setsid | `setsid java -jar app.jar &` | 让进程脱离当前会话（新会话首进程），根本收不到 HUP |
| ✓ disown 补救 | 忘加 nohup 时：`disown -h %1` | 已提交的后台任务事后打"免疫针" |
| ✓ systemd/tmux | 生产环境用 systemd 服务或 tmux | 可重启、可开机自启，比裸命令可靠得多 |

注意 `> app.log 2>&1` 的顺序：先重定向 stdout，再把 stderr（2）指向 stdout（1）指向的文件——写成 `2>&1 > app.log` 会让错误日志继续打到终端。

```
SSH 断开 → 会话发 SIGHUP
              │
   ┌──────────┼─────────────┐
裸 &          nohup         setsid
进程收HUP死    忽略HUP存活    换了爹根本收不到 ✓
```

**🧠 记忆锚点**
下次后台起服务就想到"nohup + >log 2>&1 + &"三件套，缺一不可。

**⚠️ 踩坑提醒**
- 只加 nohup 不重定向，输出全进 `nohup.out`，磁盘很快被它吃满（结合窍门 566 一起回忆）。
- nohup 只防 SIGHUP，不防机器重启；生产要自愈请用 systemd（`Restart=always`）。

**难度标签**：⭐ 入门

---


---

## 窍门 568：Address already in use——端口不是进程，查清楚"谁绑了哪个地址"

**📍 场景还原**
CSDN 一篇复盘帖（blog.csdn.net/2301_79447325/article/details/166489717）里，开发者本地起服务报 `bind: address already in use`，下意识去搜"如何杀掉端口"，复制一条 `kill -9 $(lsof -t -i:8000)` 就跑——结果把同事跑在同一个测试机上的服务误杀了。问题在于：端口冲突的本质是"某个地址上的某个端口"被哪个**进程**占用，先看清再动手。

**🔍 问题定位**
三板斧（cnblogs.com/zhuminghui/p/15867411.html）：

```bash
ss -ltnp | grep :8000        # ss 是 netstat 的现代替代，更快更全
lsof -i :8000                # 直接列出占用进程
# 容器环境别忘了：
docker ps                    # 端口映射冲突常来自容器
```

输出中要看三个信息：Local Address（`0.0.0.0:8000` 全网卡 vs `127.0.0.1:8000` 仅本机）、进程 PID、State（`LISTEN`）。常见意外来源：上一次启动没杀干净的旧进程、TIME_WAIT 积压（重启太快）、IPv6 双栈绑定。

**💡 解决方案**

| 现象 | 处理 |
|---|---|
| 旧进程残留 | `kill <PID>`（先 kill，不响应再 kill -9） |
| TIME_WAIT 占用 | 给服务加 `SO_REUSEADDR`（Spring Boot/Netty 默认已开），等 60s 再起 |
| 容器映射冲突 | 改宿主机映射端口，别动容器内端口 |

CSDN 另一篇完整工具链文（blog.csdn.net/weixin_30536861/article/details/166604905）还补了一步：定位后用 `curl 127.0.0.1:8000` 或 `nc -zv host 8000` 验证服务真的活着，而不是只看端口在听。

**🧠 记忆锚点**
下次端口冲突就想到"ss -ltnp 先看清是谁"，杀之前先确认 PID 是谁家的。

**⚠️ 踩坑提醒**
- `lsof -i:8000` 没输出不代表没占用，可能是权限不够，加 `sudo` 再试。
- netstat 在新发行版默认不装了，直接用 ss。

**难度标签**：⭐ 入门

---


---

## 窍门 569：free 里内存只剩几百 MB 就要扩容？先看 available 再下结论

**📍 场景还原**
快猫星云博客《Linux 吃掉了我的内存》（flashcat.cloud/blog/linux-ate-my-ram/）讲了一个高频误判：开发者看到 `free -h` 里 free 只剩 300MB、buff/cache 占了 12GB，立刻得出"内存不够要扩容"的结论，甚至写了定时任务去 `echo 3 > /proc/sys/vm/drop_caches` 清缓存。结果清完服务反而变慢——那 12GB 本来就是给应用随时借用的。

**🔍 问题定位**
Linux 的设计哲学是"闲着也是浪费"：读过的文件都缓存在页缓存（buff/cache）里加速下次读取，应用需要内存时内核会立刻回收这部分。所以看内存只看两个数：

```bash
free -h
#              total    used    free   shared  buff/cache   available
# Mem:          15Gi    3.2Gi   300Mi    50Mi      12Gi       11Gi    ← 看这里！
# Swap:        2.0Gi       0B   2.0Gi
```

- `available` ≈ free + 可回收的 buff/cache，才是"应用真正还能用多少"；
- `free` 小 + `buff/cache` 大 = 完全健康的状态。

**💡 解决方案**

| 指标 | 解读 | 动作 |
|---|---|---|
| available 充足（>20%） | 正常 | 什么都不用做 ✓ |
| available 持续下降 + swap used 增长 | 真缺内存 | 找内存大户（`ps aux --sort=-%mem | head`）✓ |
| dmesg 出现 `Out of memory: Killed process` | OOM killer 已动手 | 排查泄漏，结合 jmap（JVM 服务）|

掘金一篇清理帖（juejin.cn/post/7358647992608817215）同时提醒：buff/cache 异常膨胀有时是 journal 日志堆积，`journalctl --disk-usage` 看一眼，`journalctl --vacuum-size=200M` 收缩。

**🧠 记忆锚点**
下次看内存就想到"free 小不慌，available 掉了才动手"，drop_caches 是最后一招不是日常操作。

**⚠️ 踩坑提醒**
- `drop_caches` 清缓存后文件全要重读磁盘，短时 IO 飙高，数据库服务器尤其危险。
- swap used 不为 0 不等于内存告急，看它是否持续增长。

**难度标签**：⭐⭐ 进阶

---


---

## 窍门 570：Permission denied 三连排查——身份、权限位、路径上每一层目录

**📍 场景还原**
阿里云开发者社区一篇解析（developer.aliyun.com/article/1543163）记录的典型场景：开发者把 jar 包传到服务器，用部署用户 `app` 启动，报 `bash: /opt/app/start.sh: Permission denied`。第一反应 `chmod 777 start.sh` 一把梭——结果换了个用户还是被拒。因为被拒的可能根本不是这个文件本身。

**🔍 问题定位**
Permission denied 有三层可能，按顺序查：

```bash
# 1. 我是谁？sudo 前后身份不同
whoami

# 2. 文件权限位与属主
ls -l /opt/app/start.sh
# -rw-r--r-- 1 root root ...   ← 没有 x 位，不能执行；属主是 root

# 3. 别忘了路径上每一层目录都要有 x 权限（能"进入"）
ls -ld /opt /opt/app
```

权限位速记（CSDN：blog.csdn.net/jwbabc/article/details/157473611）：`r=4 w=2 x=1`，`755`=属主读写执行/组和其他只读执行，`644`=属主读写/其他人只读。**目录没有 x 位则无法 cd 进去**，这是最容易被忽略的一层。

**💡 解决方案**

| 需求 | 正确写法 |
|---|---|
| 让脚本可执行 | `chmod +x start.sh`（精准加 x，而不是 777） |
| 改属主 | `chown app:app /opt/app -R` |
| 批量重置 | `find /opt/app -type d -exec chmod 755 {} \;`（目录 755）<br>`find /opt/app -type f -exec chmod 644 {} \;`（文件 644） |

server.hk 的权限指南还强调：Web 目录里"人人可写"（777）的目录是最容易被利用的提权入口，密钥类文件应设 600。

**🧠 记忆锚点**
下次 Permission denied 就想到三连：whoami → ls -l → 检查每一层目录的 x 位，最后才考虑 chmod。

**⚠️ 踩坑提醒**
- `chmod -R 777` 是运维大忌，出了安全问题没有日志能证明"谁改的"。
- SELinux（CentOS）开着时权限位全对也可能被拒，`getenforce` 看状态。

**难度标签**：⭐ 入门

---


---

## 窍门 571：一条管道统计日志 Top 10 访问 IP——awk 五剑客组合

**📍 场景还原**
掘金一篇 Nginx 实战（juejin.cn/post/7174289264362913822）的场景：线上接口突然变慢，怀疑被爬虫或某个人刷接口，需要从几百 MB 的 access.log 里找出访问最多的 10 个 IP。开发者第一反应写个 Java 程序读文件统计——其实服务器上一行管道就搞定，还不用把日志拉回本地。

**🔍 问题定位**
access.log 每行第一个字段就是客户端 IP。思路拆解：**提取 → 排序 → 计数 → 再排序 → 取前 10**：

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head -n 10
```

| 管道段 | 作用 | 为什么需要 |
|---|---|---|
| awk '{print $1}' | 提取第 1 列（IP） | awk 默认按空白切分 |
| sort | 排序 | uniq -c 只统计**相邻**重复行，不先排序就没用 |
| uniq -c | 相邻去重+计数 | 输出"  123 1.2.3.4" |
| sort -nr | 按数字倒序 | -n 数值比较（不是字符串），-r 降序 |
| head -n 10 | 取前 10 | — |

**💡 解决方案**
加上时间窗和错误率过滤的实战版（筛选今天的 4xx/5xx 高频 IP）：

```bash
grep "16/Dec/2026" access.log \
  | grep -E " (4[0-9]{2}|5[0-9]{2}) " \
  | awk '{print $1}' | sort | uniq -c \
  | awk '$1 > 100 {print}' \        # 再筛访问超100次的
  | sort -nr | head
```

进阶：`awk` 本身就能用关联数组一步统计，大文件只扫一遍、不用 sort，性能更好：

```bash
awk '{cnt[$1]++} END {for (ip in cnt) print cnt[ip], ip}' access.log | sort -nr | head
```

**🧠 记忆锚点**
下次日志统计就想到"awk 取列 → sort → uniq -c → sort -nr → head"五连管，`uniq -c` 前面必须 sort。

**⚠️ 踩坑提醒**
- 忘了先 sort，uniq -c 会把同一个 IP 统计成好几段。
- 大文件用管道版会多扫几遍，GB 级日志换 awk 关联数组版。

**难度标签**：⭐⭐ 进阶

---


---

## 窍门 572：tail -f 盯日志太吵？双管道实时过滤只看你在等的那一行

**📍 场景还原**
掘金一篇日志查询组合文（juejin.cn/post/6917181121109164039）的场景：开发者复测一个接口问题，需要盯 `tail -f app.log` 等那条请求进来，但日志每秒刷几百行，肉眼根本来不及看。等跑完再 grep 历史日志又怕日志滚太快被冲掉（logrotate 每分钟切割一次）。

**🔍 问题定位**
`tail -f` 是流式输出，天然可以接管道做**实时过滤**——一边监听一边筛，只把命中的行打出来。管道的概念就是"从左往右依次把输出作为下一个命令的输入"，对持续流同样成立。

**💡 解决方案**

```bash
# 实时只看包含 /user/address 的 GET 请求
tail -f app.log | grep 'GET' | grep '/user/address'

# 多关键字命中任意一个（-E 扩展正则）
tail -f app.log | grep -E 'ERROR|Exception|Timeout'

# 同时高亮命中词，肉眼好定位
tail -f app.log | grep --color=auto -i 'orderid=12345'

# 反向排除刷屏的噪音（-v）
tail -f app.log | grep -v 'heartbeat\|health-check'
```

| 需求 | 写法 |
|---|---|
| 多关键字任一命中 | `grep -E 'A\|B'` 或两条 grep 管道串联 |
| 大小写不敏感 | `grep -i` |
| 排除噪音 | `grep -v` |
| 带上下文看异常前后几行 | `grep -A 5 -B 3 'Exception'`（对历史文件） |

**🧠 记忆锚点**
下次"盯日志等某条请求"就想到 `tail -f | grep`，加 `--color=auto` 让命中的词自己跳出来。

**⚠️ 踩坑提醒**
- `tail -f` 在 logrotate 重命名+新建文件后会继续盯**旧文件**（已停止写入），要跨切割盯新文件用 `tail -F`。
- 过滤后长时间无输出别以为程序死了——先去掉 grep 看原始流。

**难度标签**：⭐ 入门

---


---

## 窍门 573：tar --exclude 排除目录不生效？九成是尾部斜杠的锅

**📍 场景还原**
CSDN 一篇踩坑记录（blog.csdn.net/catoop/article/details/40651947）：开发者打包发布目录时想把 logs 排除掉：

```bash
tar -zcvf app.tar.gz /opt/app --exclude=/opt/app/logs/    # ✗ 不生效！
```

打完一看，logs 目录和里面几个 GB 的日志原封不动进了压缩包，包体积翻倍，scp 到服务器传了十分钟。

**🔍 问题定位**
tar 的 `--exclude` 匹配的是**路径模式**，`--exclude=logs/` 带了尾部斜杠后只匹配"名为 logs 且写成目录形式"的字面模式，与 tar 实际遍历记录的路径（`opt/app/logs` 或 `app/logs`，不带尾斜杠）对不上，于是静默不排除——不报错、只是没效果，是最阴险的一类坑。

**💡 解决方案**

| 写法 | 结果 |
|---|---|
| ✗ `--exclude=/opt/app/logs/` | 不生效（尾斜杠） |
| ✓ `--exclude=/opt/app/logs` | 生效（全路径，无尾斜杠） |
| ✓ `--exclude=logs` 或 `--exclude='*/logs'` | 生效（相对模式，匹配任意层级） |

多个排除项多写几个 `--exclude`，位置放在要打包的路径**前后皆可**（GNU tar），按扩展名排除如 `--exclude='*.log'`。打包前用 `-t` 演练验证（不上枪先瞄准）：

```bash
tar -ztvf app.tar.gz | grep logs    # 确认 logs 没被打进去
```

CSDN 一篇 PATTERN 详解（blog.csdn.net/oneinmore/article/details/103429258）补充：模式里可用通配符 `*`，匹配规则是对**相对路径**做 glob，理解"tar 记录的路径长什么样"是写对 exclude 的关键。

**🧠 记忆锚点**
下次 tar 排除不生效就想到去掉尾部斜杠，并用 `tar -ztvf | grep` 事后验收。

**⚠️ 踩坑提醒**
- `--exclude` 对 tar 的顺序敏感版本（如 BusyBox）要放在打包路径之前。
- 打包当前目录 `.` 时，排除模式写 `./logs` 对不上，写 `logs` 才行。

**难度标签**：⭐ 入门

---


---

## 窍门 574：传 10 万个小文件到服务器——scp 全量覆盖 vs rsync 增量断点续传

**📍 场景还原**
阿里云 ECS 官方文档（alibabacloud.com/help/zh/ecs/user-guide/use-sftp-to-upload-files-to-a-linux-instance）对比 scp/sftp/rsync 的场景：开发者部署前端产物，`scp -r dist/ root@server:/opt/web/` 一跑，几万个小文件逐个建连传输；中途网络闪断，重跑 `scp` 又从头开始，而且旧文件不会被删除——目标目录里新旧文件混在一起。Reddit 与多个中文问答里反复出现的问题：scp 没有断点续传、没有增量、没有排除能力。

**🔍 问题定位**
scp 每次传输都为每个文件建立新的数据通道，且只做覆盖，不比较差异。rsync 则先对源和目标做差异比对（默认按"大小+修改时间"，可加 `-c` 校验和），只传有差异的部分，并且：

- 中断后重跑，已传完的文件直接跳过（天然的断点续传）；
- `--delete` 能让目标目录与源严格一致（删掉源里已不存在的文件）；
- `--exclude` 排除规则与 tar 类似但更宽松，支持尾斜杠的目录语义。

**💡 解决方案**

| 需求 | 命令 |
|---|---|
| 首次全量同步 | `rsync -avzP dist/ root@server:/opt/web/` |
| 只传更新的文件 | `rsync -avzuP ...`（-u 跳过目标更新者） |
| 跳过已存在文件 | `rsync -av --ignore-existing ...` |
| 严格镜像（含删除） | `rsync -avz --delete ...`（先 --dry-run 演练！）|
| 排除 node_modules | `rsync -avz --exclude='node_modules' ...` |

参数速记：`-a` 归档（保留权限/时间戳/递归）、`-v` 显示过程、`-z` 压缩传输、`-P` = `--partial --progress`（断点保留+进度条）。**尾斜杠语义**：`dist/`（带斜杠）传的是目录**内容**，`dist`（不带）会把 dist 目录本身复制过去——这也是 rsync 最高频的翻车点。

```
scp:  每文件全量传 ✗ 中断即重来，无差异比对
rsync: 差异比对 → 只传变化块 → 中断重跑秒续传 ✓
```

**🧠 记忆锚点**
下次传目录就想到"rsync -avzP"五连参数，中断不怕、增量传输；`--delete` 必先 `--dry-run`。

**⚠️ 踩坑提醒**
- `--delete` 用错方向会把服务器上唯一的旧版本清掉，永远先跑一次 `--dry-run` 看清单。
- 海量小文件首传慢是比对开销，属正常；超大目录可分批或先打 tar 包传过去远端解压。

**难度标签**：⭐⭐ 进阶

---

### 💡 学习建议

本期 10 条覆盖了服务器排障的高频路径：**CPU**（565）→ **磁盘**（566）→ **进程**（567）→ **端口**（568）→ **内存**（569）→ **权限**（570），加上日志与文件操作四件（571-574）。建议：

1. **把四步 CPU 定位法练成肌肉记忆**——这是 Java 面试和线上值班的双高频，在你自己的 WMS 项目机器上模拟一次 `top -Hp` → `jstack` 的完整流程。
2. **566/573/574 是"静默失败"类**：不报错、只悄悄不生效（lsof deleted、tar 尾斜杠、rsync 斜杠语义），养成"操作后验收"的习惯（`tar -ztvf | grep`、`rsync --dry-run`、`df` 复查）。
3. 下一步方向：把 565 的 jstack 分析延伸到 **jstat -gcutil 看 GC 曲线**，再往下就是 JVM 内存板块已覆盖的 HeapDump/MAT 分析，形成"CPU → GC → 堆"的完整排障链路。

---

**来源**：掘金（7530582483067355199 / 7174289264362913822 / 6917181121109164039 / 7358647992608817215）、CSDN（2301_79447325 / catoop 40651947 / oneinmore 103429258 / li_dabo 137301819 / jwbabc 157473611 / weixin_30536861）、阿里云开发者社区（1528055 / 1543163）与 ECS 官方文档、金山云文档（44968）、腾讯云（1614125 / 2607224 / 2287043）、cnblogs（Small-sunshine 11133460 / zhuminghui 15867411 / zdz8207）、快猫星云 Flashcat 博客、jingsam.github.io、server.hk。


---

## 窍门 575：接口「很慢」，后端日志只有 20ms——curl -w 把一次请求拆成七段

**📍 场景还原**
前端说订单详情接口 2 秒才出来，你去翻后端日志：`cost=20ms`。于是开始扯皮——是网络？是 DNS？是 TLS 握手？还是网关？博客园一篇实测文（cnblogs.com/bournex/p/17061616.html）的作者为了搞清 `curl -w` 各时间字段的真实含义，专门用 Wireshark 抓包逐个核对了一遍：网上大量文章把 `time_connect` 解释成「TCP 握手耗时」是**错的**。

**🔍 问题定位**
`curl -w` 的时间参数全部是**从请求开始算起的累计值**，不是分段值。所以：

```
time_connect        包含了 time_namelookup
time_appconnect     包含了 time_connect
time_starttransfer  包含了 time_pretransfer
```

不理解的后果就是：看到一个 `time_connect: 0.023659` 就以为 TCP 握手 23ms，其实里面 10ms 是 DNS。**分段耗时必须相减**。

```bash
curl -s -o /dev/null -w '
   DNS解析   : %{time_namelookup}\n
   TCP握手   : %{time_connect}\n
   TLS握手   : %{time_appconnect}\n
   请求发送  : %{time_pretransfer}\n
   首字节TTFB: %{time_starttransfer}\n
   总耗时    : %{time_total}\n
   HTTP状态  : %{http_code}  连了几次: %{num_connects}\n' \
  https://api.example.com/order/1001
```

**💡 解决方案**

```
      0s                                                          time_total
      │                                                            │
┌─────┴────┬─────────────┬──────────┬──────────┬─────────────────┬──┴──────┐
│ DNS 解析 │ TCP 三次握手 │ TLS 握手  │ 发请求    │ 服务端处理(TTFB) │ 传响应体 │
└──────────┴─────────────┴──────────┴──────────┴─────────────────┴─────────┘
 namelookup  connect      appconnect  pretransfer  starttransfer     total
              ↑          ↑            ↑             ↑
              └─ 差值 ───┴──── 差值 ──┴─── 差值 ────┴─ 差值 = 净传输 ──────┘
```

| 想知道的 | 算法 | 对应嫌疑 |
|---|---|---|
| DNS 慢 | `time_namelookup` | 内网 DNS / resolv.conf / ndots 放大 |
| TCP 建连慢 | `time_connect - time_namelookup` | 跨机房、丢包重传、SYN 队列溢出、conntrack 满 |
| TLS 握手慢 | `time_appconnect - time_connect` | 证书链长、OCSP 外网校验、会话未复用 |
| 服务端处理慢 | `time_starttransfer - time_pretransfer` | 后端真慢（这时才该看日志/APM） |
| 响应体传输慢 | `time_total - time_starttransfer` | 响应体太大、带宽、gzip 没开 |

关键判定：**`time_starttransfer - time_pretransfer` 远超后端日志的 `cost`，说明慢在网关/Nginx/代理缓冲（看 `proxy_buffering`、上游超时）；如果几乎相等，后端日志的 20ms 就是假的——它没算排队。**

`-w '%{json}'` 一次打出全部字段，配合 `jq` 好读：

```bash
curl -s https://api.example.com/order/1001 -o /dev/null -w '%{json}' | jq '{time_namelookup,time_connect,time_appconnect,time_pretransfer,time_starttransfer,time_total}'
```

**🧠 记忆锚点**
下次听到「接口慢」先敲一遍 `curl -w`，**七个时间点相减**，一眼看出是哪一段慢，再决定去哪一层查。

**⚠️ 踩坑提醒**
- 加 `-o /dev/null`，否则响应体混在统计输出里没法看。
- 测多次取中位数，第一次请求含 DNS 缓存冷启动和 TCP/TLS 冷启动，单独看会误判。
- `-w` 里的 JSON 是单行输出，不加 `-s` 会夹着进度条。
- 服务端返回 500 时 curl 依然退出码 0，要看 `%{http_code}` 和 `%{exitcode}`。

**难度标签**：⭐⭐ 进阶

---


---

## 窍门 576：几千个 CLOSE_WAIT，最后报 too many open files——是应用忘了 close

**📍 场景还原**
腾讯云开发社区一篇《记一次大量 CLOSE_WAIT 的解决方案》（developer.cloud.tencent.com/article/2059925）里，Netty/MQ 的服务连 61616 端口出现 130 多个 `CLOSE_WAIT`，之后业务就再也连不上 MQ 了。另一个更典型的规模在 imroc.cc 的 Kubernetes 排障指南（imroc.cc/kubernetes-troubleshooting/methods/network/close-wait-stacking）：CLOSE_WAIT 堆到 10w+，直接把文件描述符吃干，报错是：

```
dial udp 9.215.0.48:9073: socket: too many open files
```

最迷的是重启就好，第二天复发。

**🔍 问题定位**
先看四次挥手：

```
客户端(主动关闭)                       服务端(被动关闭)
   ESTABLISHED                            ESTABLISHED
    │  write 完 / close()                   │
    ├──────────────── FIN ────────────────→ │  收到 FIN，内核回 ACK
    │  FIN_WAIT_1                            │  状态变 CLOSE_WAIT  ← 等应用 close()
    │ ←────────────── ACK ─────────────────┤
    │  FIN_WAIT_2                            │
    │                                        │  ★ 应用一直不 close()，就永远停在这
    │                                        │    每个 CLOSE_WAIT 占 1 个 fd
    ├──────────────── FIN ────────────────→ │
    │                                        │  LAST_ACK
    │ ←────────────── ACK ─────────────────┤   TIME_WAIT(2MSL)
```

**`CLOSE_WAIT` 是「我这边等你 close()」**。所以 CLOSE_WAIT 堆积 = 被动关闭方的应用没调 close()，是**代码 bug**，不是网络问题、更不是内核参数问题。

```bash
# 1) 全局有多少
ss -tan state close-wait | wc -l            # 或 lsof | grep CLOSE_WAIT | wc -l

# 2) 是谁的连接、连到哪（按远端 IP 聚合，找出被打爆的那个下游）
ss -tanp state close-wait | awk 'NR>1{print $5}' | cut -d: -f1 | sort | uniq -c | sort -rn | head

# 3) 该进程的 fd 快满了没有
ls /proc/12345/fd | wc -l
lsof -p 12345 | grep CLOSE_WAIT | wc -l
```

**💡 解决方案**
Java 侧最常见四类漏 close，按出现频率排：

```
✗ HttpURLConnection 只拿状态码不读 body
  HttpURLConnection c = (HttpURLConnection) url.openConnection();
  int code = c.getResponseCode();      // 连接没读完、没 disconnect，keepalive 池里悬着
  return code;                         // CLOSE_WAIT 就此产生

✓ try (InputStream in = c.getInputStream()) { in.readAllBytes(); } 先读完再 disconnect()

✗ catch 块里 return，finally 没关
  try { conn = pool.borrow(); ... } catch (Exception e) { return null; }   // conn 漏了

✓ try (Connection conn = pool.borrow()) { ... }    // try-with-resources，异常路径也关

✗ HTTP 客户端 / OkHttp / RestTemplate 自己 new，没用连接池且 response.body().close() 漏了

✓ ResponseEntity / try (Response r = okHttpClient.newCall(req).execute()) { ... }
```

对照表：

| 现象 | 量级 | 根因 | 处理 |
|---|---|---|---|
| CLOSE_WAIT 极大量（万级），fd 见底 | 10w+ | 应用根本没 close / close 代码路径走不到 | 改代码、try-with-resources |
| CLOSE_WAIT 少量、反复出现 | 几十 | 应用迟迟不 accept，全连接队列里被对端超时关掉 | 查线程池/accept 阻塞（见 577） |
| TIME_WAIT 大量 | 3w+ | 正常，主动关闭方 2MSL | 见 578，不是 bug |

**🧠 记忆锚点**
下次看到 `CLOSE_WAIT` 高，不看网络不调内核参数——**去代码里找谁没 close**；`ss -tanp state close-wait` 定位进程，`lsof -p` 数 fd。

**⚠️ 踩坑提醒**
- 调 `net.ipv4.tcp_fin_timeout` **不能**缩短 CLOSE_WAIT（它只管 FIN_WAIT_2），没有任何内核参数能救方向的错。
- 重启进程临时生效，但 fd 打满会让新连接直接失败（`too many open files`），此时连健康检查端口都可能起不来。
- 容器里 fd 上限受容器 ulimit 影响，排查完代码还要核对句柄上限（见 580）。
- CLOSE_WAIT 高时不要盲目 `kill -9`，先 `lsof -p` 留证据，否则 bug 永远查不出来。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 577：connection reset by peer——先抓 RST 是谁发的，再数全连接队列

**📍 场景还原**
博客园那篇《TCP 连接问题排查手册》（cnblogs.com/xhzhang/p/19400012）里的现场：服务看着正常，客户端发请求直接 `connection reset by peer`。多个服务同时中招，日志里什么都看不出来——因为**握手阶段就被内核拒绝了，业务代码压根没收到请求**。

**🔍 问题定位**
第一步不是查代码，是确认 **RST 是谁发的**：

```bash
tcpdump -i eth0 -nn 'tcp[tcpflags] & tcp-rst != 0 and host 10.0.1.5'
# 14:23:15.123456 IP 10.0.1.5.3306 > 10.0.2.8.52341: Flags [R], seq 0     ← 服务端发的
```

服务端发 RST 最常见原因是**全连接队列（accept queue）满了**，内核直接拒新连接（取决于 tcp_abort_on_overflow，默认 0 是丢 ACK 让客户端重试）：

```bash
ss -ltn 'sport = :8080'
# State   Recv-Q  Send-Q   Local Address:Port
# LISTEN  129     128      0.0.0.0:8080        ← Recv-Q(当前排队) > Send-Q(队列上限) = 满
```

`ss -ltn` 里 LISTEN 状态下 **Recv-Q 是当前全连接队列待 accept 的连接数，Send-Q 是队列上限**（= 应用 `listen(backlog)`，被 `net.core.somaxconn` 截断）。这两个列对 LISTEN socket 的含义和 ESTAB 完全不同，这是最容易看反的地方。

再补一刀看内核有没有统计丢弃：

```bash
netstat -s | grep -iE "listen|overflow"
#   789 times the listen queue of a socket overflowed
# 12456 SYNs to LISTEN sockets dropped        ← 这两个数在涨，就是队列/半连接队列满
```

**💡 解决方案**

```
新连接到达
   │  SYN
   ├──→ 半连接队列 (tcp_max_syn_backlog)  ── 满了 → SYN 被丢 → 客户端超时(3,7,15s 退避)
   │  SYN+ACK/ACK
   ├──→ 全连接队列 (somaxconn / listen backlog)  ── 满了 → RST 或丢 ACK → connection reset
   │
   └──→ 应用 accept() 取走  ← 这一环慢（线程池满、GC 停、事件循环卡住）就会反压回去
```

| 方案 | 命令/配置 | 说明 |
|---|---|---|
| 扩全连接队列 | `sysctl -w net.core.somaxconn=65535` + 应用 `listen backlog` | 两者取小值，只改内核不改 Nginx 没用 |
| 扩半连接队列 | `sysctl -w net.ipv4.tcp_max_syn_backlog=65535` | SYN flood 场景配合 `tcp_syncookies=1` |
| Nginx | `listen 80 backlog=65535;` | 应用层 backlog 必须同步改 |
| 真正治本 | 查 accept 慢 | jstack 看 accept 线程是否被业务阻塞；不要在主线程做耗时操作 |

另一个高频「假 RST」：**客户端读超时后自己 close**，服务端还在处理，写回时发现连接没了，内核回 RST。这种是正常行为，不需要处理——先看抓包里 RST 紧跟在哪条数据之后。

**🧠 记忆锚点**
下次 `connection reset by peer`：**tcpdump 找 RST 的方向 → `ss -ltn` 看 Recv-Q 是否 > Send-Q**，多数时候是队列满而不是网络抖动。

**⚠️ 踩坑提醒**
- `ss -ltn` 的 `Recv-Q/Send-Q` 在 LISTEN 和 ESTABLISHED 状态下含义相反，别看反。
- 只改 `somaxconn` 不改应用 backlog，等于没改（取较小值）。
- `netstat` 已在新系统中被移除，用 `ss` 替代；容器里宿主机的 sysctl 不一定生效，要查 Pod 的 netns。
- conntrack 表满（`dmesg` 里 `nf_conntrack: table full, dropping packet`）症状也是「连不上但不报 RST」，是另一条支线。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 578：TIME_WAIT 堆到 3 万，客户端开始报 Cannot assign requested address

**📍 场景还原**
同一个手册里的另一幕（xhzhang/19400012）：一个高频调外部接口的服务，`ss -s` 输出

```
TCP: 35890 (estab 1234, closed 34000, orphaned 45, timewait 33500)
```

3.3 万个 TIME_WAIT，之后 Calls 开始报 `Cannot assign requested address`，业务大面积失败。

**🔍 问题定位**
TIME_WAIT 是 TCP 正常状态，**主动关闭的一方**进 TIME_WAIT 等 2MSL（Linux 60 秒）。问题是它会占着**本地临时端口**，而端口是有限的：

```bash
sysctl net.ipv4.ip_local_port_range     # 默认 32768 60999 → 只有 28231 个端口
```

算一笔账：每秒 1000 个短连接 × 60s = 6 万个 TIME_WAIT > 2.8 万端口 ⇒ **端口耗尽**，新连接在 `connect()` 就 fail。这就是算术题，不用看协议细节。

```bash
ss -s                                        # 看 timewait 总数
ss -tan state time-wait | wc -l
ss -tn | awk '{print $4}' | cut -d: -f2 | sort | uniq -c | sort -rn | head   # 哪个目标占了最多本地端口
```

**💡 解决方案**

| 方案 | 做法 | 适用/代价 |
|---|---|---|
| ✅ 治本：长连接 + 连接池 | HTTP 用 keep-alive 复用、RestTemplate 配连接池（`PoolingHttpClientConnectionManager`）、用 OkHttp/Netty | 端口数 = 池大小，几十个就够，压根不产生 TIME_WAIT |
| ⚠️ 复用 TIME_WAIT | `sysctl -w net.ipv4.tcp_tw_reuse=1` | 只对**出站**（客户端）有效，服务端没用 |
| ⚠️ 扩端口范围 | `sysctl -w net.ipv4.ip_local_port_range="1024 65535"` | 从 2.8 万到 6.4 万，只是把天花板抬高 |
| 🚫 tcp_tw_recycle | 已从 4.12 内核移除 | NAT 下时间戳乱序会误杀连接，历史上坑过无数人，别找旧教程抄 |

```
高并发短连接： 1000 conn/s × 60s = 60,000 TIME_WAIT  →  28,231 端口用光 → bind 失败 ✗
长连接 + 池：   50 条复用连接            →  50 个端口      → 永不耗尽 ✓
```

服务端那侧：Nginx 加 `keepalive_timeout 65;` + `keepalive 32;`，避免每次请求都关连接变成「主动关闭方」；网关层同理。

**🧠 记忆锚点**
下次 `Cannot assign requested address`，先 `ss -s` 看 timewait 数，再算 `每秒新建连接数 × 60s` 和端口数的账——**答案是上连接池，不是调内核**。

**⚠️ 踩坑提醒**
- `tcp_fin_timeout` 改的是 FIN_WAIT_2，**不是** TIME_WAIT 的 2MSL，很多人调错。
- `tcp_tw_recycle` 在 4.12 之后已被删除，配置了会直接报错或静默无效。
- 服务端（listen socket）不会因为 TIME_WAIT 耗尽端口，这个坑主要砸在调用方 eth0 出站上。
- 换长连接后要检查客户端**是否真复用**：`%{num_connects}`（见 575）不增长才说明连上了池。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 579：备份脚本手动跑得飞起，挂进 crontab 就装死

**📍 场景还原**
掘金《crontab 手动能跑 cron 里不跑 我按这四步排查》（juejin.cn/post/7707151816106147891）：作者给服务器挂了个凌晨两点备份网站的脚本，手动敲命令丝滑跑通，挂到 crontab 里当天没动静，第二天一看备份目录是空的。这种「手动能跑、cron 里装死」，作者说自己一年踩好几回。

**🔍 问题定位**
四步，按顺序走：

```
① 到底触发了没有？      日志里有没有 CRON 这条记录
        │ 没有 → cron 服务没跑 / 表达式写错 / 文件权限不合规（/etc/cron.d 文件名带点）
        │ 有记录但没效果 → 往下走
② 环境变量是不是空的？   PATH 只有 /usr/bin:/bin，不读 .bashrc / .profile
③ 命令里有没有 %？        crontab 的 % 会被解析成换行，后半段变标准输入
④ 报错去哪了？            cron 输出默认丢进邮件或丢弃，没有重定向 = 静默
```

看日志的命令（发行版不同）：

```bash
grep CRON /var/log/syslog          # Debian/Ubuntu
cat /var/log/cron                  # CentOS/RHEL
journalctl -u cron -n 50           # 容器/systemd
```

**💡 解决方案**
四个坑的对照表：

| 坑 | 现象 | ✗ 错误写法 | ✓ 正确写法 |
|---|---|---|---|
| PATH 精简 | `ffmpeg: command not found`（手动可以） | `0 2 * * * ffmpeg -i in.mp4 ...` | `0 2 * * * /usr/local/bin/ffmpeg ...` 或在首行 `PATH=/usr/local/bin:/usr/bin:/bin` |
| `%` 特殊字符 | 文件名带日期却生成了空名 | `... -o backup-%F.log` | `... -o backup-\%F.log`，或把逻辑写进脚本文件里 |
| /etc/cron.d 文件名 | 规则从不生效 | `cp task.sh /etc/cron.d/backup.sh` | `/etc/cron.d/backup`（只允许字母数字下划线连字符，**带点直接被忽略**），属主 root、不可组可写 |
| 输出丢失 | 出错完全看不见 | `0 2 * * * /opt/backup.sh` | `0 2 * * * /opt/backup.sh >> /var/log/backup.log 2>&1` |

推荐写法——**crontab 里只写一行绝对路径**，特殊字符的坑全躲开：

```bash
# crontab -e
PATH=/usr/local/bin:/usr/bin:/bin
0 2 * * * /opt/scripts/backup.sh >> /var/log/backup.log 2>&1
5 2 * * * /usr/bin/flock -n /tmp/backup.lock /opt/scripts/backup.sh >> /var/log/backup.log 2>&1
```

`flock -n` 是防重叠：上一轮跑完之前下一轮直接跳过，避免备份数据写到同一份文件上（腾讯云 2772103 把这条列为三大常见原因之一，与「环境变量、百分号转义」并列）。

**🧠 记忆锚点**
下次 cron 不执行：**grep CRON 看有没有触发 → 绝对路径 → % 转义 → cron.d 文件名不带点**，四步十分钟内定位。

**⚠️ 踩坑提醒**
- 改完 crontab **不用重启 cron 服务**，保存即生效（重启是很多人白做的一步，且重启可能丢掉正在跑的任务）。
- cron 的 `%` 在 `/etc/cron.d` 里同样生效，别以为换了位置就没事。
- `/etc/cron.d/*` 每行必须**带用户字段**（`分 时 日 月 周 用户 命令`），忘了这一列就是经典静默失败。
- 调试时把频率临时调成 `*/2 * * * *`，比等凌晨两点快得多。
- 依赖环境变量的脚本（JAVA_HOME、PATH 追加）在 cron 里全部失效，脚本里显式 `export`。

**难度标签**：⭐⭐ 进阶

---


---

## 窍门 580：改了 limits.conf 的 nofile，重启服务还是 Too many open files

**📍 场景还原**
服务报 `Too many open files`（前面 576 的 CLOSE_WAIT 场景就会走到这）。按网上教程改了 `/etc/security/limits.conf`：

```
* soft nofile 65535
* hard nofile 65535
```

然后 `systemctl restart myapp`，一看 `/proc/PID/limits` 还是 1024。Red Hat 知识库（access.redhat.com/kb/1257953）直接把这个问题写成一条 KB：**「Limits set in /etc/security/limits.conf or /etc/security/limits.d/*.conf are ignored」**。

**🔍 问题定位**
原因：`limits.conf` 是 **PAM 模块 `pam_limits`** 读取的，只有「通过 PAM 认证的登录会话」（ssh 登录、su、login）才会走到它。而 `systemd` 拉起服务是 systemd 自己 fork，**不经过 PAM**，所以它用的是 unit 上的 `Limit*` 属性，默认继承 systemd 的 DefaultLimitNOFILE。

```
登录 shell 路径:  sshd → PAM(pam_limits → limits.conf) → bash        ✓ limits.conf 生效
systemd 服务路径: systemd(unit.LimitNOFILE, 默认 1024/524288) → 进程  ✗ limits.conf 不生效
容器路径:         docker run --ulimit nofile=... / K8s 无 ulimit → 集群默认
```

验证命令（顺序：先看 unit 声明的，再看进程实际的）：

```bash
systemctl show -p LimitNOFILE myapp.service     # LimitNOFILE=1024:524288  ← unit/默认
cat /proc/$(pgrep -f myapp)/limits | grep "open files"    # 进程真正吃到的
cat /proc/sys/fs/file-max                                  # 整个系统总上限
cat /proc/sys/fs/nr_open                                   # 单个进程的硬顶（硬限制不能超过它）
```

**💡 解决方案**
用 systemd drop-in 覆盖，写文件不改原 unit，升级包不会冲掉：

```ini
# /etc/systemd/system/myapp.service.d/limits.conf
[Service]
LimitNOFILE=65535:65535
```

```bash
systemctl daemon-reload
systemctl restart myapp
systemctl show -p LimitNOFILE myapp.service   # LimitNOFILE=65535:65535 ✓
```

Java 服务还常被这个坑按住：Netty 的 epoll 会自己到 `nr_open` 拿上限，但 Tomcat 线程池 fd 走进程 ulimit。

| 限制层级 | 位置 | 谁在读 |
|---|---|---|
| 单进程 soft/hard | unit `LimitNOFILE=` / `limits.conf`（仅登录） | 内核 |
| 系统单进程硬顶 | `/proc/sys/fs/nr_open` | 内核，超过会报 setrlimit 失败 |
| 全系统文件句柄 | `/proc/sys/fs/file-max` | 内核 |

**🧠 记忆锚点**
下次「ulimit 改了没用」：**服务是 systemd 起的就写 `LimitNOFILE` drop-in，用 `systemctl show -p LimitNOFILE` 和 `/proc/PID/limits` 验收**。

**⚠️ 踩坑提醒**
- `limits.conf` 里只写 `nofile` 不写 `nofile 65535` 以外的格式细节，且 `*` 不覆盖 root。
- 硬限制（hard）不能超过 `fs.nr_open`，sequence 写反（写成 `65535:1024`）会 setrlimit 失败而服务看起来正常。
- K8s 里 Pod 的 fd 上限由 kubelet 默认（通常 1048576）或 `ulimits` 指定，Deployment 里改不了，别在容器里找 limits.conf。
- 调高上限只是给 576 那种泄漏赢得逃生时间，**不是修复**；同时把 fd 用量做成监控指标（`process_open_fds`）。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 581：df -h 显示还有 50G，却报 No space left on device —— inode 被吃光了

**📍 场景还原**
简书与 learnku 都记过同一类故障（jianshu.com/p/42eb8c495811、learnku.com/articles/10048）：告警磁盘空间不足，业务日志刷

```
failed to open stream: No space left on device
cannot create temp file for here-document: No space left on device
```

上去 `df -h` 一看，磁盘才用了 40%，还有几十 G。常规思路全断在这里。

**🔍 问题定位**
`No space left on device` 有两种「满」：**块（block）满**和 **inode 满**。一个空文件也要占 1 个 inode，`ext4` 的 inode 数量在 `mkfs` 时就定死了，**之后不能扩**。

```bash
df -h          # 看容量（Filesystem + Use%）
df -i          # 看 inode（IUse% 100% 就是它）
```

```
df -h:  /dev/vda1  100G  40G  60G  40%  /            ← 空间很富余
df -i:  /dev/vda1  6.5M  6.5M  0   100% /            ← inode 用光 ✗
```

哪个目录在造 inode？按父目录聚合计数（比 `find | wc` 快且能排出来源）：

```bash
find /var -xdev -type f | cut -d/ -f1-4 | sort | uniq -c | sort -rn | head -10
# 512030 /var/lib/php/sessions        ← session 文件百万级（PHP 拿 session 当文件存）
#  98342 /var/spool/postfix/maildrop  ← 邮件队列堆了 10 万封
#  41220 /var/log/app/archive
```

**💡 解决方案**

```
三种「磁盘满」判定表
┌────────────────────┬──────────────────────────────┬──────────────────────┐
│ 现象               │ 关键命令                      │ 处理                  │
├────────────────────┼──────────────────────────────┼──────────────────────┤
│ 块满               │ df -h Use%=100               │ 删大文件/扩盘          │
│ inode 满（有空间）  │ df -i IUse%=100              │ 删海量小文件           │
│ 块和 inode 都有空间 │ du 小、df 大、rm 后不降       │ lsof | grep deleted  │
│                    │                              │ → 进程仍持有句柄(566)  │
└────────────────────┴──────────────────────────────┴──────────────────────┘
```

治理动作：

```bash
# 临时止血（谨慎，先 -print 数数量再删）
find /var/lib/php/sessions -type f -mtime +1 -print | wc -l
find /var/lib/php/sessions -type f -mtime +1 -delete

# 长期：给它装上自动清理（tmpfiles.d 的 age 清理，或 cron + tmpwatch/tmpreaper）
# /etc/tmpfiles.d/app-tmp.conf  →  d /var/tmp/app 1777 root root 1d

# 发信队列：postfix 的 maildrop 堆满 → 修发信配置 / 清队列（postsuper -d ALL）
```

预防三件事：**① 监控同时采 `df -h` 和 `df -i`，只采前者就是盲的；② 日志切割留档数量别设 30 份，小文件目录（session/tmp/缩略图）必须有 TTL；③ 大分区考虑 xfs（inode 动态分配，不设 const4inode）。**

**🧠 记忆锚点**
下次 `No space left on device` 但 `df -h` 看着有空间——**立刻 `df -i`**，IUse% 100% 就是海量小文件吃光了 inode。

**⚠️ 踩坑提醒**
- `rm` 之后 `df` 不降，either inode 没释放（找漏的目录），either fd 还被进程占用（`lsof | grep deleted`，见 566）。
- 海量文件用 `rm -rf 目录` 会非常慢且可能 IO 打满，用 `find -delete` 或先 `mv` 到同分区再慢慢删（mv 是同分区 inode 改名，瞬时完成）。
- inode 在 ext4 上不能在线增加，唯一出路是清理或重建文件系统，别指望 `tune2fs` 救急（只能加大上限不能加已分配 inode）。
- 有些框架会每次请求写一个临时文件（图片、PDF、Excel 导出），代码侧改为走对象存储或带过期时间。

**难度标签**：⭐⭐ 进阶

---


---

## 窍门 582：cat 卡、页面 6 秒、iowait 20%——iostat 三列拆开设备饱和与后端存储

**📍 场景还原**
掘金《一次 OOM 之后：Linux 性能瓶颈 10 步定位法与分级告警》（juejin.cn/post/7716551727512436778）：商品详情页响应时间升到 6 秒，`dmesg` 里有 `Out of memory: Killed process php-fpm`，nginx 一堆 `upstream timed out`。作者复盘发现：**信号早就在了**——CPU us 长时间 70%、swap 的 pswpin/pswpout 一直没归零、磁盘写入 await 到 45ms，只是没人被通知。

**🔍 问题定位**
排查顺序固定为 **CPU → 内存 → IO**，因为三者互相伪装：IO 等待抬高 `wa`，内存回收推高 `sy`，容器里 `top` 看到的是宿主机。

```bash
top                                            # 先看 us/sy/wa/st 四个数
iostat -xz 1                                   # 设备层：%util / r_await / w_await / aqu-sz
pidstat -d 1                                   # 进程层：哪个进程在读写
iotop -oP                                      # 只显示真在干 IO 的进程
vmstat 1                                       # r 队列、cs、si/so
```

作者现场的 iostat 输出：

```
Device   r/s   rkB/s  r_await    w/s    wkB/s  w_await  aqu-sz  %util
sda     0.50   20.00     1.20 180.00  7200.00    45.00    8.21  99.60
```

```
%util 99.6% 接近满负荷  +  aqu-sz 8.21 队列长期堆着  +  w_await 45ms ≫ r_await 1.2ms
                          ↓
                   写入把设备打满了 → iotop -oP → mysqld DISK WRITE 7.20M/s，IO> 99.8%
```

**💡 解决方案**
判定表（这三列必须一起看，单看一个会误判）：

| 组合 | 判定 | 下一步 |
|---|---|---|
| `%util` 接近 100 + `await` 高 + `aqu-sz` 持续 >1 | **设备饱和**，本地磁盘真打满 | `iotop -oP` / `pidstat -d` 归因进程 → 改 SQL、加批次、错峰 |
| `await` 高但 `%util` 低 | 不是本地过载，**是后端存储延迟**（网络存储、RAID 重建、云盘限速） | 查云盘 IOPS 配额、RAID 状态 |
| `%util` 高 `await` 低（SSD） | SSD 上这一列意义不同，接近 100% 未必是瓶颈 | 看 `await` 与业务 RT，别看 util |
| `wa` 高但 iostat 很闲 | 等待来自 `fsync`/网络文件系统，不是本机盘 | 看 NFS/对象存储调用 |

作者上层还补了两条：**基线用 P50/P95/P99 不用均值**（均值被大量空闲采样拉低，尖峰藏在 P99 里），**告警用「阈值 + 持续时间」**（例如 CPU us >85% 连续 10 分钟才严重，单次尖峰直接通知会被告警风暴淹）。容量规划用峰值外推：`%util` 每周涨 5 个百分点、当前 60%，约 8 周触顶。

**🧠 记忆锚点**
下次「系统卡」：**`top` 看 wa → `iostat -xz` 看 %util/util/await/aqu-sz 三个一起 → `iotop -oP` 归因进程**，别把 iowait 当根因。

**⚠️ 踩坑提醒**
- `iowait` 高只说明「有线程在等 IO」，**不代表那个进程就是根因**（可能是别的进程在狂写）。
- 容器里 `top` 的 CPU/内存是宿主机口径，得看 cgroup 配额；`iostat` 在容器里也是设备全局。
- 旧版 iostat 的列名是 `avgqu-sz`、还有已移除的 `svctm`（不要拿 svctm 做判断）。
- 单次采样尖峰当趋势是典型误判，抓 `iostat -xz 1 5` 五个采样点一起看。

**难度标签**：⭐⭐⭐ 提升

---


---

## 窍门 583：ssh 登录卡十秒才出密码提示——不是网慢，是 sshd 在等 DNS

**📍 场景还原**
Linux 公社等多篇实战（linuxidc.com/Linux/2015-02/113377.htm、cnblogs.com/youxin/p/13548167.html）：`ssh root@10.0.0.5` 敲完就卡住，十来秒后才弹出密码提示，登录进去之后操作反而很快。`ping` 畅通、`telnet 22` 也通——网络没问题，慢在**认证前的准备阶段**。

**🔍 问题定位**
客户端加 `-v`（`-vvv` 更细）看它卡在哪一行，行与行之间的时间差就是耗时段：

```bash
ssh -vvv root@10.0.0.5
# debug1: Remote protocol version 2.0 ...       ← TCP 已建好，卡在这之后
# debug1: SSH2_MSG_EXT_INFO received
# debug3: Authmethod ...                          ← ★ 这一段停十几秒
# debug1: Next authentication method: password   ← 终于出提示
```

服务端配了三处会让它等：**`UseDNS yes`（反向解析客户端 IP，解析不到就要等 DNS 超时，常见 5~15s）、`GSSAPIAuthentication yes`（GSSAPI/Kerberos 认证，每次先试一遍）、PAM 模块**（`pam_systemd`/`pam_faillock`/LDAP 后端）。

**💡 解决方案**

```
TCP 建连 → banner 交换 → KEX → 用户认证(★慢在这) → 会话建立
                                 │
                    ┌────────────┴────────────────┐
              反向 DNS 查询(UseDNS)         GSSAPI 试探
                  DNS 超时最久 → 5/10/15s     Kerberos 不可达 → 等超时
                              解决：/etc/hosts 补条目 / UseDNS no / GSSAPIAuthentication no
```

服务端（`/etc/ssh/sshd_config`）：

```
UseDNS no
GSSAPIAuthentication no
```

```bash
sshd -t && systemctl reload sshd     # 先验语法，用 reload 不用 restart（别把自己连接掐了）
```

客户端（`~/.ssh/config`，只影响自己最安全）：

```
Host 10.0.0.*
    GSSAPIAuthentication no
    ServerAliveInterval 60
```

临时验证是不是 DNS：`/etc/hosts` 把 `10.0.0.5 test-host` 加一条，再 ssh 一次，秒进就坐实是反向解析。

**🧠 记忆锚点**
下次 ssh 登录慢：**`ssh -vvv` 看卡在哪一段，认证前卡 = UseDNS/GSSAPI 超时**，不改网络不改防火墙。

**⚠️ 踩坑提醒**
- 用 `systemctl restart sshd` 是自断后路：你正连着它，会话会被掐（用 `reload`），且改坏了 sshd 起不来就再也登不进去（先 `sshd -t`）。
- 云厂商镜像默认 `GSSAPIAuthentication yes`，是国内机器「登录慢」的头号来源。
- 只解决登录慢会掩盖真正的 DNS 故障：先用 `dig -x <client_ip>` 确认 DNS 服务器本身健康。
- 还需要看 **sftp 也慢** 的场景（同一套配置生效）；容器里的 sshd 配置在 `/etc/ssh/sshd_config.d/` 已被覆盖是常见反转点。

**难度标签**：⭐⭐ 入门

---


---

## 窍门 584：进程「假死」日志不动——strace 看它卡在哪个系统调用上

**📍 场景还原**
多个排查合集里都有这一幕（cnblogs.com/ywdba668/p/18533431、blog.51cto.com/hashlinux/1761031）：服务没崩，线程还在，但日志十几分钟没有新输出；`jstack` 看线程都 OK（或者根本没有 Java 栈可看，是个 Python/Go/自研客户端）。这时候只剩一个问题——**它到底在等什么**。

**🔍 问题定位**
`strace` 把进程和内核之间的每一次交互打出来，**最后停在哪个系统调用，就是它卡的地方**：

```bash
strace -f -p 12345 -tt -T         # -f 跟所有线程，-tt 带时间戳，-T 打印每次调用耗时
# 14:22:01.331 [pid 12346] futex(0x7f..., FUTEX_WAIT_PRIVATE, 0, NULL <unfinished ...>
# 14:22:31.902 [pid 12346] <... futex resumed>) = 0 <14.571023>
# 14:22:31.902 [pid 12346] read(45, <unfinished ...>            ← 又停在 read
```

常见「卡住」对应的系统调用（这张表比读源码快）：

| 最后一句 | 含义 | 往哪查 |
|---|---|---|
| `futex(... FUTEX_WAIT ...)` | 等锁 / 等线程池任务 | jstack 看线程栈、锁竞争、连接池等待 |
| `read(45, ...)` 不起 | 等对端数据（socket/管道） | 对端为什么不说、超时配置有没有设 |
| `connect(...)` 不起 | 建连卡住：DNS / 网络 / 对端没开 | `curl -w`(575)、`ss`、`tcpdump` |
| `write(...)` 不起 | 下游背压，或磁盘满/慢 | 对端消费速度、`df`、`iostat` |
| `epoll_wait(...)` 反复 | **正常**，空闲等事件，说明不是卡在 IO | 去查业务层有没有任务 |
| `open(...)` 慢 | DNS/NFS/权限 | `df -i`(581)、挂载点是否掉线 |

想按系统调用聚合看谁最费时间，用 `-c`：

```bash
strace -fp 12345 -c -q          # Ctrl-C 后打印统计表：调用次数 + 耗时占比
strace -fp 12345 -e trace=network   # 只看网络相关（connect/sendto/recvfrom）
```

**💡 解决方案**

```
快 -> 便宜，先用        ┌─ ss / tcpdump      连接状态、谁在跟它说话
                        ├─ jstack            Java 线程栈
定位手段阶梯            ├─ strace -fp -T     卡在哪个 syscall
                        └─ gdb/perf         栈回溯、CPU 火焰图
重 -> 贵，最后用
```

三条纪律：

1. **生产短打**：`strace` 每次系统调用都是信号+上下文切换，开销可能是 2~5 倍。用 `timeout 10 strace -fp PID -T` 限时抓，抓完立刻停。
2. **只跟关键范围**：`-e trace=network` / `-e trace=openat` 只跟一类，别全量。
3. **权限与容器**：`ptrace: Operation not permitted` 时看 `/proc/sys/kernel/yama/ptrace_scope`（1=只允许父进程），或容器加 `--cap-add=SYS_PTRACE`（K8s 同）。同 uid 是最低门槛。

**🧠 记忆锚点**
下次「进程还在但不动了」：**`strace -fp PID -T` 看最后停在哪一行——futex 等锁、read 等输入、connect 等网络、epoll_wait 说明它很闲**。

**⚠️ 踩坑提醒**
- `strace` 对 IO 密集进程放大明显，别在流量高峰挂一整天。
- `-p` 只跟主线程，看不到子线程，必须 `-f`，否则会得出「它啥也没干」的错误结论。
- `epoll_wait` 在跑不代表没问题，可能只是事件没来（业务逻辑在等 MQ 消息）。
- Java 进程优先 `jstack`/JFR，全程 strace 收益低；strace 是「没有语言层工具时」的底牌。
- 若卡在 `read` 且对端是数据库，除了看对端也要看自己有没有忘记设 socket timeout。

**难度标签**：⭐⭐⭐ 提升

---

### 💡 学习建议

本期十条串起来的是一条**「从外到内」的排障链**，建议按链条记，不要按命令记：

```
 575 curl -w 分段计时   → 先确认慢在 DNS / 建连 / TLS / 服务端 / 传体
         │  某一段异常
         ▼
 576 CLOSE_WAIT / 577 RST / 578 TIME_WAIT  → 用 ss + tcpdump 判断是「应用没关」还是「队列满」还是「端口耗尽」
         │  应用侧的症状
         ▼
 580 ulimit / 581 inode / 579 cron      → 资源与生效边界类问题（静默不生效）
         ▼
 582 iostat / 584 strace                → 设备层与系统调用层归因到具体进程、具体调用
 583 ssh                               → 独立小坑，别忘了还有「认证前 DNS」这种不在业务范围内的慢
```

下一步（建议动手做，不是只读）：

1. **在自己的 WMS 项目机器上把 575 跑一遍**：`curl -w` 打一次真实接口，把七个数字填进那张差值表。这比看十篇「接口优化」文章有用——你会第一次看到「HTTP 建连 + TLS 到底吃了多少」。
2. **`ss -tanp state close-wait | wc -l` 和 `ss -ltn` 当成日常巡检两条命令**。记住 Recv-Q/Send-Q 在 LISTEN 下的含义，这是面试和值班都爱问的点。
3. **以 580 + 581 为警钟：一切「改了没生效」都先问「谁在读这个配置」**。limits.conf 走 PAM、systemd 走 unit，类似「配置不生效」的题型在本知识库前面出现很多次（CI 缓存 key、Nacos bootstrap.yml、prometheus 规则未重载）——这是你已有的知识脉络，可以直接迁移。
4. 进阶方向：把本期 576/577/578 的 TCP 状态机接上之前第 24 个板块「消息队列」的 Rebalance、第 32 板块「K8s 网络」的 conntrack 问题——你会看到同一个内核对象在不同层被不同的人叫不同名字。

---

**来源**：博客园（cnblogs.com/bournex 17061616 curl 时间统计实测 / xhzhang 19400012《TCP 连接问题排查手册》/ ywdba668 18533431 strace 排障 / youxin 13548167 ssh 登录慢）、掘金（7707151816106147891 crontab 四步排查 / 7716551727512436778 Linux 性能瓶颈 10 步）、腾讯云开发者社区（2059925 大量 CLOSE_WAIT / 2772103 crontab 三大原因 / 2802358 句柄不足）、imroc.cc（Kubernetes 排障指南：排查 CLOSE_WAIT 堆积）、Red Hat KB 1257953（limits.conf 对 systemd 服务无效）、unix.stackexchange 345595、jianshu 42eb8c495811、learnku 10048（inode 用满）、linuxidc 113377（ssh 登录慢）、51cto hashlinux 1761031、curl 官方手册 manpage（-w 时间变量）。


---
