# CDL5 备用板恢复包（PCIe 禁用）

本仓库发布的是 CDL5 备用板兼容恢复包。设备树禁用了 PCIe，默认需要通过 `ttyPS0` 设置本次启动的 root 口令。需要 PCIe 或无法使用 `ttyPS0` 的正式板，应使用适配正式板的启动文件。

本包基于 2026-12-06 `cdl5_ctrl` 板端系统。位流版本为 `0x26111901`，采集速率为 10 kHz。下载的 ZIP 可直接解压。

## 下载与恢复

1. 在 [GitHub Release](../../releases/tag/2026-12-06-cdl5-ctrl-public-recovery) 下载 `board-2026-12-06-cdl5-ctrl-public-recovery-pcie-disabled-sd-ro-ssh-ram-sd-password.zip` 和同名 `.sha256` 文件。核对 ZIP 的 SHA-256，解压后再按 `SHA256SUMS` 核对文件。
2. 将 `BOOT.BIN`、`boot.scr`、`image.ub`、`root-home-public.tar.gz` 和它的 `.sha256` 一起放到 SD 启动分区的 FAT 根目录。升级已有系统前，先备份原启动文件。
3. 板上需要卷标为 `CDL33_DATA` 的可读写 ext4 数据分区。恢复包会挂载该分区，不会替用户初始化或格式化 eMMC。
4. 连接板端 `ttyPS0` 串口（115200，8N1），然后开机。U-Boot 会自动加载镜像。默认每次开机都会提示为本次启动设置 root 口令，设密后才启动 SSH。

## 运行行为

- Linux 将 SD 挂为只读，并将 `CDL33_DATA` 以读写方式挂到 `/data/emmc`。
- 本版设备树禁用了 `/amba/pcie@fd0e0000`。部署前请确认目标板无 PCIe 依赖。
- SSH 主机私钥每次开机在线生成，保存在内存目录 `/run`。重启后的指纹会变化，请通过可信串口核对。
- 随包 README 说明了可选的私用 SD 口令散列配置。备用板验收使用公开默认设置。

## 实板验收

同一份 `image.ub` 已在备用板完成一次断电冷启动和一次正常重启。两次均验证了 U-Boot 自动启动、PCIe 禁用、SD 只读、eMMC 读写、串口设密以及 `127.0.0.1:22` 的 root 口令认证。两次握手的主机指纹不同。
