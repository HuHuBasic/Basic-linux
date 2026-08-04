# Basic Linux 1.0

基于 Tiny Core Linux 15.x 的轻量桌面操作系统。

## ✨ 功能

| 功能 | 说明 |
|------|------|
| 🖥️ 图形桌面 | FLWM 窗口管理器 + wbar 图标栏 |
| 🎮 VoxelCraft | 方块世界游戏（Three.js WebGL） |
| 📦 应用中心 | 图形界面软件管理器，一键安装 |
| 💿 硬盘安装 | `sudo basiclinux-install` 安装到硬盘 |
| 🌐 BIOS+UEFI | 双引导模式，老电脑新电脑都支持 |

## 下载

**https://github.com/HuHuBasic/Basic-linux/raw/main/BasicLinux-1.0.iso**（32MB）

## 系统规格

| 项目 | 值 |
|------|-----|
| 内核 | Linux (Tiny Core 15.x) |
| 架构 | x86_64 |
| 桌面 | FLWM + wbar |
| 体积 | 32MB |
| 引导 | BIOS + UEFI |

## 使用方法

### 1. 刻录到 U 盘
- **Windows**：用 [Rufus](https://rufus.ie/) 写入 U 盘（≥512MB）
- **Mac/Linux**：`sudo dd if=BasicLinux-1.0.iso of=/dev/sdX bs=4M`

### 2. 启动
- 开机按 F12/Esc → 选 U 盘启动
- 选 **"Start Basic Linux (Desktop)"**
- 进入桌面

### 3. VoxelCraft 方块世界
桌面有 VoxelCraft 图标，点击启动。或在终端运行：
```bash
voxelcraft
```
游戏在浏览器中运行（WebGL），需要先装浏览器：
```bash
tce-load -wi firefox
```

### 4. 应用中心
终端运行或在桌面点击 App Center：
```bash
appcenter
```
提供图形界面浏览和安装软件：Firefox、Python3、GCC、Git、Vim 等。

### 5. 安装到硬盘
```bash
sudo basiclinux-install
```
按提示选磁盘，自动分区 + 安装引导程序。

## 内置软件

| 软件 | 说明 |
|------|------|
| FLWM | 窗口管理器 |
| wbar | 底部图标栏 |
| aterm | 终端 |
| VoxelCraft | 方块世界游戏 |
| App Center | 应用中心 |

## 安装更多软件

### 方法 1：应用中心（推荐）
```bash
appcenter
```

### 方法 2：命令行
```bash
tce-load -wi firefox     # Firefox 浏览器
tce-load -wi python3     # Python 3
tce-load -wi gcc         # GCC 编译器
tce-load -wi git         # Git
tce-load -wi vim         # Vim 编辑器
```

### 方法 3：软件仓库浏览器
```bash
tce-ab -w
```

## ⚠️ 注意事项

1. **硬件兼容**：集显支持好，独显可能需额外驱动
2. **VoxelCraft 需要浏览器**：先装 Firefox (`tce-load -wi firefox`)
3. **网络**：手动配置 (`wifi.sh`)
4. **数据保存**：Live USB 关机丢失，安装到硬盘后持久保存
