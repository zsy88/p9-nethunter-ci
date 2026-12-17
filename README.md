# P9 NetHunter Kernel CI（LineageOS 20 / Android 13）

用 GitHub Actions 免费云主机，以 **LineageOS 20 的 4.4.23 内核源码** 为基线，
叠加 `apk0mix5900` 的 Nexmon 原生 monitor/injection 补丁和 NetHunter 驱动配置，
编译出可直接用于 LOS20 的内核 `Image.gz`。

> 你**不需要**上传内核源码、工具链或 ROM：本仓库只有约 20 KB 的文本文件，
> 约 1 GB 的内核源码和约 400 MB 的 LineageOS 官方 clang 都由 GitHub 的云端机器在编译时自己下载。

## 文件说明

```
.github/workflows/build.yml          # 云编译流程
configs/nethunter_los20.fragment     # 叠加在 LOS20 merge_hi3650_defconfig 上的 NetHunter 配置
patches/nexmon-native.patch          # 作者的内置网卡 monitor/injection 补丁（已验证可套用到 LOS20 树）
patches/tzdriver-py3.patch           # 华为 TZdriver CFC 代码生成脚本的 Python 3 兼容修复
patches/los20/0001-verifiedbootstate-green.patch   # LOS20 自带内核补丁
patches/los20/0002-tzdriver-fingerprint-hash.patch # LOS20 自带内核补丁
```

## 使用步骤

### 1. 在 GitHub 网页上新建空仓库

1. 打开 https://github.com/new
2. Repository name 填 `p9-nethunter-ci`
3. 选 **Public**（公开仓库的 Actions 不使用免费额度，时长不限）
4. **不要**勾选 Add a README / .gitignore / license，保持完全空仓库
5. 点 Create repository

### 2. 把本文件夹推上去（只传 20 KB 文本）

在 Windows 上打开 **Git Bash**（或 CMD，把命令里的路径换成你的实际路径）：

```bash
cd "E:/资料/华为P9/p9-nethunter-ci"
git init -b main
git add .
git commit -m "init P9 NetHunter LOS20 CI"
git remote add origin https://github.com/<你的GitHub用户名>/p9-nethunter-ci.git
git push -u origin main
```

- 第一次 push 会弹出浏览器登录 GitHub（或用 Personal Access Token 作为密码）。
- 本次只上传约 20 KB 文本，几乎不占带宽；网络抖动时重试 `git push` 即可。
- 如果不想用命令行：在新建好的仓库页面点 **Add file → Upload files**，
  把 `.github`、`configs`、`patches`、`README.md` 拖进去（`.github` 是隐藏文件夹，
  Windows 资源管理器需开启“显示隐藏的项目”），再 Commit changes。

### 3. 启动云编译

1. 打开 `https://github.com/<你的用户名>/p9-nethunter-ci/actions`
2. 若提示启用 Actions，点 **I understand my workflows, go ahead and enable them**
3. 左侧点 **Build NetHunter kernel for P9 (LineageOS 20)** → 右侧 **Run workflow** → **Run workflow**
4. 约 10–25 分钟跑完（绿色对勾）。编译日志实时可看；失败时把红色步骤的日志发我。

### 4. 下载产物

构建成功后有两条下载路径，任选其一：

- Actions 页面点进本次运行 → 页面底部 **Artifacts** → 下载
  `p9-los20-nethunter-kernel.zip`（内含 `Image.gz`、`build-info.txt`、`config.used`，约 15 MB）
- 或打开仓库的 **Releases** 页面 → `NetHunter LOS20 kernel builds` →
  直接下载 `Image.gz`（支持断点续传，网络不稳时更友好）

下载后把 `Image.gz` 放到 `E:/资料/华为P9/` 下，告诉我，我在本地把它装进
`Lineage20/eva-al10-los20-oneclick-bundle/images/boot.img` 的模板里
（只替换内核数据段，保留 LOS20 的 header 和 cmdline），生成可直接
`fastboot flash kernel` 的 25 MB 镜像。

## 编译流程做了什么

1. 浅克隆 `hisi-oss/android_kernel_huawei_hi3650-8` 的 `lineage-20` 分支（约 1 GB，云端机房下载）
2. 打上 LOS20 的两个内核补丁（verifiedbootstate=green、tzdriver hash）
3. 打上 `patches/nexmon-native.patch`（从 `apk0mix5900` 仓库的 `*.orig` 与修改版生成，
   覆盖 `bcmdhd` 的 `wl_cfg80211.c/.h`、`dhd_linux.c` 和 `net/wireless/nl80211.c`；
   已在本机对 LOS20 对应源文件做过 dry-run，可干净套用）
4. 为宿主机交叉工具补别名：`drivers/hisi/tzdriver/Makefile` 硬编码调用
   `aarch64-linux-android-cpp`、`cfc_codegen.py` 用 `python`，CI 把前者链接到
   `aarch64-linux-gnu-cpp`、后者用 `python-is-python3`，并用 `patches/tzdriver-py3.patch`
   把 CFC 代码生成脚本里的 `has_key`/`filter`/`__hash__` 等 Python 2 写法改成 Python 3；
   同时以
   `merge_hi3650_defconfig` 为底合并 `configs/nethunter_los20.fragment`
   （追加 MAC80211、外置 USB 网卡、USB HID、USB 串口、CAN、SDR 等；
   **保留** LOS20 的 BPF、CGROUP_BPF、EXT4 加密、INITRAMFS_IGNORE_SKIP_FLAG）
5. 修正 4.4 kbuild 的 clang `--prefix` 写法（见下），再用 LineageOS 官方 kernel clang
   `r416183b`（clang 12.0.5，与 LOS20 内核同版本）编译 `Image.gz`
6. 校验必需配置项，上传 Artifact 并附带写入 Release

### 关于编译器与 4.4 kbuild 的 `--prefix` 修正

- 编译器的选择：用 LineageOS 官方的 `android_prebuilts_clang_kernel_linux-x86_clang-r416183b`
  （clang 12.0.5），与 LOS20 现役内核同一版本，**不再用 NDK r23b**。
- 真正的坑：这颗 4.4 内核的 Makefile 里写的是老式 `--prefix=$(GCC_TOOLCHAIN_DIR)`，
  会得到 `--prefix=/usr/bin/`。clang 11 以后（llvm 3452a0d8）只用 `$(prefix)<tool>`
  去找 `as`，于是 `-no-integrated-as` 调到宿主机 x86 的 `/usr/bin/as`，报
  `/usr/bin/as: unrecognized option '-EL'`（脚本里还会顺带出现
  `CONFIG_CC_STACKPROTECTOR_STRONG ... not supported` 的假警告）。
  上游 linux 的修复是 `ca9b31f6`：`--prefix=$(GCC_TOOLCHAIN_DIR)$(notdir $(CROSS_COMPILE))`，
  workflow 在克隆源码后自动把这行 sed 修正。

## 注意

- **不要**在 GitHub 上放你的 `boot.img`、ROM 或任何机身备份；这里只需要上面的文本文件。
- 之后如果修改了 `configs/` 或补丁，再 `git add . && git commit -m "..." && git push`
  就会自动重新编译，无需手动点 Run workflow（也仍可手动触发）。
- 首次验证重点是能开机、内置 Wi-Fi 能进 monitor mode；外置网卡驱动如果个别编译报错，
  按日志把对应选项从 fragment 里去掉再推一次即可。
- RTL8812AU（`CONFIG_88XXAU`）的驱动源码只在作者仓库里、LOS20 源码树中没有，所以这一版
  先不启用它；其他常见外置网卡（RT3070/5370、RTL8187、RTL8XXXU、AR9271、MT7601U 等）都在。
