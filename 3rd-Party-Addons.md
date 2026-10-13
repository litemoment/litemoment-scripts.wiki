# 第三方扩展工具

以下收录与足球视频分析、观看体验相关的第三方浏览器扩展工具。

---

## Soccer-cam: Interactive Camera for YouTube

**Soccer-cam** 是一款面向 YouTube 足球比赛视频的交互式摄像机控制扩展。它让你在观看广角足球录像时，能够像操纵真实摄像机一样自由地平移和缩放画面，聚焦于场上的任意球员或区域。扩展基于 **WebGPU** 驱动，视频渲染流畅。

### 核心功能

| 功能 | 说明 |
|------|------|
| **手动控制** | 点击扩展图标激活摄像机；拖动平移，滚轮缩放 |
| **视图模式** | 支持 Plane（平面）、Cylinder（圆柱面）、Sphere（球面）三种投影 |
| **导入路径** | 加载 `director.json` + `calibration.json`，自动回放预设镜头运动 |
| **示例资源** | 提供 11v11 和 7v7 场地的示例文件与视频链接 |

### 快速开始

1. 在 Chrome 应用商店安装扩展。
2. 打开一个 YouTube 足球比赛视频。
3. 点击浏览器工具栏中的 Soccer-cam 图标，激活摄像机控制。
4. 拖动鼠标平移画面，滚动滚轮缩放。

如需使用预设镜头路径，点击扩展面板中的 **“Load files…”** 按钮，同时导入 `director.json` 和 `calibration.json` 两个文件即可。

### 示例文件

**11v11 场地：**

- 视频：https://www.youtube.com/watch?v=-0_K-9SM1qw
- director.json：https://raw.githubusercontent.com/shrekshao/soccercam-director/refs/heads/main/examples/11v11/director.json
- calibration.json：https://raw.githubusercontent.com/shrekshao/soccercam-director/refs/heads/main/examples/11v11/calibration.json

**7v7 场地：**

- 视频：https://youtu.be/saqDgDwmB5w
- director.json：https://raw.githubusercontent.com/shrekshao/soccercam-director/refs/heads/main/examples/7v7/director.json
- calibration.json：https://raw.githubusercontent.com/shrekshao/soccercam-director/refs/heads/main/examples/7v7/calibration.json

### 扩展信息

| 项目 | 详情 |
|------|------|
| 版本 | 0.1.0 |
| 最后更新 | 2026-09-29 |
| 提供方 | 55checkin.com |
| 大小 | 30.73 KiB |
| 语言 | English |
| 数据收集 | 不收集用户数据 |
| 安装地址 | [Chrome 应用商店](https://chromewebstore.google.com/detail/soccer-cam-interactive-ca/aamdalgkfccfojdnlfogdngcnfmobmjh) |
| 格式文档 | [soccercam-director](https://github.com/shrekshao/soccercam-director) |