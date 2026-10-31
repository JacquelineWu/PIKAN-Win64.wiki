# PIKAN · Windows 版

**ACDSee 风格的 Windows 看图器** —— 单个 exe，拷过去双击就用，目标机不用装 .NET、不用装 CUDA Toolkit。

它是 [PIKAN-HarmonyOS](https://github.com/JacquelineWu/PIKAN-HarmonyOS)（ArkTS / ArkUI）的
**Windows x64 移植版**，用 **C# + WPF（.NET 10）** 重写，界面布局与鸿蒙版一致。
鸿蒙版已加为本仓库的 git 远端 `harmony`，可随时对照两边实现。

- **许可**：MIT · Copyright (c) 2026 JacquelineWu (flyercat)
- **源码**：<https://github.com/JacquelineWu/PIKAN-Win64>
- **下载**：<https://github.com/JacquelineWu/PIKAN-Win64/releases/latest>

---

## 一眼看完

| | |
|---|---|
| 界面 | 左栏文件浏览器（纯文件名，不产缩略图）+ 右侧大图预览 + 底栏状态栏 |
| 格式 | HEIC / HEIF / JPG / JPEG / PNG / WEBP / BMP / GIF，走系统 WIC |
| 看图 | 鼠标滚轮翻页、Ctrl+滚轮缩放、拖拽平移、`R` 旋转、`Shift+H/V` 镜像、`F` 1:1、`0` 复位 |
| 竖图对开 | 相邻两张竖图自动左右并排（漫画看法），翻页步长恒为一格 |
| 加速 | CUDA Mitchell 重采样 + 显存常驻 + D3D9 零拷贝上屏；无 NVIDIA 卡自动回落到 CPU AVX2，画质不降 |
| 网络盘 | 列目录不逐条问磁盘，672 个子目录的合集目录实测 8.5 秒 → 0.08 秒 |
| 乱码 | GBK / GB18030 / Big5 / Shift-JIS 等被误读的文件名自动还原成中文（只改显示，不动磁盘） |
| 位置记忆 | 退出时记下目录 + 第几张 + 列表快照，下次打开自动回到同一张 |

## 快速开始

1. 从 [Releases](https://github.com/JacquelineWu/PIKAN-Win64/releases/latest) 下载 `PIKAN.exe`（约 59 MB）。
2. 拷到**本地磁盘**（别直接在 U 盘 / 网络盘 / OneDrive 占位文件上跑）。
3. 双击运行。首次若被 SmartScreen 拦，点 **更多信息 → 仍要运行**（详见 [[安装与运行]]）。
4. 打开即**自动最大化**。用左栏的 **`选择文件夹`** 挑一个目录开始看；也可以把图片/文件夹**拖进窗口**，或用命令行 `PIKAN.exe <图片或文件夹>`。

想用键盘的话先记住这四个：`←` `→` 翻页、空格 幻灯片、`F11` 全屏、`Esc` 关闭。完整清单见 [[快捷键]]。

## 页面索引

**使用**
- [[安装与运行]] —— 下载、签名与 SmartScreen、系统要求、两种发布形态
- [[界面导览]] —— 三段式布局、标题栏路径、顶栏、状态栏
- [[快捷键]] —— 键盘与鼠标操作全表
- [[看图功能]] —— 缩放 / 旋转 / 竖图对开 / 幻灯片 / 全屏
- [[文件浏览器]] —— 左栏：排序、收起、列宽自适应、子文件夹容量
- [[文件名乱码修复]] —— GBK 等被误读的名字怎么还原
- [[位置记忆]] —— 下次打开怎么回到上次那张

**进阶**
- [[性能优化]] —— 预载、显存常驻、零拷贝、网络盘优化
- [[GPU 加速]] —— CUDA / PTX / AVX2 回落与降级链
- [[命令行参数与自检]] —— `--nogpu` `--bench` `--diag` 等开关
- [[故障排查]] —— 闪退、无法存取、对话框起不来怎么办

**开发**
- [[构建与发版]] —— 编译、出包、签名、Release.ps1
- [[工程结构]] —— 源文件各管什么
- [[移植映射]] —— 鸿蒙版 ↔ Windows 版对照表

---

> 本 Wiki 与仓库 README 同步维护。更完整的实测数据（benchmark、逐字节比对）在 README 与各页面中。
