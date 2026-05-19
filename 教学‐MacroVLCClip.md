# 🎬 MacroVLCClip：Mac 一键截取 VLC 精彩片段

> 用自定义热键（`⌃ Control + ⇧ Shift + ⌘ Command + L`）将 VLC 当前播放的视频，**倒退 20 秒，截取 25 秒**，自动保存为 MP4。  
> 支持参数微调、宽高比智能编码，所有代码开源。

---

## ✨ 功能特色

- **超快触发**：在任意界面按下热键，自动从 VLC 抓取当前视频信息。
- **智能倒退**：默认回溯 20 秒，截取 25 秒（可随意修改）。
- **智能编码**：
  - 16:9 视频 → 精确重新编码（准确到帧）
  - 其他比例 → 流拷贝（极速无损）
- **自动命名**：`原文件名_clip_起始秒数s-LITE.mp4`
- **通知反馈**：成功 / 失败均有系统通知。

---

## 📦 准备工作

### 0. 安装 VLC（必需）
MacroVLCClip 依赖 VLC 播放器来获取当前播放的视频信息。  
- 前往 [VLC 官网](https://www.videolan.org/vlc/) 下载 macOS 版本  
- 或者使用 Homebrew 安装：
  ```bash
  brew install --cask vlc
  ```
- 安装后，**至少运行一次 VLC** 并播放任意本地视频，确保 VLC 能正常访问。

### 1. 安装 FFmpeg（必需）
打开 **终端 (Terminal)**，运行：
```bash
brew install ffmpeg
```
> 如果没有 `brew`，请先安装 [Homebrew](https://brew.sh/)。

### 2. 下载 MacroVLCClip 脚本
从 GitHub 仓库下载文件：
- `vlc-clip.scpt` → 核心截取逻辑

**仓库地址**：[https://github.com/litemoment/litemoment-scripts/tree/main/MacroVLCClip](https://github.com/litemoment/litemoment-scripts/tree/main/MacroVLCClip)

> 你需要按照步骤3手动创建`MacroVLCClip.workflow` → Automator 快速操作脚本，把下面的代码复制进去。

---

## 🛠 安装步骤

### 步骤 1：放置脚本文件
将下载的 `vlc-clip.scpt` 放到一个固定位置，例如：
```
/Users/你的用户名/myfiles/scripts/vlc-clip.scpt
```

> ⚠️ **记住这个路径**，后面要用到。

### 步骤 2：修改脚本中的 ffmpeg 路径（重要）
用 **脚本编辑器** 或 **文本编辑** 打开 `vlc-clip.scpt`，找到最开头的两行：
```applescript
property ffprobeBin : "/opt/homebrew/bin/ffprobe"
property ffmpegBin : "/opt/homebrew/bin/ffmpeg"
```
- **Intel Mac**：改为 `/usr/local/bin/ffprobe` 和 `/usr/local/bin/ffmpeg`
- **M1/M2/M3 Mac**：保持 `/opt/homebrew/bin/...` 即可

### 步骤 3：创建 Automator 快速操作
1. 打开 **自动操作 (Automator)**  
2. 新建 → 选择 **“快速操作”**  
3. 右上角配置：
   - **工作流收到：** `没有输入`  
   - **位于：** `任何应用程序`  
4. 左侧搜索 `运行 AppleScript`，拖到右侧工作区  
5. 粘贴以下代码（**记得修改脚本路径**）：

```applescript
on run {input, parameters}
    -- ⚠️ 请改成你实际的 vlc-clip.scpt 路径
    set scriptPath to POSIX file "/Users/你的用户名/myfiles/scripts/vlc-clip.scpt"

    -- 自定义参数（可随意修改）
    set typeStr to "LITE"          -- 片段标签
    set hindSightSecs to 20        -- 倒退秒数
    set trimLength to 25           -- 截取长度（秒）

    -- 参数范围限制
    if hindSightSecs < 5 then set hindSightSecs to 5
    if hindSightSecs > 180 then set hindSightSecs to 180
    if trimLength < 5 then set trimLength to 5
    if trimLength > 180 then set trimLength to 180

    -- 调用核心脚本
    run script scriptPath with parameters {typeStr, hindSightSecs, trimLength}
    return input
end run
```

6. 按 `⌘ + S` 保存，命名为 **`MacroVLCClip`**

<img width="600" alt="1 Automator-Setup" src="https://github.com/user-attachments/assets/767be002-a1b5-42dc-bc85-c2fc3186e098" />

---

### 步骤 4：绑定全局热键
1. 打开 **系统设置** → **键盘** → **键盘快捷键**  
2. 左侧选择 **“服务”** → 右侧下滑到 **“通用”** 分类  
3. 找到你刚保存的 **`MacroVLCClip`**  
4. 双击右侧的 `（无）` → 按下组合键：  
   `Control + Shift + Command + L`  
   （屏幕会显示 ⌃⇧⌘L）  
5. 点击 **“完成”**，关闭设置。

> 💡 重复以上步骤，为宏键盘不同键值热键设定多种类型及时长的短视频输出。

<img width="400" alt="2 Keyboard-Shortcuts" src="https://github.com/user-attachments/assets/7ae1ba66-362a-474d-88a0-84500a2d2de1" />

---

## 🎯 如何使用

<img width="262" height="260" alt="3 Allow-Permission" src="https://github.com/user-attachments/assets/a0e17236-8800-4e0e-b693-992ede13ec29" />

1. 打开 **VLC**，播放任意视频  
2. 当你看到一个精彩画面时，**按下刚刚设置的热键**（例如 ⌃⇧⌘L）  
3. 系统会：
   - 读取当前播放位置，倒退 20 秒  
   - 从那里开始截取 25 秒  
   - 自动保存到 `~/.litemoment/media/trim/`  
4. 右上角会弹出通知：  
   ✅ **“视频截取成功”** + 文件名

> 📁 保存路径默认为：  
> `/Users/你的用户名/.litemoment/media/trim/`  
> 可以在 `vlc-clip.scpt` 里修改 `outputDir` 变量。

---

## ⚙️ 高级自定义

### 修改截取时长 / 倒退秒数
- 在 **Automator 代码** 里改 `hindSightSecs` 和 `trimLength`  
- 或者在 `vlc-clip.scpt` 里直接修改默认值（`property` 部分）

### 改变输出文件夹
打开 `vlc-clip.scpt`，找到这一行：
```applescript
set outputDir to (system attribute "HOME") & "/.litemoment/media/trim"
```
改成你喜欢的路径，例如：
```applescript
set outputDir to "/Users/你的用户名/Movies/Clips"
```

### 改变编码质量（针对 16:9 视频）
修改 `-crf 23` 参数：数字越小画质越高（18~28），23 是很好的平衡。

---

## ❓ 常见问题

| 问题 | 解决办法 |
|------|----------|
| 按下热键没反应 | ① 检查系统设置 → 键盘快捷键中是否成功绑定；② 重启 Mac 试试 |
| 弹出“无法获取文件路径” | 确保 VLC 正在播放一个**本地视频**（不是网络流或 DVD） |
| FFmpeg 命令找不到 | 确认已安装 ffmpeg，并在脚本中写对了路径（`which ffmpeg` 可查看） |
| 截取起点不准 | 非 16:9 视频使用流拷贝模式，起点会在最近的关键帧。想精确请改用重新编码模式（删除 `-c:v copy` 等） |
| 保存目录没权限 | 手动在终端运行 `mkdir -p ~/.litemoment/media/trim` 创建 |

---

## 📥 开源与反馈

- **GitHub 仓库**：[https://github.com/litemoment/litemoment-scripts/tree/main/MacroVLCClip](https://github.com/litemoment/litemoment-scripts/tree/main/MacroVLCClip)  
- 欢迎提 Issue、PR，或分享你的改进版本。

---

## 🧠 原理简述

1. Automator 接收热键 → 调用 `vlc-clip.scpt`  
2. AppleScript 向 VLC 询问 `path of current item` 和 `current time`  
3. 使用 `ffprobe` 读取视频分辨率，判断是否为 16:9  
4. 调用 `ffmpeg` 按不同的编码策略截取片段  
5. 保存文件并发送系统通知

---

**现在就去试试吧！**  
一键捕捉你 VLC 里的每一个高能瞬间 🎉
