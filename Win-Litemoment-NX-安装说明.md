# Litemoment NX 安装说明

本文档介绍如何在 Windows 系统上安装和配置 Litemoment NX。软件提供 CPU 和 GPU 两个版本，请根据您的硬件配置选择对应的安装包。

---

## 一、版本概述

| 安装包 | 适用场景 |
|:---|:---|
| `Litemoment_NX_2.0.5_win64-cpu.zip` | 基础软件功能，无需额外配置 |
| `Litemoment_NX_2.0.5_win64-gpu.zip` | 生成 AI 追球视频，需 Nvidia GPU |

两个版本均为解压后直接运行即可使用的**绿色免安装软件**。

---

## 二、硬件要求

- **操作系统**：Windows 10 / Windows 11（64 位）
- **CPU 版本**：基本硬件配置即可运行
- **GPU 版本**：需要配备 Nvidia 显卡，且支持 CUDA 运算

---

## 三、CPU 版本安装

> CPU 版本适用于基础的软件功能，无需安装 CUDA 或 cuDNN。

1. 下载 `Litemoment_NX_2.0.5_win64-cpu.zip`
2. 将压缩包解压到您选择的目录
3. 进入解压后的目录，双击 **`Litemoment NX.exe`** 启动程序

✅ 安装完成。

---

## 四、GPU 版本安装

> GPU 版本可用于生成 AI 追球视频，需要提前配置好 Nvidia 深度学习运行环境。

### 步骤 1：检查并安装 Nvidia 显卡驱动

启动 Litemoment NX GPU 版本前，请确保 Nvidia 显卡驱动已正确安装。

**查看当前驱动版本：**

- 右键点击桌面空白处，选择 **NVIDIA 控制面板**
- 点击左下角 **系统信息**
- 查看顶部 **驱动程序版本**

如果未安装显卡驱动，请访问 [Nvidia 驱动下载页面](https://www.nvidia.com/Download/index.aspx) 下载并安装。

### 步骤 2：安装 CUDA 11.8

#### 下载 CUDA 11.8

访问 Nvidia CUDA 存档页面：
- **[CUDA Toolkit 11.8 下载地址](https://developer.nvidia.com/cuda-11-8-0-download-archive)**

> ⚠️ 请选择 `Windows` → `x86_64` → `exe (local)` 安装包格式。

#### 安装步骤

1. 下载 `cuda_11.8.0_xxx_xxx.exe`
2. 运行安装程序，跟随向导完成安装
3. **建议选择“精简”（Express）安装**，自动选中所有必要组件
4. 安装完成后，系统环境变量应自动添加 CUDA 路径

#### 验证安装

打开命令提示符（`cmd.exe`），输入以下命令：

    nvcc --version

终端应显示 CUDA 11.8 版本信息，表示安装成功。

> 💡 若提示 `nvcc` 不是可执行命令，请检查系统 PATH 环境变量是否包含以下路径：
>
>     C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.8\bin

### 步骤 3：安装 cuDNN 8.9.x

#### 下载 cuDNN

访问 Nvidia cuDNN 下载页面：
- **[cuDNN 下载地址](https://developer.nvidia.com/cudnn)**

> ⚠️ 下载 cuDNN 需要注册并登录 **免费的 Nvidia 开发者账户**。
>
> 💡 请下载 **cuDNN for CUDA 11.x** 版本，版本号需为 **8.9.x** 系列。

#### 安装配置步骤

1. 下载 `cudnn-windows-x86_64-8.9.x.x_cuda11-archive.zip`
2. 解压 ZIP 包，得到 `bin`、`include`、`lib` 三个文件夹
3. 定位 CUDA 11.8 安装目录：
   
       C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.8
   
4. 将 cuDNN 解压包中的三个文件夹（`bin`、`include`、`lib`）的内容**分别复制**到 CUDA 目录的对应文件夹中

| 源文件夹 | 目标文件夹 |
|:---|:---|
| cuDNN 包中的 `bin` | `C:\...\CUDA\v11.8\bin` |
| cuDNN 包中的 `include` | `C:\...\CUDA\v11.8\include` |
| cuDNN 包中的 `lib` | `C:\...\CUDA\v11.8\lib` |

> ⚠️ 此项操作会**合并**文件夹内容，不会覆盖 CUDA 现有文件，请放心操作。

### 步骤 4：配置环境变量

确认以下路径已添加至系统 **PATH** 环境变量中（可通过控制面板或系统属性进行编辑）：

    C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.8\bin
    C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.8\lib

> 💡 如果使用 CUDA 默认安装路径，这些路径应在安装过程中自动添加。若遇到 CUDA 相关运行时错误，请手动检查并补充。

### 步骤 5：启动 GPU 版本

1. 下载 `Litemoment_NX_2.0.5_win64-gpu.zip`
2. 解压到您选择的目录
3. 进入解压后的目录，双击 **`Litemoment NX.exe`** 启动程序

✅ 环境配置完成，Litemoment NX 应能正常调用 GPU 进行计算。

---

## 五、环境验证清单

启动 GPU 版本前，请确认以下所有项目：

- ✅ Nvidia 显卡驱动已正确安装
- ✅ CUDA 11.8 已安装并通过 `nvcc --version` 验证
- ✅ cuDNN 8.9.x 文件已复制到 CUDA 目录
- ✅ PATH 环境变量包含 CUDA `bin` 和 `lib` 路径

---

## 六、常见问题排除

### Q1：启动 GPU 版本时提示缺少 CUDA 运行时

**解决方法**：确认 CUDA 11.8 已正确安装，PATH 环境变量中包含 `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.8\bin`。

### Q2：`nvcc --version` 命令无法识别

**解决方法**：手动将 CUDA `bin` 目录添加到系统 PATH 环境变量，然后**重启命令提示符**。

### Q3：cuDNN 安装后功能仍不正常

**解决方法**：确认复制 cuDNN 文件时覆盖了正确的目标目录，可重新执行一次复制操作。部分系统在部署 cuDNN 后建议**重启计算机**以确保 DLL 正确加载。

---

## 七、官方参考资源

| 资源 | 链接 |
|:---|:---|
| Litemoment 官网 | [www.litemoment.com](https://www.litemoment.com) |
| Nvidia 驱动下载 | [https://www.nvidia.com/Download/index.aspx](https://www.nvidia.com/Download/index.aspx) |
| CUDA 11.8 下载 | [https://developer.nvidia.com/cuda-11-8-0-download-archive](https://developer.nvidia.com/cuda-11-8-0-download-archive) |
| cuDNN 下载 | [https://developer.nvidia.com/cudnn](https://developer.nvidia.com/cudnn) |
| Nvidia 开发者注册 | [https://developer.nvidia.com/login](https://developer.nvidia.com/login) |
| CUDA 安装指南 | [https://docs.nvidia.com/cuda/](https://docs.nvidia.com/cuda/) |

---

## 八、联系方式

如遇本文档未涵盖的问题，欢迎访问 [Litemoment 官方网站](https://www.litemoment.com) 获取最新信息和技术支持。