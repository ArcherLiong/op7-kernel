# 一加 7（GM1900 / guacamoleb）Docker 手机服务器 · 全流程复现手册

> 本文是一台实验机的**从零复现笔记**，覆盖：自编内核 → Debian chroot → dockerd → 容器服务 → 数据桥接 → 桌面一键启停 → 开机守护 → 验收与回滚。
> 最后核对：2026-11-27。基于 2026-11-01 ~ 11-08 的真机实测，含所有踩过的坑与最终生效版本。
>
> **适用面很窄**：仅对该机型 + LineageOS 24 userdebug + 特定内核提交验证过。涉及解锁 bootloader、刷 boot 分区、root 与 SELinux 域操作，有变砖与数据丢失风险，**不要在主力机上照做**。
>
> **脱敏声明**：文中 `<...>` 均为占位符，需自行替换。本文档不含任何口令、访问令牌、Cookie、设备序列号、真实内网地址或本机用户名路径；请勿把 `work/.token`、`.db`、`*.cookie`、`*.img`、运行日志提交到公开仓库。

---

## 0. 约定与占位符

| 占位符 | 含义 | 说明 |
| --- | --- | --- |
| `<ADB>` | PC 上 adb 可执行文件 | 建议写绝对路径；Git Bash 下注意路径转换 |
| `<DEVICE_IP>` | 手机在局域网的 IP | 用于 Homepage 白名单与 PC 侧访问 |
| `<WORKDIR>` | PC 上的项目工作目录 | 存放脚本、镜像与备份 |
| `<QB_PASSWORD>` | qBittorrent WebUI 密码 | **自行设定，绝不写入版本库** |
| `<GITHUB_OWNER>` | 你的 GitHub 账号 | 内核编译仓库的所有者 |

设备上固定不变的路径（非敏感，全文直接使用）：

| 路径 | 用途 |
| --- | --- |
| `/data/local/debian` | Debian 12 arm64 chroot 根 |
| `/data/local/*.sh` | 全部控制/守护脚本 |
| `/data/local/ctl/www` + `cgi-bin` | 本机控制面板 |
| `/data/media/0/docker/{downloads,shared}` | 手机文件管理器可见的数据目录（= `/sdcard/docker`） |
| `/data/local/boot-services.log` | 开机引导日志（每次开机覆盖） |

---

## 1. 最终架构速览

```
开机
 └ 内核 op7_bootexec（kthread 探测脚本 → call_usermodehelper，UMH_WAIT_PROC）
    └ boot-services.sh v6（exec runcon 切到 u:r:su:s0）
       ├ ctl-daemon.sh     → busybox httpd 仅听 127.0.0.1:8082 + 命令队列 worker
       ├ battery-guard.sh  → <15% 且未充电 pause 容器，插电/≥20% unpause
       └ bridge-retry.sh   → CE 解锁后补桥接、每 30s 做 Homepage 自愈
    └ Docker 默认【不启动】（除非存在 /data/local/.docker-autostart）

用户点桌面「Docker 开关」
 └ http://127.0.0.1:8082/cgi-bin/toggle
    → CGI 写 /data/local/ctl/queue/*.cmd（5 秒去重）
    → ctl-daemon 以 root 执行 docker-ctl.sh start
       ├ containerd-clean.sh（清两层 runtime 残留）
       ├ start-dockerd.sh（私有 mount ns + 策略路由）
       ├ docker start 全部已有容器
       ├ docker-bridge.sh（把 /sdcard/docker 挂进 dockerd 的 ns）+ restart qbittorrent
       └ hp-heal.sh（Homepage 缺席则重建）
```

几个"为什么"，改架构前务必先读：

| 设计 | 原因 |
| --- | --- |
| 容器一律 `network_mode: host` | 该 Android 内核网桥转发存在**内核级静默丢包**（帧到 docker0 但 `ip_rcv` 不执行），`ports` 映射无效；host 网络实测全通 |
| dockerd 跑在 `unshare -m` + `make-rprivate` | runc 要 `pivot_root`，挂载树若含 locked/shared 副本必报 EINVAL；且避免挂载泄漏回全局 |
| 控制面板用 CGI 队列而非直接跑脚本 | CGI 是 httpd 的短命子进程，启动 Docker 要 30–60s，易超时/SIGHUP；队列让点图标立即返回 |
| 8082 只听 `127.0.0.1` | 设备无 `/system/bin/su`，App 无法直接跑 root 脚本；只暴露给本机浏览器即可，PC 侧访问不到是**预期行为** |
| 三个守护允许开机自启 | 它们不含 Docker；否则快捷方式没人接、低电没人管、解锁后桥接没人补 |
| 锁用「目录 + pid 文件 + cmdline 判活」 | 内核 panic / 长按电源不会执行 `trap`，纯目录锁会残留，导致开机后守护全体误判"已有实例"退出 |

---

## 2. 前置条件与材料

**设备侧**

- 一加 7 GM1900，bootloader 已解锁，刷 LineageOS 24 userdebug（`adb root` 可用，SELinux 域 `u:r:su:s0` 存在）
- **无 Magisk / 无 `/system/bin/su`**；root 全部来自 `adb root` 与内核 UMH
- 已备份官方 `boot.img`（回滚用），`/data` 有足够空间（实测 200G+ 可用）
- 建议全程接 **≥2A 墙充**，不要只靠 PC USB 口（见第 9 节）

**PC 侧**

- adb / fastboot 通道（本项目的 `fb.py` 用 pyusb 直连 fastboot bulk 端点，Windows 下免驱动）
- Python 3（解 rootfs、刷机、CI 监控）
- curl（探测设备服务时加 `--noproxy '*'`，否则会被本机 HTTP 代理误导成 000/502）
- 可选：sqlite3 命令行（改 Launcher 数据库）

**网络源**（大陆环境实测）

| 用途 | 可用源 |
| --- | --- |
| Debian arm64 rootfs | TUNA LXC 镜像 `debian/bookworm/arm64`（约 90MB，校验 sha256） |
| Docker Hub 镜像 | 必须加前缀 `docker.m.daocloud.io/`（直连超时）；也可用飞牛源 `docker.fnnas.com` |
| 例外 | `gethomepage/homepage` **不在** daocloud 白名单，用 `ghcr.io/gethomepage/homepage:latest`（含 arm64 清单） |
| compose v2 二进制 | GitHub Releases 直连常失败，走 `ghfast.top` 等代理镜像 |
| DNS | 国内公共 DNS（如 223.5.5.5 / 119.29.29.29） |

---

## 3. 阶段 A：编一个能跑容器、且能开机引导的内核

### A.1 云编译

内核源码编译放在 GitHub Actions（public 仓库免分钟费、4 核 16G runner），仓库：`https://github.com/<GITHUB_OWNER>/op7-kernel`。

> ⚠️ **该仓库 README 停留在早期版本，写着"只改配置、不改代码"，已经不成立。** 后续为开机引导加入了 `drivers/misc/op7_bootexec.c` 与 SELinux permissive 窗口。以 fragment 与 `scripts/build.sh` 的实际内容为准。

四个必须都在的内核变更：

1. **容器开关**：`CONFIG_PID_NS / USER_NS / IPC_NS / CGROUP_PIDS / CGROUP_DEVICE / POSIX_MQUEUE` 打开（官方默认全关，`runc` 在 `clone(CLONE_NEWPID)` 就被拒）。
2. **WiFi 驱动内建**：`CONFIG_QCA_CLD_WLAN=y`。用 `.ko` 模块会撞两个坑：vendor 模块 CRC 与自编内核不匹配，且开机 `insmod` 太晚、错过 modem 拉起 `wlan_pd` 的时序（FW_READY 永不到）。编进内核可同时绕开。
3. **版本串逐字一致**：`4.14.357-openela-perf-g9f007fac27dc`。`/vendor/lib/modules` 下的模块靠 vermagic 校验，差一字就是能开机但没网没声音。用 `CONFIG_LOCALVERSION` 写死 + `LOCALVERSION_AUTO=n`，别依赖 `git describe`。
4. **开机引导 `op7_bootexec`**：kthread 每 5s 探测 `/data/local/boot-services.sh`，发现即以 root 通过 `call_usermodehelper(..., UMH_WAIT_PROC)` 执行一次。这里有两个独立拦路虎，缺一不可：
   - `CONFIG_STATIC_USERMODEHELPER=y` 且 path 为空 → **所有 UMH 静默返回 0 不执行**，日志表现为 `done ret=0` 且只隔几微秒。必须关闭：`# CONFIG_STATIC_USERMODEHELPER is not set`。
   - 内核域 `u:r:kernel:s0` 在 Enforcing 下无权读 `/data` → 模块需在轮询/exec 前后短暂切 Permissive 并立即恢复（该树是 4.14 + selinux_state backport，用 `enforcing_enabled()/enforcing_set()` 访问器，不是高版本包装函数）。

另外：`CONFIG_LTO_CLANG=y` 时 make 必须传 `LLVM=1`（不是 `CC=clang`），否则 `LD` 仍是 GNU ld，链接 LTO 必失败。编译器按官方 banner 钉死 Android clang 版本。

### A.2 刷入与验收

```bash
# 先备份当前 boot（务必！）
<ADB> shell 'dd if=/dev/block/bootdevice/by-name/boot_a of=/data/local/boot-backup.img'
<ADB> pull /data/local/boot-backup.img <WORKDIR>/boot-backup.img

python fb.py reboot-bootloader
python fb.py devices
python fb.py flash boot boot-docker.img
python fb.py reboot
```

```bash
<ADB> shell uname -r                       # 版本串必须逐字一致
<ADB> shell 'ls /proc/self/ns'             # ipc mnt net pid user uts 共 6~7 项
<ADB> shell "dmesg | grep -iE 'version magic|disagrees about version'"   # 应为空
<ADB> shell "dmesg | grep op7_bootexec"    # watcher started / exec / done ret=0
```

刷任何 boot 都不会被 AVB 拦（该 ROM 的 `vbmeta.img` 是 `flags=0` 空壳，无签名无 hash 描述符）。

### A.3 修 WiFi「连接受限」

两个独立原因，都修：

```bash
# ① 联网检测默认连 Google（大陆不可达）
<ADB> shell settings put global captive_portal_http_url  https://connect.rom.miui.com/generate_204
<ADB> shell settings put global captive_portal_https_url https://connect.rom.miui.com/generate_204
<ADB> shell settings put global captive_portal_fallback_url http://connect.rom.miui.com/generate_204
# ② 曾遇到系统时间慢 33 小时导致证书校验失败 → 校准时间
```

### A.4 回滚（只刷 boot，不动 `/data`）

```bash
python fb.py flash boot <WORKDIR>/boot-backup.img && python fb.py reboot
```

---

## 4. 阶段 B：Debian chroot 与 dockerd

### B.1 部署 rootfs

从 TUNA 取 LXC 版 `debian/bookworm/arm64` rootfs。若 PC 与手机都没 `xz`，用 Python `lzma` 先解成 `.tar` 再推。

```bash
<ADB> shell 'mkdir -p /data/local/debian'
<ADB> push debian12-arm64-rootfs.tar /data/local/debian/     # Windows/Git Bash: cygpath -w + MSYS_NO_PATHCONV=1
<ADB> shell 'cd /data/local/debian && tar xf debian12-arm64-rootfs.tar && rm -f debian12-arm64-rootfs.tar'
```

`debian-env.sh` 做四件事，**顺序不能乱**：

1. 先把 chroot 根 **bind 到自身**（docker 解镜像层要 remount `/` 为 rslave，根不是挂载点会 EINVAL）；
2. 再挂 `proc` / `sys` / `dev` / `dev/pts`（`/dev` 用宿主整树 bind，别用 toybox 的 `-o bind -t tmpfs` 混写，会挂成空 tmpfs）；
3. LXC rootfs 的 `/etc/resolv.conf` 是指向 `/run` 的**断链**，必须 `rm -f` 后重写；
4. chroot 内所有命令用 `env -i PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`，否则继承 Android PATH 导致 `rm`/`ls` not found。

```bash
<ADB> shell 'sh /data/local/debian-env.sh'
<ADB> shell 'chroot /data/local/debian /usr/bin/env -i PATH=/usr/sbin:/usr/bin:/sbin:/bin /bin/sh -c "apt update && apt install -y docker.io busybox-static iproute2 curl"'
<ADB> shell 'cp /data/local/debian/bin/busybox /data/local/busybox'   # 宿主侧 nsenter/mount 要用
```

### B.2 启动 dockerd（`start-dockerd.sh`）

关键参数与宿主侧修复：

| 项 | 值 / 做法 | 为什么 |
| --- | --- | --- |
| mount ns | `unshare -m` + `mount --make-rprivate /` | runc `pivot_root` 前提，防挂载泄漏 |
| cgroup | tmpfs 上挂 `blkio cpu cpuacct devices freezer pids` | `cpuset` 被 Android 占用、`memory` 被 cgroup2 占用，必须排除 |
| 环境 | `TMPDIR=/tmp` | 继承 Android 的 `/data/local/tmp` 会让 `docker exec` 失败 |
| dockerd | `--storage-driver=overlay2 --iptables=false --ip6tables=false --exec-opt native.cgroupdriver=cgroupfs --registry-mirror=...` | 见上表镜像源 |
| NAT | 宿主 `iptables -t nat` 给 `172.17.0.0/16` MASQUERADE | 用 Android 自带 iptables（Debian 的在这内核上写不进） |
| 策略路由 | `ip rule add to 172.17.0.0/16 lookup main pref 5000`；`ip rule add iif docker0 lookup <wlan0表号> pref 5001` | Android 把 mark=0 的本机流量在 main 表之前劫到 wlan0 表；main 表又没默认路由。规则用 **chroot 内 iproute2**（toybox `ip` 不支持 `rule add`），wlan0 表号开机动态解析 |

```bash
<ADB> shell 'sh /data/local/start-dockerd.sh'
<ADB> shell 'chroot /data/local/debian /usr/bin/docker run --rm --network host hello-world'
```

> 即使策略路由补全，**网桥模式仍有静默丢包，未根治**。所有服务一律 `network_mode: host`，这是本项目最重要的架构约束。

---

## 5. 阶段 C：容器服务与数据桥接

### C.1 compose v2 插件

放进 chroot 的 `/usr/local/lib/docker/cli-plugins/docker-compose`（`docker compose` 可用），GitHub Releases 直连失败时走代理镜像。

### C.2 服务清单（全部 `network_mode: host` + `restart: unless-stopped`）

| 容器 | 端口 | 备注 |
| --- | --- | --- |
| qbittorrent | 8080 / BT 6881 | 镜像 `docker.m.daocloud.io/linuxserver/qbittorrent`；配置在 chroot `/opt/qbittorrent/config`；下载目录 `/data/downloads` |
| portainer | 9000 / 9443 | 挂 `/var/run/docker.sock`；数据在 `/opt/portainer` |
| homepage | 3000 | **必须** `HOMEPAGE_ALLOWED_HOSTS=<DEVICE_IP>:3000,<DEVICE_IP>`，否则局域网访问 400 `Host validation failed`；关闭自带 healthcheck |
| dozzle | 8081 | 新版无 `DOZZLE_PORT`，用 `DOZZLE_ADDR=:8081`（默认 :8080 会与 qB 冲突） |
| uptime-kuma | 3001 | `UPTIME_KUMA_PORT=3001`；关闭 healthcheck |

**healthcheck 一律关掉**：本环境 `dockerd` 在 chroot 私有 mount ns 内，runc exec 无法 `chdir /app`，镜像自带探针必失败并显示**假 unhealthy**（服务本身正常）。

配置/数据放 chroot 内 `/opt/...`，**不要放 `/sdcard`**——开机解锁前那是 FBE 加密态。

### C.3 qBittorrent 的坑（v5.x）

- API 键名是 `add_trackers` / `add_trackers_enabled`（配置文件里才叫 `AutoAddTrackers*`）；
- 登录成功返回 **204 空体**，Cookie 名带 WebUI 端口后缀（不是老版本固定的 `SID`）；
- `setPreferences` 必须带 `Origin` + `Referer`，否则 Forbidden；
- 首启随机临时密码在容器日志 `temporary password is provided for this session`；之后用 API 设成 `<QB_PASSWORD>`；
- **改语言/改偏好请离线改 `qBittorrent.conf`**（`[Preferences]` 段下 `General\Locale=zh_CN`），见第 9 节红线。

### C.4 数据桥接（`docker-bridge.sh`）

目标：容器写的文件能在手机文件管理器 `/sdcard/docker/` 看到。

```
真实源      /data/media/0/docker/{downloads,shared}
挂载目标    /data/local/debian/data/{downloads,shared}   ← 注意带 chroot 前缀
执行位置    /data/local/busybox nsenter -t $(pidof dockerd) -m -- mount -o bind ...
```

四个必须记住的点：

1. `/sdcard` 是 FUSE 视图，**不能**作 bind 目标，真实存储是 `/data/media/0`；
2. dockerd 在 `rprivate` 私有 mount ns，全局 ns 里挂它**看不见**，必须 `nsenter` 进它的 ns 挂；
3. dockerd 是 chroot 到 `/data/local/debian` 的，所以容器 volume 源 `/data/downloads` 在 ns 视角的真实路径是 `/data/local/debian/data/downloads`。早期版本误挂到全局 `/data/downloads`，挂载表看着成功、容器却一直写进 chroot 内的普通目录；
4. `/proc/<dockerd>/mounts` 显示的是 **chroot 相对**路径，判断幂等要用 `nsenter -t <pid> -m -- grep ... /proc/self/mounts`（全局视角），且必须精确匹配 `" /data/local/debian/data/<x> ext4"`——宽松 `grep 'downloads|shared'` 会命中系统自带的 `unshared_obb`，让看护永远不补桥接。

**验证桥接不要用 `docker exec`**：本环境 exec 进程的 mount ns 视角异常，`ls /downloads` 会报不存在，但桥接其实是好的。用 `docker cp qbittorrent:/downloads/<file>` 或看容器 init 的 `/proc/<State.Pid>/mountinfo`。

**FBE 限制**：设备设了安全锁屏时，重启后 `/data/media/0` 处于 CE 加密态，未解锁前 `/sdcard` 都不存在。不要试图绕过——交给 `bridge-retry.sh` 在解锁后自动补。

---

## 6. 阶段 D：最终交互架构（开机不自启 + 桌面一键启停）

### D.1 `boot-services.sh` v6（内核 UMH 唯一入口）

```sh
# 开头必须有域自举：UMH 拉起的进程继承 u:r:kernel:s0，
# exec 不改 PID 因此 UMH_WAIT_PROC 仍阻塞，permissive 窗口照常覆盖。
CUR=$(cat /proc/self/attr/current | tr -d '\000')
[ "$CUR" = "u:r:kernel:s0" ] && exec runcon u:r:su:s0 /system/bin/sh /data/local/boot-services.sh
```

顺序：等 `sys.boot_completed` → **清理异常关机残留**（4 个 lock 目录、未消费的 `*.cmd`、`.battery-paused`、测试覆盖文件）→ 拉起三个守护并按 pid 自检 → 检查 `.docker-autostart`（默认不存在，**不启 Docker**）→ 输出自检。

> 残留清理不是可选项：内核 panic 后目录锁不会走 `trap`，旧版开机三守护全部误判"已有实例，退出"，控制面板与低电/桥接看护全失效。

### D.2 三个守护

| 脚本 | 行为 | 易错点 |
| --- | --- | --- |
| `ctl-daemon.sh` | `busybox httpd -f -p 127.0.0.1:8082 -h /data/local/ctl/www`，每 2s 消费队列并跑 `docker-ctl.sh` | 进程名是 `busybox`，`pidof httpd` **恒假**，存活要按 8082 端口探测；`trap` 的 INT/TERM 必须显式 `exit 0` |
| `battery-guard.sh` | 60s 轮询，`<15%` 且未充电 → `docker pause` 全部；插电或 `>=20%` → `unpause` | 状态文件防抖动；`paused` 不算故障，自愈脚本必须排除 |
| `bridge-retry.sh` | 30s 轮询：CE 解锁且 ns 内桥接 <2 → 补桥接 + restart qB；调 `hp-heal.sh` | 一键启停期间（`.docker-ctl.lock` 存在）必须跳过，避免并发 mount |

`hp-heal.sh`：Homepage 非 running 且非 paused → `docker rm -f` + `containerd-clean.sh` + `compose up -d homepage`。

`containerd-clean.sh` v2：**两层**残留都要清，只清第一层会在硬崩溃后报 `container with given ID already exists`：

```
/var/run/docker/containerd/daemon/io.containerd.runtime.v2.task/moby/<id>
/var/run/docker/runtime-runc/moby/<id>
```

只删没有对应运行中容器的目录；chroot 内务必显式给 `PATH`。

### D.3 `docker-ctl.sh`（唯一 Docker 入口）

`status | start | stop | toggle`，目录锁防并发。

- `start`：清残留 → `start-dockerd.sh` → 等就绪（最多 80s）→ `docker start $(docker ps -aq)`（被显式停过的容器，`restart: unless-stopped` **不会**自动拉起）→ 重做桥接（dockerd 一停 ns 内挂载就丢）→ `hp-heal.sh`；若 CE 未解锁，桥接交给看护。
- `stop`：`docker stop` → kill dockerd/containerd/shim → 清 pid/sock → 清 runtime 残留。

### D.4 桌面快捷方式（Launcher3 DB）

设备无浏览器"添加到主屏幕"能力，直接写 `favorites` 表。两个图标放**第一页** `screen=0, (0,0)` 与 `(1,0)`。

```sql
-- 关键：itemType=0；URL 必须作为 URI 主体放在 #Intent; 之前
UPDATE favorites SET itemType=0, screen=0, cellX=0, cellY=0,
 intent='http://127.0.0.1:8082/cgi-bin/toggle#Intent;action=android.intent.action.VIEW;launchFlags=0x10200000;package=org.lineageos.jelly;component=org.lineageos.jelly/.MainActivity;end'
WHERE _id=12;   -- 「Docker 开关」

UPDATE favorites SET itemType=0, screen=0, cellX=1, cellY=0,
 intent='http://127.0.0.1:8082/#Intent;action=android.intent.action.VIEW;launchFlags=0x10200000;package=org.lineageos.jelly;component=org.lineageos.jelly/.MainActivity;end'
WHERE _id=13;   -- 「Docker 控制台」
```

坑：

- Android 17 的 Launcher3 里 `itemType=1`（旧式 shortcut）**根本不调 `parseIntent`，静默跳过**；`itemType=0` 解析失败则直接删行；
- 手写 `#Intent;...;data=http://...;...;end` 会报 `URISyntaxException: unknown EXTRA type`，URL 必须放 `#Intent;` **之前**；可用 `am to-uri -a VIEW -d http://127.0.0.1:8082/ -n <浏览器包名>/<Activity>` 让系统生成标准格式；
- URL **不要带 `?` / `=`**，Intent URI 转义会吃掉 query → 用 `/cgi-bin/{toggle,start,stop}` 这类 path 入口；
- 浏览器恢复/重放标签页会重复 GET toggle 导致状态翻两次 → `toggle` 加 5 秒去重；
- 改 DB 前备份，保持原 owner/权限；无屏幕验证法：`kill -9 $(pidof com.android.launcher3)` → `am start -a MAIN -c HOME` → `logcat -d | grep "Adding view"`，出现 `#c}` / `#d}` 即图标已渲染。

### D.5 恢复"开机即完全体"

```bash
<ADB> shell 'touch /data/local/.docker-autostart'    # 想关掉：rm 这个文件
```

---

## 7. 验收清单（真机冷启动）

| # | 检查 | 期望 |
| --- | --- | --- |
| 1 | `dmesg \| grep op7_bootexec` | `watcher started` → `exec` → `done ret=0`，且 exec/done 间隔 **十几秒以上**（瞬时返回 = UMH 被 `STATIC_USERMODEHELPER` 吞了） |
| 2 | `/data/local/boot-services.log` | 本次开机新生成；`domain: u:r:su:s0`；三守护 `OK (pid ...)`；`控制面板(8082): 200`；`[3] Docker 开机自启已关闭` |
| 3 | 开机后 `getprop sys.boot_completed`、`sh /data/local/docker-ctl.sh status` | `1` / `stopped`，`dockerd`/`containerd` 均无 |
| 4 | 端口 | 3000/3001/8080/8081/9000 全 000；8082 在**设备侧** 200、PC 侧 000 |
| 5 | 三个守护 | 各 1 实例、`u:r:su:s0`、`getenforce` = Enforcing、docker 相关 `avc: denied` = 0 |
| 6 | 桌面 | 第一页两个图标；`Adding view` 出现 `#c}` `#d}` |
| 7 | 点「Docker 开关」 | 约 15–20s 后 `running (containers=5)`，五容器全 Up |
| 8 | 解锁屏幕后 | 桥接挂载数 M=2，`docker cp` 双向读写通过 |
| 9 | PC 直连 | 3000/8080/8081/9000 = 200、3001 = 302、Homepage 四卡片齐全 |

```bash
# 解锁后精确核对桥接（不要用 docker exec）
<ADB> shell '/data/local/busybox nsenter -t "$(pidof dockerd)" -m -- /system/bin/sh -c \
 "grep -c \" /data/local/debian/data/downloads ext4\" /proc/self/mounts; \
  grep -c \" /data/local/debian/data/shared ext4\" /proc/self/mounts"'
```

---

## 8. 崩溃与异常后的修复手册

硬崩溃（内核 panic / 长按电源）不会走任何清理流程，实测会留下这些：

| 症状 | 根因 | 修复 |
| --- | --- | --- |
| 8082 不通、低电/桥接看护失效 | 三个目录锁残留，守护误判已有实例 | `boot-services.sh` v6 开机统一清；或手动删锁目录 + 重启三脚本（锁内 pid 判活会自动清理陈旧锁） |
| 4 个容器 `Exited(255)` / `container with given ID already exists` | `runtime-runc/moby` 残留（v1 清理脚本只清了 containerd 那层） | 跑 `containerd-clean.sh` v2，再 `docker start` |
| Homepage 容器 created 但从未启动、日志 0 字节 | `io.containerd.runtime.v2.task/moby/<id>` 残留使 shim `mkdir ... file exists` | `hp-heal.sh`：`docker rm -f` + clean + `compose up -d` |
| Portainer 无限重启，`unexpected end of JSON input` | 崩溃把 `/opt/portainer/docker_config/config.json` 截断成 **0 字节** | 写入合法 `{}`、`chmod 600`、重启容器（原文件先备份） |
| `EXT4-fs ... orphan inodes deleted / recovery complete` | 硬断电 | 正常 journal 自愈，无需干预 |

---

## 9. 已知问题与红线 ⛔

1. **绝不要打开 qBittorrent WebUI 的设置页、也不要点保存偏好。** 实测两次（手机 Jelly 打开设置、PC 浏览器换语言 `setPreferences`）都在 60 秒内把整机打进 Qualcomm Crashdump（`PID_900E` / QUSB_BULK），屏幕全黑、adb/WiFi/所有服务全断。两端都崩 → 已排除 WebView 渲染；共同点收窄为「设置页交互时的 `/downloads` bind mount 路径校验（sdcardfs 之上）」或「瞬时负载/供电掉压」。**没有定案**（见下条）。改语言/改偏好一律离线改 `qBittorrent.conf` 再重启容器；浏览器 Ctrl+F5 才看得到语言变化。
2. **这个内核没编 `CONFIG_PSTORE`，`/sys/fs/pstore` 不存在** → panic 调用栈根本不留存；`logcat -L`、dropbox、tombstone 也都没有崩溃前记录。想定性需重编内核开 `CONFIG_PSTORE_RAM`，或在 900E 时用 QPST 抓 RAM dump。10 分钟黑匣子观测（7079 行 logcat、478 次 2s 探针）显示**常态跑 Docker 完全稳定**：零 panic/OOM/EXT4/I/O 异常，电池 4289–4395mV、24–25°C、无采样断档 → 已排除「启动即崩」「OOM」「低电」「过热」。
3. **900E 不是变砖**：`VID_05C6&PID_900E` 是高通诊断/Crashdump 模式，设备管理器显示 Error 只是 PC 缺驱动。恢复：拔 USB → **只按电源 20–30 秒**（别碰音量键）→ 见 logo 松手。⚠️ **禁止** MSM / QFIL / 任何"一键救砖包"、禁止 recovery wipe/factory reset、别乱装 9008 驱动刷包——这些会清 `/data`。长按重启不擦数据。
4. **供电**：`dumpsys battery` 曾长期显示 `USB powered / Max charging current: 500000`（仅 2.5W）。5 容器 + WiFi 峰值可能超过它，老化电池瞬时压降 → PMIC 复位是候选根因之一。**务必用 ≥2A 墙充，别只插 PC USB 口**。
5. `docker exec` 的挂载视角在这台设备不可信（见 C.4）；`docker stats` 的 CPU/内存全 0 是 cgroup 残缺，不能当耗电依据。
6. PC 探测设备端口一律 `curl --noproxy '*'`；Git Bash 下 `adb push/pull` 的本地路径要 `cygpath -w` + `MSYS_NO_PATHCONV=1`；多个 adb 调用要串行，并行会互重启 daemon。
7. 安全代价：`CONFIG_USER_NS=y` 放宽了 Android 应用沙箱边界；控制面板虽只听本机，但本机上任何 App 都能请求 8082。仅适合专用服务器设备。

---

## 10. 给「新对话」的接续说明

- 本文档描述的是**流程与决策依据**，脚本正文当前仍存放在设备 `/data/local/` 与本机工作目录，**尚未纳入 GitHub 版本库**。要真正做到「clone 即复现」，还需把 `deploy/`（全套 `.sh`）、`compose/`（qB 与 home-stack 的 yml）、`ctl/www/` 与 CGI 一并提交（下一步）。
- 当前公开仓库 `https://github.com/<GITHUB_OWNER>/op7-kernel` **只包含内核编译流水线**（workflow、`*.fragment`、`scripts/build.sh`、README），最后推送于 2026-11-06；之后所有 Docker 部署、桌面快捷方式、守护脚本与崩溃修复都没上传。且该 README 与实际内核代码不一致（见 A.1）。
- 新对话最快的接续方式：给一句「读 `<仓库地址>/docs/REPRODUCE.md` 与仓库里的脚本，按第 7 节验收当前状态」，并确认 GitHub 连接可用。若在同一个本地工作区，还可以读 `.workbuddy/memory/2026-11-01 ~ 11-08.md` 的逐日工作日志与 `work/` 下的脚本/日志（含失败尝试，需自行辨别旧版本）。
- **不要把**这些内容提交到公开仓库：`work/.token`（曾含访问令牌，建议直接作废重签）、`*.cookie`、含明文口令的 `qb-*.sh`/`prefs*.json`、`launcher*.db`、`*.img`、`*.zip`、含内网地址与序列号的运行日志。本文已把口令、令牌、真实 IP、序列号、本机用户名路径全部替换为占位符。

---

## 11. 设备侧文件清单（便于核对成果是否还在）

| 路径 | 用途 |
| --- | --- |
| `/data/local/{boot-services,start-dockerd,debian-env,docker-bridge,docker-ctl,ctl-daemon,battery-guard,bridge-retry,hp-heal,containerd-clean,set-qb-locale}.sh` | 引导 / 引擎 / 桥接 / 控制 / 守护 / 修复 |
| `/data/local/ctl/www/index.html` + `cgi-bin/{ctl,status,toggle,start,stop}` | 本机控制面板 |
| `/data/local/ctl/queue/` | 命令队列 |
| `/data/local/debian/opt/{qbittorrent,portainer,home-stack}/` | 容器配置与数据 |
| `/data/media/0/docker/{downloads,shared}` | 手机可见的业务数据 |
| `/data/data/com.android.launcher3/databases/launcher.db` | 桌面两个快捷方式 |
| `/data/local/*.log` | 引导与各守护日志 |
| `/data/local/.docker-autostart` | 存在则恢复开机自启（默认不存在） |
