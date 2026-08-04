# Basic Linux 1.0

基于 Tiny Core Linux 15.x 的轻量桌面操作系统。**带桌面环境 + 硬盘安装器**。

## 文件说明

| 文件 | 说明 |
|------|------|
| `BasicLinux-1.0.iso` | ✅ **推荐** — 32MB，带桌面 + 安装器 |
| `basic-os-1.0.iso` | ⚠️ 旧版 — 41MB，无桌面，不支持安装 |

## 下载

**BasicLinux-1.0.iso**：https://github.com/HuHuBasic/Basic-linux/raw/main/BasicLinux-1.0.iso

## 系统规格

| 项目 | 说明 |
|------|------|
| 内核 | Linux (Tiny Core 15.x) |
| 架构 | x86_64 |
| 桌面 | FLWM 窗口管理器 + wbar 图标栏 |
| 终端 | aterm |
| 体积 | 32MB |
| 引导 | BIOS + UEFI 双模式 |

## 如何使用

### 1. 刻录到 U 盘
- **Windows**：用 [Rufus](https://rufus.ie/) 写入 U 盘（≥512MB）
- **Mac/Linux**：`sudo dd if=BasicLinux-1.0.iso of=/dev/sdX bs=4M`

### 2. 启动
- 开机按 F12/Esc 进入启动菜单
- 选 U 盘启动
- 选 **"Start Basic Linux (Desktop)"**

### 3. 进入桌面
- **底部 wbar**：点击图标启动应用（终端、编辑器、控制面板）
- **右键桌面**：弹出菜单
- **aterm 终端**：命令行操作

## 安装到硬盘

```bash
sudo basiclinux-install
```

按提示选择目标磁盘（如 /dev/sda），脚本会：
1. 分区（FAT32 EFI + ext4 系统）
2. 格式化
3. 复制系统文件
4. 安装引导程序（extlinux + UEFI）

安装完成后拔掉 U 盘重启，从硬盘启动 Basic Linux。

## 启动菜单选项

| 选项 | 说明 |
|------|------|
| Start Basic Linux (Desktop) | 进入图形桌面 |
| Start Basic Linux (Text Mode) | 命令行模式 |
| Install Basic Linux to Hard Disk | 命令行模式，运行 basiclinux-install |

## ⚠️ 注意事项

1. **硬件兼容**：集显支持好，NVIDIA/AMD 独显可能需额外驱动
2. **网络**：启动后手动配置（`wifi.sh` 或 `netsetup.sh`）
3. **数据保存**：Live USB 模式下数据在内存中，关机丢失。安装到硬盘后可持久保存
4. **未测试引导**：ISO 构建成功但未经实际硬件测试
