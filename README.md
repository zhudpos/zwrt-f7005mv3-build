# ZWRT 自用固件构建仓库（ZTE F7005MV3）

这个仓库按 [fxfall/ZWRT#269](https://github.com/fxfall/ZWRT/issues/269) 的思路，
用 GitHub Actions 从 **fxfall/ZWRT 源码** 自行编译 ZTE ZXHN F7005MV3（移动版）
固件，并发布到自己的 GitHub Releases。

> 当前设备已核对：`model = ZTE ZXHN F7005MV3`、`target = zte/zx279133`、
> 分区为 `kernel 16MiB + ubi 233MiB`（249 MiB 大分区布局）。

## 目录结构

```text
zwrt-f7005mv3-build/
├── configs/
│   └── f7005mv3.config            # 机型 + 插件配置
└── .github/
    └── workflows/
        └── build-zwrt.yml         # GitHub Actions 工作流
```

## 使用步骤

1. 在 GitHub 新建一个**空仓库**（例如 `zwrt-f7005mv3-build`）。
   建议设为 **Public**：Actions 免费、Releases 可供 `fwupdate` 在线检查；
   仓库里只放构建配置，**不要放任何密钥/配置备份**。
2. 把本目录的 `configs/` 和 `.github/` 两个目录上传到该仓库。

   网页方式：在仓库页面 `Add file → Create new file`，文件名分别填
   `configs/f7005mv3.config` 和 `.github/workflows/build-zwrt.yml`，把内容粘贴进去并提交。

   或者用 git 命令行：

   ```bash
   git init
   git remote add origin https://github.com/<你的用户名>/zwrt-f7005mv3-build.git
   git add .
   git commit -m "init: ZWRT F7005MV3 build config"
   git push -u origin HEAD:main
   ```

3. 打开仓库的 **Actions → Build ZWRT Firmware (F7005MV3) → Run workflow**。
   默认参数即可：

   | 参数 | 说明 |
   | --- | --- |
   | `config_file` | 默认 `configs/f7005mv3.config` |
   | `ref` | 默认 `master`（仓库当前默认分支；2026-12-31 前叫 `next`，也可填 tag 或 commit SHA） |
   | `enable_ccache` | 默认开启；首次约 45–90 分钟，之后 15–25 分钟 |
   | `all_kmods` | 默认关闭；只有需要自建 kmod 软件源时才勾选 |

4. 构建完成后，在 **Releases**（或 Actions 运行页的 Artifacts）下载：
   - `*zte_f7005mv3-squashfs-sysupgrade.bin`（本次要刷的固件）
   - `*zte_f7005mv3-squashfs-sysupgrade-rN-<hash>.bin`（带 revision 后缀，供 fwupdate 在线升级识别）
   - `*zte_f7005mv3-initramfs.itb`（内存版，备用）
   - `sha256sums`、`*.manifest`、`profiles.json`、`build.config`、`release-checksums.txt`

## 刷机前校验

```bash
# 1) 校验下载文件完整性
sha256sum -c sha256sums

# 2) 确认文件名里是 zte_f7005mv3，且是 squashfs-sysupgrade.bin
ls -lh *zte_f7005mv3*

# 3) 确认 release 说明里的源码 commit 与 build.config 一致
```

## 刷机（当前已是 ZWRT 249MiB 分区，可直接 sysupgrade）

> 刷机前先备份当前配置（之前的备份在 workspace 的
> `config-backup-192.168.1.1-20261229-002420/`），并确认能通过网线/SSH 连到 `192.168.1.1`。

```bash
scp -O *zte_f7005mv3-squashfs-sysupgrade.bin root@192.168.1.1:/tmp/
ssh root@192.168.1.1

# 先做一次校验（只检查不刷写）
sysupgrade -T /tmp/*zte_f7005mv3-squashfs-sysupgrade.bin

# 正式刷写；不加 -n 会保留当前配置
sysupgrade /tmp/*zte_f7005mv3-squashfs-sysupgrade.bin
```

也可以在 LuCI 的 `系统 → 备份/升级 → 刷写新固件` 上传该 `.bin`。

刷完重启后核对：

```sh
cat /etc/openwrt_release          # 末尾应有本次构建的短 commit hash
uname -a                          # 内核应仍为 7.3.10（以本次源码为准）
ubus call system board            # model 应为 ZTE ZXHN F7005MV3
cat /proc/mtd                     # 5 个分区：kernel 16M + ubi 233M
```

如果要在路由器上启用自动更新，把 `fwupdate` 的仓库改为自己的仓库：

```sh
uci set fwupdate.main.repo='<你的GitHub用户名>/<仓库名>'
uci commit fwupdate
```

如果路由器直连 GitHub Release 下载超时，可以给 fwupdate 配本地代理（例如 Prism/mihomo 的混合端口）：

```sh
uci set fwupdate.main.proxy='http://127.0.0.1:7890'
uci commit fwupdate
```

在路由器上执行 `fwupdate check` 后可用 `fwupdate status` 查看是否识别到 Release；工作流发布时会额外生成带 `-rN-<hash>.bin` 后缀的固件，供该插件匹配版本号。

## 关于当前已刷固件的核对结论

- 之前的 vhu231 Mod 系统：`ZWRT 25.12-SNAPSHOT r38569+959-7e5ef9ddf2`，内核 `7.3.10`，
  `target = zte/zx279133`，`model = ZTE ZXHN F7005MV3`。
- 版本里的 `7e5ef9ddf2` **确实是 fxfall/ZWRT 的真实 commit**（2026-12-10），
  不是伪造版本号；说明这份镜像来自上游 ZWRT 源码。
- 但它**不是你自己构建的**，构建者与具体 `.config` 无法核实，且已落后上游
  `next`（2026-12-30 已到 `1016ff1b`；仓库当前默认分支已改为 `master`）约 20 天，因此“是不是正确的”无法从二进制层面证明。
  自己用 GitHub Actions 从上游源码编译，可以解决这一点。
- 当前 `fwupdate.main.repo = cnjn/immortalwrt`。该仓库是面向 SR1010 的
  ImmortalWrt 分支（最新 Release 是 `sr1010-*`），**对 F7005MV3 是在线升级错配**，
  建议刷完自编固件后改成自己的仓库。

## 关于 issue #269 的几个注意点

- 该教程用“轻量配置仓库 + Actions 拉取 ZWRT 源码”的方式，避免 fork 整个
  大仓库导致同步冲突；**不需要 fork ZWRT**。
- 评论区提到的 `all_kmods` 编译失败已在 issue #274 / commit `66c517490b`
  修复，当前源码已包含；不建 kmod 源就不要勾选。
- 评论区提到的 Node.js 20 弃用提示只是 GitHub Actions 运行器的例行提示，
  不影响编译；本模板沿用 issue 中实测过的 `checkout@v4` / `cache@v4` /
  `upload-artifact@v4` / `action-gh-release@v2`。
- 首次编译较慢；ccache 缓存会保存在 Actions Cache 中，后续同步上游或增减插件会快很多。
  GitHub 每个仓库的缓存总额约 10 GB，工作流把 ccache 限制为 4 GB。
- 工作流在 `make defconfig` 后增加了一步“请求的包是否被保留”的校验，
  若未来上游改名/删包会直接报错并列出缺失项，不会静默生成缺少插件的镜像。

## 自定义

- 想要更精简的固件：删除 `configs/f7005mv3.config` 中第 4–7 节里不需要的包，
  只保留机型 3 行 + 第 3 节即可。
- 想跟随上游自动构建：取消工作流中 `schedule` 两行注释。
- 想固定到当前已验证的版本：运行 workflow 时把 `ref` 填成
  `7e5ef9ddf2`（或完整 40 位 SHA）。
- 需要 `make menuconfig` 可视化选包：在本地 Linux/WSL 按 ZWRT 官方
  `docs/build-and-packages/build-guide.md` 操作，再 `./scripts/diffconfig.sh > my.config`。
