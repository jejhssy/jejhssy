<p align="center">
  <img src="assets/banner.svg" alt="Towards the Sky" width="100%">
</p>

<h3 align="center">Android 底层 · MediaTek 平台 · 恢复模式与内核</h3>

<p align="center">
  <em>给手机换一套能用的 recovery，比刷完一部新机更让人上瘾。</em>
</p>

---

### 🧭 我在折腾什么

| 项目 | 说明 |
| :-- | :-- |
| 🛠 **[skyward-ports](https://github.com/jejhssy/skyward-ports)** | 把 Rust 写的 Android recovery 移植到天玑平台 —— 红米 Note 10 Pro 5G（chopin / MT6893）与 OPPO K10 5G（pgjm10 / MT6895）。已能自动解密挂载 `/data`，带完整刷机包。 |
| 🔓 **xiaomi-mtk-510-root** | 小米 MediaTek 平台 5.10 内核的临时 root（5.10.136 / 168 / 198 / 209 / 226 / 236），单文件、免刷机、免解锁。 |
| 🧩 **MIKMTK6895UNLOCK** | MT6895 平台 Bootloader 解锁工具（Windows / PySide6）。 |
| 📱 **魅族 20 GSI 修复** | 一堆 Magisk 模块 + 技术笔记：相机、UDFPS 屏下指纹、状态栏挖孔、显示密度、VoLTE/IMS 移植。 |

### ⚙️ 工具箱

```txt
语言    Rust  ·  C / C++  ·  Python  ·  Kotlin  ·  Bash
底层    AOSP · Recovery / TWRP · device tree · init.rc
内核    Linux 5.10 (GKI) · kernel module · LKM root
安全    futex / UAF exploit · SELinux · AVB / dm-verity · TEE (KeyMint / keystore2)
调试    adb · fastboot · mtkclient · IDA / Ghidra · Frida · UART / BROM
桌面    niri + DMS · Arch Linux · Qt / PyQt
```

### 📟 手边的机器

`Redmi Note 10 Pro 5G` · `Redmi Note 12T Pro` · `OPPO K10 5G` · `Meizu 20` · `ASUS TUF A15`

> 基本都是先解锁、再刷坏、最后自己修回来的关系。

---

<p align="center">
  <sub>喜欢把一个不肯开机的设备弄回能用 —— 顺带写点文档。</sub>
</p>
