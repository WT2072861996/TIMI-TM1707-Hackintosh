# 🖥️ TIMI TM1707 (小米笔记本) · OpenCore Hackintosh

**Intel Core i5-8250U · UHD Graphics 620 · Kaby Lake-R · macOS · OpenCore 1.0.x**

<div align="center">

![CPU](https://img.shields.io/badge/CPU-i5_8250U_Kaby_Lake_R-0071C5?style=flat-square)
![GPU](https://img.shields.io/badge/GPU-UHD_620-0071C5?style=flat-square)
![RAM](https://img.shields.io/badge/RAM-8_GB_DDR4-8B5CF6?style=flat-square)
![OpenCore](https://img.shields.io/badge/OpenCore-1.0.x-9cf?style=flat-square)
![Chipset](https://img.shields.io/badge/Chipset-Sunrise_Point-00A3E0?style=flat-square)
![Status](https://img.shields.io/badge/Status-Working-brightgreen?style=flat-square)

**[🖥️ 硬件配置](#-硬件配置) · [⚙️ BIOS 设置](#%EF%B8%8F-bios-设置) · [✅ 驱动状态](#-驱动状态) · [📦 EFI 配置](#-efi-配置) · [🚀 快速开始](#-快速开始)**

</div>

---

## 🖥️ 硬件配置

| 组件 | 型号 | 规格 | 驱动情况 |
|:-----|:-----|:-----|:--------:|
| **型号** | TIMI TM1707 | 小米笔记本 / RedmiBook | ✅ |
| **主板** | TIMI TM1707 | Sunrise Point (Kaby Lake-R) | ✅ |
| **CPU** | Intel Core i5-8250U | 4C/8T @ 1.60-3.40 GHz | ✅ 睿频正常 |
| **核显** | Intel UHD Graphics 620 | 8086-5917 | ✅ 硬件加速 |
| **内存** | 板载 DDR4 | 8 GB | ✅ |
| **系统盘** | Samsung MZVLB256HAHQ | 256 GB NVMe SSD | ✅ |
| **数据盘** | Teclast 512GB SSD | 512 GB NVMe | ✅ |
| **声卡** | Realtek ALC298 | HDA: 10EC-0298 | ✅ |
| **Wi-Fi** | Intel Dual Band Wireless-AC 8265 | 8086-24FD | ⚠️ 需 AirportItlwm |
| **蓝牙** | Intel 无线 Bluetooth | 8087-0A2B | ⚠️ 需 IntelBluetoothFirmware |
| **触控板** | ETD2303 (ELAN) | I2C HID | ⚠️ 需 VoodooI2C |
| **键盘** | PS/2 标准键盘 | MSFT0001 | ✅ |
| **指纹** | ELAN WBF Fingerprint | USB 04F3-0C1A | ❌ 不支持 |
| **SD 读卡器** | Realtek PCIE | 10EC-525A | ⚠️ 需 Sinetek-rtsx |
| **显示屏** | 14" IPS | 1920×1080 | ✅ |

---

## ✅ 驱动状态

| 功能 | 状态 | 功能 | 状态 |
|:-----|:---:|:-----|:---:|
| **UHD 620 核显** | ✅ | **GPU 硬件加速** | ✅ |
| **Realtek ALC298 声卡** | ✅ | **NVMe SSD** | ✅ |
| **USB 2.0/3.0** | ✅ | **PS/2 键盘** | ✅ |
| **CPU 睿频** | ✅ | **XCPM 电源管理** | ✅ |
| **原生分辨率 1080p** | ✅ | **睡眠/唤醒** | ✅ |
| **电池状态** | ✅ | **亮度调节** | ✅ |
| **Wi-Fi (Intel 8265)** | ⚠️ | **蓝牙 (Intel)** | ⚠️ |
| **触控板 (ELAN I2C)** | ⚠️ | **SD 读卡器** | ⚠️ |
| **指纹传感器** | ❌ | | |

---

## ⚙️ BIOS 设置

| 设置 | 值 | 说明 |
|:-----|:---:|:-----|
| **Secure Boot** | Disabled | macOS 不支持 |
| **Fast Boot** | Disabled | 避免启动问题 |
| **VT-x** | Enabled | 虚拟机支持 |
| **VT-d** | Disabled | 或添加 `dart=0` |
| **UEFI Boot** | Enabled | |
| **SATA Mode** | AHCI | |

> 进入 BIOS 方法：开机按 F2

---

## 📦 EFI 配置

### Kexts 清单

```
EFI/OC/Kexts/
├── Lilu.kext                   ✅ 内核补丁框架
├── VirtualSMC.kext             ✅ SMC 模拟
├── WhateverGreen.kext          ✅ GPU 补丁
├── AppleALC.kext               ✅ 声卡驱动
├── VoodooI2C.kext              ✅ I2C 控制器
├── VoodooI2CHID.kext           ✅ I2C HID 触控板
├── VoodooPS2Controller.kext    ✅ PS/2 键盘
├── USBPorts.kext               ✅ USB 定制映射
├── SMCBatteryManager.kext      ✅ 电池传感器
├── SMCProcessor.kext           ✅ CPU 传感器
├── SMCSuperIO.kext             ✅ 风扇/温度
├── SMCLightSensor.kext         ✅ 环境光传感器
├── BrightnessKeys.kext         ✅ 亮度按键
├── ECEnabler.kext              ✅ 嵌入式控制器
├── Sinetek-rtsx.kext           ✅ SD 读卡器
└── RestrictEvents.kext         ✅ 事件限制
```

### SSDT 热补丁

```
EFI/OC/ACPI/
├── SSDT-PLUG.aml       ✅ CPU 电源管理 (XCPM)
├── SSDT-EC.aml         ✅ EC 仿冒 (Kaby Lake 必需)
├── SSDT-PNLF.aml       ✅ 背光控制
├── SSDT-USBX.aml       ✅ USB 电源属性
├── SSDT-SBUS.aml       ✅ SMBus 支持
├── SSDT-MCHC.aml       ✅ MCHC 仿冒
├── SSDT-HPET.aml       ✅ HPET IRQ 修复
├── SSDT-RTC0.aml       ✅ RTC 兼容性
├── SSDT-GPI0.aml       ✅ GPIO 补丁
└── SSDT-ALS0.aml       ✅ 环境光传感器
```

---

## 🚀 快速开始

### 1️⃣ BIOS 配置

1. 开机按 F2 进入 BIOS
2. 按上述表格配置
3. 保存退出

### 2️⃣ EFI 部署

```bash
# 挂载 USB 的 EFI 分区
diskutil list
sudo diskutil mount diskXs1

# 复制 EFI 文件夹
cp -R EFI /Volumes/EFI/
```

### 3️⃣ 生成三码（重要！）

使用 GenSMBIOS 或 OCAT 生成自己的 SMBIOS 序列号，不要直接使用本仓库的三码。

### 4️⃣ 安装 macOS

1. 制作 macOS 安装 U 盘
2. 替换 U 盘 EFI 分区中的 EFI 文件夹
3. 从 USB 启动 → 选择「Install macOS」
4. 按提示完成安装（约 2-3 次重启）
5. 安装完成后将 EFI 复制到硬盘 EFI 分区

---

## 🔧 注意事项

- **TIMI TM1707** 是小米/RedmiBook 笔记本模具，Kaby Lake-R 平台
- Intel AC 8265 Wi-Fi 使用 **AirportItlwm**（需 ContinuousIntegration 构建版本）
- ELAN I2C 触控板 (ETD2303) 需配合 VoodooI2C + 正确 GPIO 引脚配置
- Realtek ALC298 声卡 layout-id 已配置
- NVMe SSD 为三星 PM981，注意兼容性（部分版本可能需要补丁）
- **ELAN 指纹传感器** 在 macOS 下不支持
- ⚠️ **自行生成三码后再使用，不要直接使用本仓库的序列号**

---

## 📄 许可证

MIT License — 仅供学习和研究

> ⚠️ 在非 Apple 硬件上安装 macOS 可能违反 EULA

---

<p align="center">
  <b>为 Hackintosh 社区贡献 ❤️</b><br/>
  <sub>TIMI TM1707 · OpenCore 1.0.x</sub>
</p>
