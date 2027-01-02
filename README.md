# UniXNU-opd2511

<p align="center">
  <a href="#简体中文"><b>简体中文</b></a> &nbsp;|&nbsp; <a href="#english"><b>English</b></a>
</p>

---

## 简体中文

> [!IMPORTANT]
> **架构迁移公告**：**OPPO Pad 5 Pro（`OPD2511` / 海外 `OPD2512`）** 项目目前已迁移至 **YouNiXNU 新架构**（`device/oppo/opd2511` 设备树、14 个独立组件化板级驱动、`IcelandWifi` 全源码编译 125 个 `Ath12kWifi` 对象、`sched1`–`sched6` 调度优化子集、`gpu-bundle-system=1` 移除，并同步 Safari `WebKit.GPU` 卡死、QQ/ANGLE 与 Chrome 159 WebGL2 修复；**当前待 `OPD2511` 真机验证**）。
>
> - **新架构开源仓库（零二进制，暂不提供 Apple ID / iCloud / Apple Music 在线联网组件）**：https://github.com/zhangxucheng018/YouNiXNU-opd2511-public
> - **安装与构建教程**：https://github.com/zhangxucheng018/YouNiXNU-opd2511-public/blob/main/INSTALL.md
>
> 本仓库（`UniXNU-opd2511`）保留为旧版 Format 2 历史归档与参考。

**OPPO Pad 5 Pro 国行版（`OPD2511`）** 的纯源码 UniXNU Format 2 设备仓库（海外版同平台型号为 `OPD2512`），硬件平台为高通 **SM8850P（第五代骁龙 8 至尊版 / Snapdragon 8 Elite Gen 5）**、13.2 英寸 `3392×2400` LCD（最高 144 Hz）、UFS 4.1（256 / 512 GB）、67W SUPERVOOC + 67W UFCS 与 Adreno 840 GPU，目标系统为 **macOS 27.3（`26C5035r`，`arm64e`）**。

本仓库采用 **方案 B（独立设备仓 + `upstream` 同步）**：从同源姊妹机型一加平板 3 Pro（`OPD2513` / [`UniXNU/UniXNU-iceland`](https://github.com/UniXNU/UniXNU-iceland)）分叉建立，**源码已同步至 `v2026.12.30`**（跳过 3 个二进制 `.icns` 图标），刻意保持 `package/`、`patches/xnu-12377/`、`scripts/` 文件名与符号不变以便持续同步上游更新。

> **严格零二进制规范**：本仓库**仅包含源码、设备树、内核补丁、ABI 元数据 JSON、构建脚本与纯文本日志**。任何闭源固件（`.bin`/`.fw`/`.mbn`/`.tlv`/`.img`）、IPSW/DMG/AEA 镜像、kernelcache、`data.dbr`、`.icns` 图标、Mach-O/ELF 二进制或编译产物均**不会**进入 Git。

> **苹果在线服务说明**：本仓库**暂不提供**也不包含任何与 **Apple ID、iCloud、Apple Music** 等苹果在线账号或 DRM 服务相关的补丁、绕过脚本或配置，仅专注于本地硬件驱动与开源移植。

### 与上游同步更新

与上游 `UniXNU/UniXNU-iceland`（及配套 `uefi-iceland`）的完整同步基线、已同步提交与待同步更新见 [CHANGELOG.md](CHANGELOG.md)。

```sh
git fetch upstream
git diff --stat v2026.12.30..upstream/main -- package patches tools .github/workflows/cloud-build.yml
```

### 实机启动前必查清单（`OPD2511`）

当前继承自 `OPD2513`（16 GB RAM / 512 GB UFS 4.1），在 `OPD2511` 真机启动前请逐项核实：

1. **Bootloader 解锁状态**：确认 `OPD2511` 已可进入 Fastboot 并解锁（未解锁无法 `fastboot boot` 或刷写），先完成原厂 A/B 分区与 GPT 备份。
2. **内存档位（8 / 12 / 16 GB）**：按 `OPD2511` 实机 `live.dts` 与 `/proc/iomem` 更新 `dts/opd2511.dts` 及配套 `uefi-opd2511` 的 `MemoryMapLib.c`。
3. **存储分区（256 / 512 GB）**：
   - 更新 `board.toml` `[userdata]` 的 `first_lba` / `last_lba`（256 GB 机型同时评估 `data_gib`）；
   - 核对 `OPD2511` 的 `rawdump` 分区 LBA（当前继承的 `Opd2513UfsLogDxe` 与 `iceland-dynamic-unixnu-gpt.patch` 仍校验 `49736..115271`）。
4. **专有固件与外设 IC**：
   - 从本机提取 `OPD2511` 固件（见 [proprietary-files.txt](proprietary-files.txt)），核对 `build-iceland-adreno840.py` 中的 `gen80200_*` SHA-256 与 `build_touch.py` 中的 `FW_NT36536_HUAXING.img`；
   - 核对屏幕面板 ID、触控 IC、背光 IC、扬声器功放数量与 GPIO、Wi-Fi/BT 芯片、Pogo 磁吸键盘协议与电源树。
5. **快充安全门**：`board.toml` 默认注入 **`svooc=0`**，在确认 `OPD2511` 充电泵、`WCD939x` 开关与 OVP/OCP 阈值与 `OPD2513` 一致前保持关闭。
6. **Data Seed UUID**：生成属于 `OPD2511` 自己的 `data.dbr`，将 APFS Volume UUID 填入 `configs/opd2511_macos_defconfig` 的 `CONFIG_XNU_OWNER_DATA_VOLUME_UUID`。

### 子系统状态

结构化移植记录见 [porting.toml](porting.toml)（由 CI 校验）。所有子系统目前均为从 `UniXNU-iceland` 继承的 **`implemented`（源码就绪，待 `OPD2511` 真机 Phase 0 与启动实测验证）**。

### 关联仓库与常用命令

同级目录放置：`UniXNU`、`UniXNU-sm8850-common`、`UniXNU-sheng`、`NativeMetal`、`uefi-opd2511`（分支 `opd2511`）。

```sh
cd ../UniXNU
./unixnu defconfig opd2511_macos_defconfig -D ../UniXNU-opd2511
./unixnu fetch -D ../UniXNU-opd2511
./unixnu status --json -D ../UniXNU-opd2511
./unixnu tree -D ../UniXNU-opd2511
python3 scripts/porting-record.py check --device ../UniXNU-opd2511
```

参考文档：[UniXNU 设备仓库规范](https://unixnu.com/zh/porting/device-repository) · [移植记录规范](https://unixnu.com/zh/porting/records) · [打包脚本规范](https://unixnu.com/zh/porting/packaging) · [构建与启动](https://unixnu.com/zh/building) · [UniXNU/LLM-Docs](https://github.com/UniXNU/LLM-Docs)

### 打包脚本与许可协议

- 标准打包入口：[`scripts/package.sh`](scripts/package.sh)（原样拷贝自 `UniXNU/templates/package.sh`，支持 `scripts/package.sh --check --os macos-27.3-26C5035r`）及工作流 [`.github/workflows/package.yml`](.github/workflows/package.yml) / [`.github/workflows/cloud-build.yml`](.github/workflows/cloud-build.yml)。
- 许可协议：[`BSD-2-Clause-Patent`](LICENSE)。
- 安全反馈：涉及 trust cache、代码签名或启动策略的安全缺陷请私下联系维护者，勿提交公开 Issue。

---

## English

> [!IMPORTANT]
> **Architecture Migration Notice**: **OPPO Pad 5 Pro (`OPD2511` / global `OPD2512`)** has migrated to the **YouNiXNU new architecture** (`device/oppo/opd2511` device tree, 14 standalone board driver components, from-source `Ath12kWifi` 125-object build, `sched1`–`sched6` scheduling subset, `gpu-bundle-system=1` removal, and Safari `WebKit.GPU` / QQ / Chrome 159 WebGL2 fixes; **pending live `OPD2511` hardware verification**).
>
> - **New source-only repository (zero binaries, no Apple ID / iCloud / Apple Music online services)**: https://github.com/zhangxucheng018/YouNiXNU-opd2511-public
> - **Build & installation guide**: https://github.com/zhangxucheng018/YouNiXNU-opd2511-public/blob/main/INSTALL.md
>
> This repository (`UniXNU-opd2511`) is kept as a legacy Format 2 archive and reference.

Source-only UniXNU Format 2 device repository for **OPPO Pad 5 Pro CN (`OPD2511`)** (global variant: `OPD2512`), powered by Qualcomm **SM8850P / Snapdragon 8 Elite Gen 5**, 13.2" `3392×2400` 144 Hz LCD, UFS 4.1 256/512 GB, 67W SUPERVOOC + 67W UFCS, and Adreno 840, targeting **macOS 27.3 (`26C5035r`, `arm64e`)**.

This repository follows **Option B (standalone device repo synced from upstream)**: forked from sister device OnePlus Pad 3 Pro (`OPD2513` / [`UniXNU/UniXNU-iceland`](https://github.com/UniXNU/UniXNU-iceland)) and **synced through `v2026.12.30`** (skipping 3 binary `.icns` icon files). Shared filenames and symbols under `package/`, `patches/xnu-12377/`, and `scripts/` are intentionally preserved for ongoing upstream sync.

> **Zero-Binaries Policy**: Source code, device trees, kernel patches, ABI metadata JSON, build scripts, and plain-text logs only. No proprietary firmware blobs, IPSWs, DMGs, kernelcaches, `data.dbr`, `.icns` icons, or compiled binaries are stored in Git.

> **Apple Online Services Notice**: This repository does **not** provide or include any patches, workarounds, or configurations for Apple online account or DRM services (including **Apple ID, iCloud, and Apple Music**). It focuses strictly on local hardware drivers and open-source porting.

### Syncing Upstream Updates

See [CHANGELOG.md](CHANGELOG.md) for the full sync baseline, synced commits, and pending items from `UniXNU/UniXNU-iceland` (and companion `uefi-iceland`).

```sh
git fetch upstream
git diff --stat v2026.12.30..upstream/main -- package patches tools .github/workflows/cloud-build.yml
```

### Real-Device Pre-Flight Checklist (`OPD2511`)

1. Confirm bootloader unlock status and back up stock A/B partitions and GPT before any write or `fastboot boot` test.
2. Update `dts/opd2511.dts` and `uefi-opd2511`'s `MemoryMapLib.c` from a live `OPD2511` FDT/`/proc/iomem` dump (especially for 8 GB / 12 GB RAM variants).
3. Update `board.toml` `[userdata]` LBAs for your `unixnu` partition (and evaluate `data_gib` on 256 GB units), and verify `rawdump` LBAs (`49736..115271` inherited from `OPD2513`).
4. Extract your own `OPD2511` firmware blobs (see [proprietary-files.txt](proprietary-files.txt)) and verify `gen80200_*` SHA-256 hashes, touch IC/firmware, panel ID, backlight, speaker amps, pogo protocol, and Wi-Fi/BT wiring.
5. `board.toml` sets `svooc=0` by default until `OPD2511` charging pump / `WCD939x` / OVP/OCP hardware matches are confirmed.
6. Set `CONFIG_XNU_OWNER_DATA_VOLUME_UUID` in `configs/opd2511_macos_defconfig` to your own `OPD2511` `data.dbr` volume UUID.

### Status & Commands

See [porting.toml](porting.toml) for the structured porting record. All areas are currently `implemented` from the `UniXNU-iceland` sister baseline and await real `OPD2511` Phase 0 capture and hardware verification.

```sh
cd ../UniXNU
./unixnu defconfig opd2511_macos_defconfig -D ../UniXNU-opd2511
./unixnu fetch -D ../UniXNU-opd2511
./unixnu status --json -D ../UniXNU-opd2511
./unixnu tree -D ../UniXNU-opd2511
python3 scripts/porting-record.py check --device ../UniXNU-opd2511
```

Documentation: [Device repository](https://unixnu.com/porting/device-repository) · [Porting records](https://unixnu.com/porting/records) · [Packaging](https://unixnu.com/porting/packaging) · [Building](https://unixnu.com/building) · [UniXNU/LLM-Docs](https://github.com/UniXNU/LLM-Docs)

### Packaging & License

- Standard packaging entry point: [`scripts/package.sh`](scripts/package.sh) (verbatim copy of `UniXNU/templates/package.sh`), [`.github/workflows/package.yml`](.github/workflows/package.yml), and [`.github/workflows/cloud-build.yml`](.github/workflows/cloud-build.yml).
- License: [`BSD-2-Clause-Patent`](LICENSE).
- Security: report trust cache, code signing, or boot policy defects privately rather than opening a public issue.
