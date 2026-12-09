<p align="center">
  <img src="docs/banner.png" alt="Neural Mix Pro 中文歌词补丁" width="100%">
</p>

<h1 align="center">Neural Mix Pro · 中文歌词补丁</h1>

<p align="center">
  <strong>为 macOS 版 Neural Mix Pro 注入中文界面与独立舞台歌词窗</strong><br>
  <sub>纯补丁源码 · 不含商业软件本体 · 卡拉 OK 逐字同步 · 适配副屏投影</sub>
</p>

<p align="center">
  <img alt="macOS" src="https://img.shields.io/badge/macOS-11%2B%20Universal-1D1D1F?style=flat-square">
  <img alt="Type" src="https://img.shields.io/badge/Type-Dylib%20Patch-0071E3?style=flat-square">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-6E6E73?style=flat-square">
</p>

<p align="center">
  <img src="docs/screenshot-main.png" alt="汉化后的主界面" width="84%">
</p>

> 本仓库**仅包含补丁源码**，不包含任何 Algoriddim Neural Mix Pro 商业软件本体或安装包，与 Algoriddim 官方无任何关联。

---

## 核心特性

| 模块 | 说明 |
| :--- | :--- |
| **应用内中文汉化** | 为 Neural Mix Pro 桌面端补齐常用界面中文显示 |
| **独立投影歌词窗** | 标题栏一键呼出或按 `⌘L` 切换，窗口可自由拖动缩放至副屏/教室投影 |
| **自动同步与缩放** | 进程内文件钩子 + Spotlight（`mdfind`）自动匹配歌词，字号随窗口尺寸实时等比缩放 |
| **无损可还原** | 提供独立 `staging` 校验脚本与一键还原脚本，不破坏原始备份 |

## 快速开始

```zsh
# 1. 备份原版应用（还原脚本依赖）
cp -R "/Applications/Neural Mix Pro.app" backup/"Neural Mix Pro-原版.app"

# 2. 编译、注入并重签
zsh build.sh

# 3. 如需还原原版
zsh restore.sh
```

## 开源协议

本项目基于 [MIT License](LICENSE) 开源。
