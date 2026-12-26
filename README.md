<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-light.svg">
  <img alt="Locker — 静态扫描绕过与 SCSI 直通扇区读写研究" src="docs/assets/hero-dark.svg" width="100%">
</picture>

<br>

[![Build](https://img.shields.io/github/actions/workflow/status/MMitsuha/Locker/xmake.yml?style=flat-square&label=build)](https://github.com/MMitsuha/Locker/actions/workflows/xmake.yml)
[![Release](https://img.shields.io/github/v/release/MMitsuha/Locker?style=flat-square&color=f43f5e)](https://github.com/MMitsuha/Locker/releases)
![Language](https://img.shields.io/badge/C%2B%2B-MSVC-00599C?style=flat-square)
![Build System](https://img.shields.io/badge/build-Xmake%20%2B%20vcpkg-22A06B?style=flat-square)
[![License](https://img.shields.io/badge/license-AGPL--3.0-blue?style=flat-square)](LICENSE.txt)

<p>
  <strong>面向 Windows 的静态特征规避与底层磁盘扇区 I/O 研究示例</strong><br>
  结合编译期 XOR 字符串加密、<code>lazy-importer</code> 动态导入隐藏与 <code>IOCTL_SCSI_PASS_THROUGH_DIRECT</code> 直通读写演示静态检测对抗原理。
</p>

<p>
  <a href="#核心机制">核心机制</a> ·
  <a href="#工作原理">工作原理</a> ·
  <a href="#构建指南">构建指南</a> ·
  <a href="#项目结构">项目结构</a> ·
  <a href="#许可证">许可证</a>
</p>

</div>

> [!CAUTION]
> **安全研究与免责声明**：本仓库仅用于反病毒静态检测原理研究、终端防御评估与教学参考。程序运行时会尝试通过 SCSI Pass-Through 直接读取并覆写 `\\.\PhysicalDrive0` 第 0 扇区（MBR）中偏移 `0x1BE..0x1CD` 的首条分区表项，**切勿在宿主机或生产环境执行**，任何测试必须在断网且可回滚快照的隔离虚拟机中进行。

---

## 核心机制

| 维度 | 传统静态扫描关注点 | 本项目实现方式 | 对应源码 |
| :--- | :--- | :--- | :--- |
| **字符串特征** | 扫描二进制中的敏感明文（如 `\\.\PhysicalDrive0`） | 编译期模板元编程 XOR 加密，结合基于 `__TIME__` 与 `__COUNTER__` 的 LCG / Park-Miller 伪随机数生成独立密钥，运行时在栈上按需解密 | [`src/XorString.h`](src/XorString.h)<br>[`src/LinearCongruentialPseudoRNG.h`](src/LinearCongruentialPseudoRNG.h) |
| **导入表（IAT）特征** | 检查静态链接的敏感 Win32 API 组合与调用顺序 | 通过 `vcpkg::lazy-importer` 的 `LI_FN(...)` 在运行时动态解析 `CreateFileW`、`DeviceIoControl`、`CloseHandle`，避免直接暴露于 PE 导入表 | [`src/main.cpp`](src/main.cpp)<br>[`src/AApch.h`](src/AApch.h) |
| **底层扇区 I/O** | 常规 `ReadFile` / `WriteFile` 磁盘写入路径易被识别与拦截 | 构造大端序（`swap_endian`）SCSI CDB16（`0x88` READ(16) / `0x8A` WRITE(16)）或 CDB12 命令，经 `IOCTL_SCSI_PASS_THROUGH_DIRECT` 直通访问物理磁盘扇区 | [`src/main.cpp`](src/main.cpp) |
| **编译与运行库** | 外部运行库依赖与二进制特征差异 | 使用 Xmake 静态链接 CRT（Release `/MT`、Debug `/MTd`）并管理 `spdlog`、`fmt` 与 `vcpkg::lazy-importer` | [`xmake.lua`](xmake.lua) |

---

## 工作原理

反病毒引擎在进行静态扫描时，通常会综合以下三类静态特征进行研判：

1. **字符串扫描**：提取可执行文件中的 ASCII/Unicode 字符串，检索敏感设备路径（如 `\\.\PhysicalDrive0`）或恶意 IOC。
2. **哈希校验**：计算文件整体或区段的 SHA-256 等摘要，与特征库比对。
3. **导入表（IAT）扫描**：分析 PE 导入表中的静态函数名及其所属 DLL 组合（例如同时静态导入 `CreateFileW`、`ReadFile`、`WriteFile` 操作物理磁盘且无数字签名时往往触发高危告警）。

本项目在编译期与运行期分别对上述特征进行了规避演示：

```mermaid
flowchart LR
    subgraph CompileTime["编译期（Compile-Time）"]
        A["__TIME__ + __COUNTER__"] --> B["LCG & Park-Miller PRNG"]
        B --> C["XorStrW 模板加密字面量"]
    end

    subgraph Runtime["运行期（wmain）"]
        C --> D["栈上解密 PhysicalDrive0 设备路径"]
        D --> E["LI_FN(CreateFileW) 打开物理磁盘"]
        E --> F["ScsiReadWriteDisk 读取第 0 扇区"]
        F --> G["修改 MBR 分区表项 0x1BE..0x1CD"]
        G --> H["IOCTL_SCSI_PASS_THROUGH_DIRECT 写回"]
    end
```

### 关键代码路径说明

- **编译期字符串解密**：使用 `XorStrW(L"\\\\.\\PhysicalDrive0")` 生成加密的 `std::array` 对象，每次编译随 `__TIME__` 与 `__COUNTER__` 生成不同 XOR 密钥，运行到调用点时通过 `.decrypt()` 还原。
- **动态 API 调用**：借助 `lazy-importer` 动态查找导出函数，减少 PE 导入表暴露：
  ```cpp
  auto DiskHandle = LI_FN(CreateFileW)(
      XorStrW(L"\\\\.\\PhysicalDrive0"),
      FILE_WRITE_DATA | FILE_READ_DATA,
      FILE_SHARE_WRITE | FILE_SHARE_READ,
      nullptr, OPEN_EXISTING, FILE_ATTRIBUTE_NORMAL, nullptr);
  ```
- **SCSI Pass-Through 扇区读写**：`ScsiReadWriteDisk()` 填充 `SCSI_PASS_THROUGH_DIRECT_WITH_BUFFER`，默认使用 16 字节 CDB（`IsCdb16 = TRUE`，操作码 `0x88` 读 / `0x8A` 写，亦可切换为 CDB12 `SCSIOP_READ12` / `SCSIOP_WRITE12`），并通过 `LI_FN(DeviceIoControl)` 发送 `IOCTL_SCSI_PASS_THROUGH_DIRECT`。

---

## 构建指南

> 预编译版本可在 [Releases](https://github.com/MMitsuha/Locker/releases) 查看；CI 构建配置见 [`.github/workflows/xmake.yml`](.github/workflows/xmake.yml)（在 `windows-latest` 上使用 MSVC + Xmake + vcpkg 构建）。

### 环境要求

- Windows + MSVC 工具链（Visual Studio Build Tools）
- [vcpkg](https://github.com/microsoft/vcpkg)（用于提供 `vcpkg::lazy-importer`）
- [Xmake](https://xmake.io/)

### 编译步骤

1. **克隆仓库**

   ```bash
   git clone https://github.com/MMitsuha/Locker.git
   cd Locker
   ```

2. **安装并集成 vcpkg**

   ```powershell
   git clone https://github.com/microsoft/vcpkg
   .\vcpkg\bootstrap-vcpkg.bat
   .\vcpkg\vcpkg integrate install
   ```

3. **安装 Xmake**

   ```powershell
   Invoke-Expression (Invoke-WebRequest 'https://xmake.io/psget.text' -UseBasicParsing).Content
   ```

4. **执行构建**（Xmake 将自动拉取 `spdlog`、`fmt` 与 `vcpkg::lazy-importer`）

   ```bash
   # Release 模式（静态 CRT /MT）
   xmake f -m release -y
   xmake

   # Debug 模式（静态 CRT /MTd）
   xmake f -m debug -y
   xmake
   ```

---

## 项目结构

```text
Locker/
├── .github/workflows/
│   └── xmake.yml                        # Windows MSVC + Xmake + vcpkg CI 构建流水线
├── src/
│   ├── AApch.h                          # 预编译头（Windows / SCSI / lazy_importer / spdlog）
│   ├── LinearCongruentialPseudoRNG.h    # 基于 __TIME__ 与 __COUNTER__ 的编译期 LCG PRNG
│   ├── XorString.h                      # Park-Miller 密钥生成与 XorStr / XorStrW 编译期加密
│   └── main.cpp                         # ScsiReadWriteDisk 直通读写与 wmain 入口
├── xmake.lua                            # Xmake 构建配置与依赖声明
└── LICENSE.txt                          # AGPL-3.0 许可证
```

---

## 许可证

本项目基于 [GNU Affero General Public License v3.0 (AGPL-3.0)](LICENSE.txt) 开源。
