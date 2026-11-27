# guacamoleb · 容器能力内核（GitHub Actions 云编译）

给一加7（GM1900 / guacamoleb / sm8150）编一个能跑 Docker、且能开机自启引导的内核。

仓库：<https://github.com/ArcherLiong/op7-kernel>

> **本仓库只负责「内核」这一层。** 从 chroot、dockerd、容器、桥接到桌面快捷方式、
> 三守护的完整部署流程，见 [`docs/REPRODUCE.md`](docs/REPRODUCE.md)。

## ⚠️ 与早期版本的重要变化

早期 README 写着「只改配置，不改代码，不加补丁」——**这已经不成立**。
目前内核侧除了打开容器开关，还包含三项代码级改动（均由 CI 在编译时注入，见下）：

1. `drivers/misc/op7_bootexec.c`：开机探测 `/data/local/boot-services.sh` 并以 root 执行一次；
2. SELinux permissive 窗口：内核域 `u:r:kernel:s0` 在 Enforcing 下无权读 `/data`，
   模块在 exec 前后短暂切 Permissive 并立即恢复；
3. 关闭 `CONFIG_STATIC_USERMODEHELPER`：否则所有 `call_usermodehelper()` 静默返回 0、什么都不执行。

另外 WiFi 驱动改为内建（`CONFIG_QCA_CLD_WLAN=y`），不再是 vendor `.ko` 模块。
**请以 `docker_defconfig.fragment` 与 `.github/workflows/build-kernel.yml` 的实际内容为准。**

## 背景

LineageOS 24 官方内核把容器必需的几个开关关掉了（Android 自己用不到）：

```
CONFIG_PID_NS        is not set   ← 容器根本起不来
CONFIG_USER_NS       is not set
CONFIG_IPC_NS        is not set   (SYSVIPC 也关)
CONFIG_CGROUP_PIDS   is not set
CONFIG_CGROUP_DEVICE is not set
CONFIG_POSIX_MQUEUE  is not set
```

`runc` 在 `clone(CLONE_NEWPID)` 这一步就被内核拒绝，`dockerd` 直接退出。
本流水线用**和官方相同的源码提交**重编一次，打开上述开关，并补上开机引导；
其它尽量不动，以保住 vendor 模块兼容性。

## 关键约束：版本串必须逐字一致

内核 version 串是 `4.14.357-openela-perf-g9f007fac27dc`，`/vendor/lib/modules`
下的 `.ko`（WiFi / 音频 / 触控 / 相机全是模块）在 `insmod` 时比对 vermagic，
其中就含这个串。差一个字就是开机能进系统但没网、没声音。

三个钉死的参数：

| 项 | 值 | 依据 |
| --- | --- | --- |
| 内核提交 | `9f007fac27dce21d29d8230753b71d5634b8a00e` | 官方 boot.img 里的 `-g9f007fac27dc` |
| 版本串 | 由 `docker_defconfig.fragment` 写死 | `CONFIG_LOCALVERSION="-perf-g9f007fac27dc"` + `LOCALVERSION_AUTO=n`，不依赖 `git describe`，不受 `-dirty` 污染 |
| defconfig | `sm8150-perf` + `oplus` + `oplus_non_dynamic` | sm8150-common 的 BoardConfig |

编译器按官方 banner 取 Android clang `r596125`（LLVM 22.0.2，banner 构建号 `15071444`）。
编译器版本**不影响模块兼容**（符号 CRC 由 genksyms 从源码算，vermagic 只看版本串），
只影响 codegen；万一该 clang 目录被上游归档，流水线会退到次新版本并打 warning。

保留 `CONFIG_MODVERSIONS=y`，否则 genksyms 算出的符号 CRC 与 vendor 模块不一致。

## 关键细节

### LTO

官方配置带 `CONFIG_LTO_CLANG=y`，链接器必须是 `ld.lld`。所以 make 传的是 **`LLVM=1`**
而不是 `CC=clang`——后者 `LD` 仍是 GNU ld，LTO 会在链接阶段失败。

LTO 让编译变慢、吃内存。把 `lto` 输入设为 `0` 可快一倍（`LLVM=1` 仍保留），
代价是 codegen 与官方不同，**模块照样能加载**（vermagic 不变），但内核行为不再等于官方版本。

### WiFi 内建

`CONFIG_QCA_CLD_WLAN=y`。用 `.ko` 模块会撞两个坑：vendor 模块 CRC 与自编内核不匹配；
开机 `insmod` 太晚，错过 modem 拉起 `wlan_pd` 的时序（`FW_READY` 永不到）。
编进内核可同时绕开，代价是 Image 增加约 4.3MB（boot 分区余量充足）。

### 开机引导 op7_bootexec

userdebug 固件没有 Magisk 的 `service.sh` 钩子，也没有 init.d / userinit。
CI 在编译时注入 `drivers/misc/op7_bootexec.c`（`late_initcall` 启一个 kthread），
每 5s 探测 `/data/local/boot-services.sh`，发现即以 root 通过
`call_usermodehelper(..., UMH_WAIT_PROC)` 执行一次；脚本缺失时零开销，每次开机最多执行一次。
脚本自身负责等待 `sys.boot_completed` 与网络，并决定起哪些守护。

**当前部署形态是「开机不自动启 Docker」**：UMH 只拉起控制面板、低电看护、桥接看护三个轻量守护；
Docker 由桌面快捷方式一键启停。详见 `docs/REPRODUCE.md` 阶段 D。

## 怎么跑

仓库已建好，直接点：**Actions → build-docker-kernel → Run workflow → Run**

常用输入：

| 输入 | 默认 | 说明 |
| --- | --- | --- |
| `lto` | `1` | 保持官方 LTO；设 0 编译快一倍但 codegen 与官方不同 |
| `sspguard` | `0` | 1=注入 `-fstack-protector-guard=global`，对齐官方 |
| `vanilla` | `0` | 1=不叠加容器选项，配置与官方逐条一致（对照组，排查启动失败用） |
| `pstore` | `0` | 1=开启 PSTORE/ramoops，保存 panic 日志（排崩溃用） |
| `crashdump` | `0` | 1=开启 MINIDUMP+RTB，panic 现场落进 rawdump 分区 |
| `ias` | `0` | 1=LLVM_IAS=1 集成汇编器；4.14 树看不出差异 |
| `clang_build` | `15071444` | 钉死 clang banner 构建号 |
| `kernel_commit` | `9f007fac27…` | 官方构建用的提交，别乱改 |

`lto` 和 `kernel_commit` 一般不用改。全程约 40–60 分钟（LTO 编译占大头）。
跑完在页面底部 **Artifacts** 下载 `boot-*.zip`，解压得到：

```
boot-docker.img        新的 boot 镜像
boot-docker.sha256     校验值
kernel.config          这次实际生效的完整配置
```

> 仓库是 public，Actions 分钟数不计费、runner 是 4 核 16G。
> 转 private 也可（每月 2000 分钟免费额度够跑 30 多次），但降成 2 核 7G，LTO 有一定概率内存不够。

## 刷进手机

在 `oneplus7-server` 目录（`fb.py` 所在处）：

```bash
# 先备份当前 boot（务必）
adb shell 'dd if=/dev/block/bootdevice/by-name/boot_a of=/data/local/boot-backup.img'
adb pull /data/local/boot-backup.img boot-backup.img

python fb.py reboot-bootloader
python fb.py devices
python fb.py flash boot boot-docker.img
python fb.py reboot
```

首次开机比平时慢（1–3 分钟）。

## 刷完必须验四件事

```bash
# ① 版本串必须逐字一致
adb shell uname -r
# 期望: 4.14.357-openela-perf-g9f007fac27dc

# ② 模块加载没有报错（输出为空 = 成功）
adb shell "dmesg | grep -iE 'version magic|disagrees about version'"

# ③ 命名空间齐了（应能看到 ipc mnt net pid user uts 等）
adb shell "ls /proc/self/ns"

# ④ 开机引导有跑（应看到 watcher started / exec / done ret=0）
adb shell "dmesg | grep op7_bootexec"
```

再顺手确认 WiFi、声音、触屏、相机——这几项靠 vendor 模块，出问题一定在上面的 ② 里。

## 回退

原件就在本地：`oneplus7-server/input/lineage/boot.img`

```bash
python fb.py flash boot input/lineage/boot.img
python fb.py reboot
```

刷任何 boot 都不会被 AVB 拦——LineageOS 的 `vbmeta.img` 是空壳
（`flags=0`、无签名、无 hash 描述符，已实测）。
只刷 boot 不动 `/data`，容器、配置、桌面图标都保留。

## 已知取舍 / 红线

- **`CONFIG_USER_NS=y` 放宽了 Android 应用沙箱边界**。这是容器绕不过去的代价，官方内核
  为安全默认关闭。这台机器当服务器用可以接受，主力机别这么干。
- **默认内核没有编 PSTORE**：一旦 panic 拿不到调用栈。需要排查崩溃时把 `pstore` 输入设 1 重编。
- **不要点 qBittorrent WebUI 的设置页 / 保存偏好**：已两次触发整机掉进 Qualcomm 900E
  Crashdump（内核 panic）。改配置请离线写 `qBittorrent.conf`。详见 `docs/REPRODUCE.md` 第 9 节。
- **供电**：仅 500mA USB 供电时，交互瞬间峰值有掉压风险；建议 ≥2A 墙充。

## 排错

| 现象 | 位置 | 处理 |
| --- | --- | --- |
| 没找到 `clang-r596125` | 工具链步骤 | 流水线自动退到次新版本并 warning，看日志确认选了哪个 |
| `verify` 报 MISS | 配置校验 | 看 configure 步骤 merge_config 输出，多半是依赖没满足 |
| 编译报错 | 编译步骤 | 先看第一条 error；若与 LTO/内存有关，把 `lto` 设 0 重跑 |
| `版本串不一致` | 编译收尾 | 说明 `LOCALVERSION` 没生效，**必须**修好再刷，否则没网 |
| UMH `done ret=0` 但脚本没跑 | 开机引导 | 多半 `CONFIG_STATIC_USERMODEHELPER` 没关；看 `docker_defconfig.fragment` 末段 |
| op7_bootexec 报 avc denied | 开机引导 | permissive 窗口没生效；确认 4.14 `selinux_state` backport 访问器可用 |
| 刷完不开机 | — | 回退原件，把 `build-logs` 和失败步骤日志发出来 |

## 完整部署

内核只是第一步。chroot、dockerd、容器、桥接、桌面快捷方式、控制面板与三守护的完整流程：

**<https://github.com/ArcherLiong/op7-kernel/blob/main/docs/REPRODUCE.md>**

新对话接续时直接说「读 `ArcherLiong/op7-kernel` 的 `docs/REPRODUCE.md`，按它继续」即可。
