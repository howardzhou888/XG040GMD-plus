# XG040GMD-plus · Nokia XG-040G-MD (AN7581) PonWrt Plus 云编译

自动同步上游 [wuziwei/ponwrt-AN7581](https://github.com/wuziwei/ponwrt-AN7581) 最新 `master` 源码，云编译 **Nokia XG-040G-MD (UBI)** 固件，并在上游基础上增加：

| 增强 | 说明 | 来源 |
| --- | --- | --- |
| USB 无线网卡 8811CU | `kmod-rtl8821cu`（RTL8811CU / RTL8821CU） | [lwfinger/rtw88](https://github.com/lwfinger/rtw88) backport |
| USB 无线网卡 rtl8812au | `kmod-rtl8812au`（RTL8811AU / RTL8812AU / RTL8821AU） | [lwfinger/rtw88](https://github.com/lwfinger/rtw88) backport |
| USB 无线网卡 8814au | `kmod-rtl8814au`（RTL8814AU） | [lwfinger/rtw88](https://github.com/lwfinger/rtw88) backport |
| USB 无线网卡 MT7612U | `kmod-mt76x2u`（树内 mt76 驱动） | 上游 PonWrt 自带 |
| USB 无线网卡 MT7921AU | `kmod-mt7921u`（树内 mt76 驱动 + 固件，含 USB 加固修复） | 上游 PonWrt 自带（pbs05/mt76 已含 openwrt PR #25496 加固系列） |
| Harbor 文件管理 | `luci-app-harbor-file` | [destan19/luci-app-harbor-file](https://github.com/destan19/luci-app-harbor-file) |
| Nikki Concord 代理 | Rust Concord 内核 + Zashboard 面板（预编译包集成，**内置 GeoIP MMDB 开箱即用**） | [user-7392/nikki-concord](https://github.com/user-7392/nikki-concord) |
| 网页终端 | `ttyd` + `luci-app-ttyd` | feeds |
| 定时重启 | `luci-app-autoreboot`（LuCI「系统 → 计划重启」） | feeds |
| WiFi 定时开关 | `luci-app-wifischedule`（LuCI「网络 → 无线 → WiFi 计划」） | feeds |
| Honk eBPF 代理 | 上游已内置；核心经 `honk-install` / LuCI 在线升级 | [daeuniverse/honk](https://github.com/daeuniverse/honk) |

## 固件产物

每次构建发布于 [Releases](https://github.com/howardzhou888/XG040GMD-plus/releases)：

- `ponwrt-airoha-an7581-nokia_xg-040g-md-ubi-squashfs-sysupgrade.itb`（保留配置升级，**勿加 `-n`**）
- `ponwrt-airoha-an7581-nokia_xg-040g-md-ubi-initramfs-recovery.itb`（救援镜像）
- 对应 `.sha256` 校验文件与 `sha256sums.txt`

命令行升级（Dropbear 无 SFTP，注意 `scp -O`）：

```sh
scp -O ponwrt-airoha-an7581-nokia_xg-040g-md-ubi-squashfs-sysupgrade.itb root@192.168.1.1:/tmp/
ssh root@192.168.1.1 "sysupgrade /tmp/ponwrt-airoha-an7581-nokia_xg-040g-md-ubi-squashfs-sysupgrade.itb"
```

## 使用

- **Actions → Build XG-040G-MD (Plus) → Run workflow** 手动触发；push 到 `master`（改动 `configs/**`、`rtl88-usb/**`、workflow）也会自动触发。
- 缓存模式：`使用缓存`（默认，ccache + 工具链缓存，增量快）/ `重新编译`（保留工具链清空 ccache）/ `不使用缓存`。
- 产物同时上传 Artifact（保留 14 天）并发布 Release（可在触发时选择不上传）。

## 仓库结构

```
.github/workflows/build-xg040gmd.yml   # 云编译工作流（拉取上游最新 master）
rtl88-usb/Makefile                     # Realtek USB WiFi 驱动包（rtw88 backport）
```

上游源码（含全部机型配置 `configs/`、补丁、custom 包脚本）构建时直接从 `wuziwei/ponwrt-AN7581` 拉取，不做本地复制，保证始终与上游同步。

## 驱动适配说明

> 默认 LAN 地址为 **192.168.2.1/24**（避免无线中继时与上游 192.168.1.1 冲突）；SSH（dropbear）默认开启并绑定 LAN。

`rtl88-usb` 包基于 [lwfinger/rtw88](https://github.com/lwfinger/rtw88)（与 Linux wireless-next 同步的 rtw88 backport，支持 5.4+ 内核，含 6.18），锁定 commit `f1dd7c3`，四颗芯片共用同一 mac80211 栈：

- RTL8811CU/8821CU → `rtw_8821cu.ko`（固件 `rtw8821c_fw.bin`）
- RTL8812AU/8821AU/8811AU → `rtw_8812au.ko`（固件 `rtw8812a_fw.bin`、`rtw8821a_fw.bin`）
- RTL8814AU → `rtw_8814au.ko`（固件 `rtw8814a_fw.bin`）
- MT7612U → 树内 `kmod-mt76x2u`（`mt76x2u.ko`）
- MT7921AU → 树内 `kmod-mt7921u`（`mt7921u.ko`，固件 `WIFI_MT7961_patch_mcu_1_2_hdr.bin` / `WIFI_RAM_CODE_MT7961_1.bin`；驱动源码 pbs05/mt76 已包含 openwrt PR #25496 / BKPepe `mt76-usb-hardening-2512` 的 USB 传输加固、总线挂起防护与 MT7921 锁反转修复）

USB 网卡插入后由 `wpad-openssl` 统一管理，LuCI「网络 → 无线」中即可配置。
