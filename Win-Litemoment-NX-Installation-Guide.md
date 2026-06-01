# Litemoment NX Installation Guide

This document describes how to install and configure Litemoment NX on Windows. Two versions are available – CPU and GPU – choose according to your hardware.

---

## 1. Version Overview

| Package | Use Case |
|:---|:---|
| `Litemoment_NX_2.0.5_win64-cpu.zip` | Basic features, no additional configuration needed |
| `Litemoment_NX_2.0.5_win64-gpu.zip` | AI ball tracking video generation, requires Nvidia GPU |

Both versions are **portable** – extract and run directly.

---

## 2. Hardware Requirements

- **OS**: Windows 10 / Windows 11 (64-bit)
- **CPU version**: Any reasonably modern hardware
- **GPU version**: Nvidia GPU with CUDA support

---

## 3. CPU Version Installation

> The CPU version is for basic features and does not require CUDA or cuDNN.

1. Download `Litemoment_NX_2.0.5_win64-cpu.zip`
2. Extract the archive to a folder of your choice
3. Open the extracted folder and double-click **`Litemoment NX.exe`** to start the application

✅ Installation complete.

---

## 4. GPU Version Installation

> The GPU version enables AI ball tracking video generation. It requires a properly configured Nvidia deep learning environment.

### Step 1: Check / Install Nvidia Graphics Driver

Make sure the Nvidia driver is installed.

**Check current driver version:**

- Right-click on the desktop and select **NVIDIA Control Panel**
- Click **System Information** at the bottom left
- Look at the **Driver Version** at the top

If no driver is installed, download and install from the [Nvidia Driver Download page](https://www.nvidia.com/Download/index.aspx).

### Step 2: Install CUDA 11.8

#### Download CUDA 11.8

Visit the Nvidia CUDA archive page:
- **[CUDA Toolkit 11.8 Download](https://developer.nvidia.com/cuda-11-8-0-download-archive)**

> ⚠️ Select `Windows` → `x86_64` → `exe (local)`.

#### Installation Steps

1. Download `cuda_11.8.0_xxx_xxx.exe`
2. Run the installer and follow the wizard
3. **Choose "Express" installation** – it selects all necessary components
4. After installation, the system PATH should automatically include CUDA paths

#### Verify Installation

Open Command Prompt (`cmd.exe`) and type:

    nvcc --version

The terminal should display CUDA 11.8 version information.

> 💡 If `nvcc` is not recognized, check that the following path is in your system PATH environment variable:
>
>     C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.8\bin

### Step 3: Install cuDNN 8.9.x

#### Download cuDNN

Visit the Nvidia cuDNN download page:
- **[cuDNN Download](https://developer.nvidia.com/cudnn)**

> ⚠️ You need a **free Nvidia Developer account** to download cuDNN.
>
> 💡 Download **cuDNN for CUDA 11.x**, version **8.9.x**.

#### Configuration Steps

1. Download `cudnn-windows-x86_64-8.9.x.x_cuda11-archive.zip`
2. Extract the ZIP file – you will get three folders: `bin`, `include`, `lib`
3. Locate your CUDA 11.8 installation directory:
   
       C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.8
   
4. Copy the contents of each cuDNN folder into the corresponding CUDA folder:

| Source Folder | Destination Folder |
|:---|:---|
| cuDNN `bin` | `C:\...\CUDA\v11.8\bin` |
| cuDNN `include` | `C:\...\CUDA\v11.8\include` |
| cuDNN `lib` | `C:\...\CUDA\v11.8\lib` |

> ⚠️ This will **merge** folders and will not overwrite existing CUDA files.

### Step 4: Configure Environment Variables

Make sure the following paths are in your system **PATH** (via Control Panel → System Properties):

    C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.8\bin
    C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.8\lib

> 💡 With default CUDA installation, these are added automatically. If you encounter CUDA runtime errors, manually verify and add them.

### Step 5: Start the GPU Version

1. Download `Litemoment_NX_2.0.5_win64-gpu.zip`
2. Extract to a folder of your choice
3. Open the extracted folder and double-click **`Litemoment NX.exe`**

✅ Environment is ready – Litemoment NX should now run with GPU acceleration.

---

## 5. Environment Checklist

Before launching the GPU version, verify:

- ✅ Nvidia graphics driver installed
- ✅ CUDA 11.8 installed and verified via `nvcc --version`
- ✅ cuDNN 8.9.x files copied to the CUDA directory
- ✅ PATH contains CUDA `bin` and `lib` folders

---

## 6. Troubleshooting

### Q1: Missing CUDA runtime error when starting GPU version

**Solution**: Verify CUDA 11.8 is properly installed and that `C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v11.8\bin` is in your PATH.

### Q2: `nvcc --version` not recognized

**Solution**: Manually add the CUDA `bin` directory to your system PATH, then **restart Command Prompt**.

### Q3: cuDNN installed but still not working

**Solution**: Double-check that the cuDNN files were copied to the correct folders. After copying, **restart your computer** to ensure all DLLs are loaded properly.

---

## 7. Official Resources

| Resource | Link |
|:---|:---|
| Litemoment Website | [www.litemoment.com](https://www.litemoment.com) |
| Nvidia Driver Download | [https://www.nvidia.com/Download/index.aspx](https://www.nvidia.com/Download/index.aspx) |
| CUDA 11.8 Download | [https://developer.nvidia.com/cuda-11-8-0-download-archive](https://developer.nvidia.com/cuda-11-8-0-download-archive) |
| cuDNN Download | [https://developer.nvidia.com/cudnn](https://developer.nvidia.com/cudnn) |
| Nvidia Developer Registration | [https://developer.nvidia.com/login](https://developer.nvidia.com/login) |
| CUDA Installation Guide | [https://docs.nvidia.com/cuda/](https://docs.nvidia.com/cuda/) |

---

## 8. Contact

For issues not covered in this guide, please visit the [Litemoment website](https://www.litemoment.com) for latest information and support.