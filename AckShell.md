# AckShell

现代化终端应用，支持 SSH、串口、文件浏览器、主题定制与 X11 转发。

## 项目概述

AckShell 是一个功能丰富的跨平台终端模拟器。

### 技术栈

| 层级 | 技术 |
|------|------|
| **前端框架** | React 19, TypeScript 5.4, Vite 6, Zustand 5 |
| **终端引擎** | xterm.js (fork 分支 canvas-bg) |
| **后端 (nshell)** | Rust 1.94, Tauri 2.x |
| **后端 (ackshell-term)** | Node.js, Electron 29+ |
| **跨平台组件** | portable-pty, serialport, russh (SSH/SFTP) |

### 核心特性

- **多协议支持**: SSH (含 SFTP 文件浏览)、串口连接、本地 Shell
- **文件浏览器**: 本地文件系统 + SSH 远端 SFTP 双向传输
- **主题系统**: 11 个应用主题 + 16+ 终端主题，支持 ANSI 16 色自定义
- **窗口效果**: Windows 亚克力/模糊/Mica 透明效果
- **X11 转发**: vcxsrv 自动发现与懒启动
- **国际化**: 完整中英文支持 (zh-CN, en-US)

## 快速开始

### nshell (Tauri 版本)

基于 Tauri 2.x + Rust 的现代化实现，主推版本。

- **前端**: React 19 + xterm.js + Zustand
- **后端**: Rust，提供文件系统、SSH、会话管理、字体服务
- **特色**: 原生窗口效果 (亚克力/模糊)、更小的二进制体积

## 许可证

MIT License
