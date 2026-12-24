# dipper-kernel-revived — 小米 8 (dipper) 4.9 内核构建（真机可用版）

> **本仓库基于 [Frrostless/dipper-kernel-builder](https://github.com/Frrostless/dipper-kernel-builder)**。
> 我们的全部修改最初以 [PR #1](https://github.com/Frrostless/dipper-kernel-builder/pull/1) 提交回上游，尚未合并，
> 故按上游 main + 我们的全部提交独立成仓维护，完整提交历史（含上游原始提交）原样保留。

为小米 8 (dipper) 构建 Linux 4.9 内核：Droidspaces non-GKI 全支持、vendor 模块兼容（Wi-Fi / 音频开机自启）、
`with_audio` 真机可用（声卡注册、扬声器实测有声）。

## 真机实测状态（dipper · MIUI 12.5.2.0 / Android 10 · Magisk 21.2）

| 项目 | 结果 |
|---|---|
| 声卡注册 | `sdm845-tavil-snd-card`，`/proc/asound/pcm` 含 MultiMedia21/22 |
| 扬声器 | 电池供电外放实测有声 |
| vendor 模块 | wlan + 10 个音频模块开机自启，无 panic |
| Wi-Fi | 正常连接出网 |
| Droidspaces | Requirements 全绿（namespace / cgroup / veth / overlay 等） |
| Magisk root | 保留 |

## 内核 cmdline 必须项

刷机时 boot.img 的 cmdline 在原厂基础上追加两项：

```
module.version_mismatch_ok=1          # vendor 模块 CRC 绕过（opt-in，见下）
firmware_class.path=/vendor/firmware  # 绕过固件 user-helper（对带子目录的固件名异常）
```

注意：`version_mismatch_ok` 是内建代码（KBUILD_MODNAME=`module`）的参数，cmdline 必须
带 `module.` 前缀，裸写 `version_mismatch_ok=1` 静默无效。

## 与上游（原仓库）的差异

对应 [PR #1](https://github.com/Frrostless/dipper-kernel-builder/pull/1) 的四个模块 + CI 修复：

1. **音频：`with_audio` 从"能编译"到"能用"**
   - 音频 techpack 换为 NGK `q-caf` 分支（Q 世代源码，前端 DAI 含 MultiMedia20/21/22/28/29）。
     vendor 声卡驱动 `snd-soc-sdm845.ko` 需要 MultiMedia21/22，原 P 分支 techpack 只提供到 20，
     声卡注册不上（`ASoC: CPU DAI MultiMedia21 not registered`）。
   - 修复构建失败：NGK 的 audio Makefile 删掉了 auto.conf 的 include 注入段（它依赖自带
     defconfig 携带音频选项），用原厂配置构建时音频选项全空，只有无条件编译的 elliptic
     进入内核，vmlinux 链接报 `undefined reference to afe_start_pseudo_port` 等。
     工作流在拷入 techpack 后把 `sdm845auto.conf` 与 `sdm845autoconf.h` 两段 include
     写回 Makefile 开头。
   - 新增 `config/vendor_audio_imports.txt`：vendor 音频模块的导入符号清单，verify 步骤
     据此校验内核导出。

2. **vendor 模块符号 CRC 绕过改为 opt-in**
   - 公开源码与小米内部源码存在不可避免的符号 CRC 差异（实测 vendor wlan 模块 429 个
     导入符号差 206 个，且与编译器无关——GCC 4.9 与 GCC 7.5 产出的 CRC 逐个相同）。
     无条件绕过有安全代价，改为内核参数按需开启：`module.version_mismatch_ok=1`
     （`scripts/patch_module_crc_check.py`）。

3. **构建修复**
   - verify 步骤不再用 `make kernelversion` 取版本（`O=` 构建下会混入子 make 输出），
     改为读 Makefile 的 VERSION/PATCHLEVEL/SUBLEVEL。
   - GCC 4.9 目标（原厂同款编译器）必须显式传 `CC=`，否则命中源码树里只支持 Python 2
     的 `scripts/gcc-wrapper.py` 而崩溃。
   - Clang 构建补 stpcpy 内建声明（`scripts/add_stpcpy_for_clang.py`）。
   - 栈保护 cc-option 探测对 Clang 假阴性导致构建中止，降级为诊断
     （`scripts/patch_stackp_check.py`）。

4. **配置**
   - `config/dipper_stock.config`：从出厂内核 IKCONFIG 抽出的原厂配置，作为 vendor
     兼容基线（公开的 `dipper_user_defconfig` 缺 ANDROID_PARANOID_NETWORK、QTAGUID 等项）。
   - `config/droidspaces.config`：Droidspaces 容器必需项（namespace/cgroup/SysV IPC 等）。

5. **CI**
   - `workflow_dispatch` 支持 targets 矩阵：`stock | droidspaces` 配置 × `gcc | clang | gcc49`
     编译器并行构建，外加 `with_audio` 开关（默认开）。
   - 修复上游 workflow 的两处硬伤：shell heredoc 顶格破坏 YAML 块结构导致 GitHub 无法
     解析工作流；`\$(nproc)` 转义让 `make -j` 收到字面文本。

## 项目结构

```
dipper-kernel-revived/
├── .github/workflows/
│   └── build-kernel.yml        # GitHub Actions 远程编译工作流（矩阵 + with_audio）
├── Dockerfile                  # Docker 镜像定义 (Ubuntu 22.04 + 工具链)
├── docker-compose.yml          # Docker Compose 配置
├── run.ps1 / run.bat / run.sh  # 各平台启动脚本 (Docker)
├── config/
│   ├── dipper_stock.config     # 出厂内核 IKCONFIG 原厂配置（vendor 兼容基线）
│   ├── droidspaces.config      # Droidspaces non-GKI 内核配置片段
│   ├── custom.config           # 自定义内核配置 (CRC、文件系统等)
│   └── vendor_audio_imports.txt# vendor 音频模块导入符号清单（verify 用）
└── scripts/
    ├── build.sh                # Docker 主构建脚本
    ├── setup-wsl.sh            # WSL 本地一键编译脚本
    ├── entrypoint.sh           # Docker 入口脚本
    ├── add_stpcpy_for_clang.py # Clang stpcpy 内建 shim
    ├── patch_module_crc_check.py # CRC 校验降级为 opt-in 参数
    └── patch_stackp_check.py   # 栈保护探测降级为诊断
```

## 快速开始

### 方法 1: GitHub Actions 远程编译 (推荐 - 无需安装任何环境)

1. Fork 或使用本仓库，进入 `Actions` 标签页
2. 左侧找到 `Build Dipper Kernel 4.9 with Droidspaces`
3. `Run workflow`：
   - `kernel_branch`：内核分支（默认 `dipper-q-oss`，可选 o/p/q）
   - `targets`：JSON 列表 `<profile>-<compiler>`，profile 为 `stock`（仅原厂配置）或
     `droidspaces`（原厂配置 + Droidspaces 选项），compiler 为 `gcc`（Linaro 7.5）、
     `clang`（Proton 12）或 `gcc49`（原厂同款 AOSP GCC 4.9）。默认 `["droidspaces-gcc"]`
   - `with_audio`：是否编入音频 techpack（默认开）
4. 等待编译完成（约 15-30 分钟），在构建结果页下载内核 Image 与配置产物
5. 用 magiskboot 以你设备的 boot.img 为载体替换内核后刷入（见下文"刷入内核"）

### 方法 2: WSL Ubuntu 本地编译

以管理员身份打开 PowerShell：

```powershell
wsl --install -d Ubuntu-22.04
```

重启完成初始化后：

```bash
cd /mnt/<项目路径>/dipper-kernel-revived
bash scripts/setup-wsl.sh
```

编译完成后内核文件在 WSL 的 `~/output/` 目录。

### 方法 3: Docker Desktop / Docker Compose

```powershell
.\run.bat --build   # 自动构建内核
.\run.bat           # 进入交互式 Shell
```

```bash
docker-compose up -d
docker exec -it dipper-kernel-revived bash
~/scripts/build.sh
```

## 构建过程

构建脚本会自动执行：

| 步骤 | 说明 |
|------|------|
| 1. 克隆源码 | 从 MiCode/Xiaomi_Kernel_OpenSource 克隆所选分支（默认 dipper-q-oss） |
| 2. 应用补丁 | Droidspaces non-GKI 补丁 + CRC opt-in + stpcpy/栈保护修复；`with_audio` 时拷入 NGK q-caf techpack 并写回 auto.conf include |
| 3. 复制配置 | 原厂 stock 配置 + droidspaces.config + custom.config |
| 4. 编译内核 | 所选编译器（Linaro GCC 7.5 / Proton Clang 12 / AOSP GCC 4.9） |
| 5. 产物校验 | 读 Makefile 取内核版本，校验 vendor 模块导入符号全部可解析 |

## 工具链

| 工具 | 版本 | 用途 |
|------|------|------|
| AOSP GCC | 4.9 | 原厂同款编译器（vendor 兼容性最好） |
| Linaro GCC | 7.5 | 交叉编译备选 |
| Proton Clang | 12 | Clang 构建 |
| magiskboot | latest | boot.img 打包/解包 |

## Droidspaces 配置

本构建启用了 Droidspaces 所需的全部 non-GKI 内核选项：

- **命名空间**: PID, UTS, IPC, Network
- **Cgroup**: Device, PIDS, Memory, Sched, Freezer, NetPrio
- **网络**: VETH, Bridge, Netfilter, NAT, Masquerade
- **文件系统**: OverlayFS, devtmpfs, tmpfs xattr/ACL
- **安全**: Seccomp, User namespace

## 获取原厂 boot.img

```bash
# 手机需要 root + USB 连接
adb shell su -c "dd if=/dev/block/bootdevice/by-name/boot of=/sdcard/boot.img"
adb pull /sdcard/boot.img
```

或从小米 Fastboot ROM（如 V12.5.1.0.QEACNMI 的 tgz）里 `images/boot.img` 直接提取。

## 刷入内核

用 magiskboot 以原厂 boot.img 为载体打包（unpack → 替换 kernel → repack），然后：

```bash
adb reboot bootloader
fastboot flash boot droidspaces-boot.img
fastboot reboot
```

异常时 `fastboot flash boot boot_orig.img` 一键恢复（BL 解锁状态下 boot 分区刷错不会真砖）。

## 常见问题

### Q: 内核编译失败
- `aarch64-linux-gnu-gcc: command not found` → 工具链未正确下载
- `multiple definition of 'yylloc'` → 需要应用 yylloc 补丁
- `-Werror` 相关错误 → 需要应用 fix-Werror 补丁
- `undefined reference to afe_start_pseudo_port` → auto.conf include 没写回（本仓库工作流已处理）

### Q: 刷入后 vendor 模块加载失败 (disagrees about version of symbol module_layout)
公开源码与小米内部源码的符号 CRC 无法对齐（与编译器无关）。本仓库的解法是
cmdline 加 `module.version_mismatch_ok=1`（见上文"内核 cmdline 必须项"）。

### Q: 内核刷入后不开机 (bootloop)
进入 fastboot 模式刷回原厂 boot.img：

```bash
fastboot flash boot stock_boot.img
fastboot reboot
```

### Q: 想要修改内核分支
Actions 的 `kernel_branch` 入参选 `dipper-o-oss` / `dipper-p-oss` / `dipper-q-oss`；
本地构建改 `docker-compose.yml` 的 `KERNEL_BRANCH` 环境变量。

## 参考链接

- [Droidspaces-OSS 内核配置指南](https://github.com/ravindu644/Droidspaces-OSS/blob/main/Documentation/Kernel-Configuration.md)
- [Android Kernel Tutorials](https://github.com/ravindu644/Android-Kernel-Tutorials)
- [Xiaomi 内核开源仓库](https://github.com/MiCode/Xiaomi_Kernel_OpenSource)
- [Proton Clang](https://github.com/ravindu644/proton-12)
- [NGK 内核（音频 techpack 来源，q-caf 分支）](https://github.com/Pierre2324/NGK_android_kernel_xiaomi_sdm845)
- [Magisk](https://github.com/topjohnwu/Magisk)

## 风险提示

刷入自定义内核可能导致设备变砖、数据丢失或其他问题。请确保:

1. 已解锁 Bootloader
2. 已备份原厂 boot.img
3. 了解如何进入 fastboot 模式恢复
4. 接受所有风险
