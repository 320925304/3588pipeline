# NVIDIA 环境配置

> 在 Linux 或 Windows 上用 CUDA + TensorRT + FFmpeg-with-NVDEC 跑本项目的环境准备。

## 硬件要求

| 组件 | 最低 | 推荐 |
|---|---|---|
| GPU | RTX 2060 / T4 | RTX 3080+ / A10 / L4 |
| 显存 | 4GB | 8GB+ (INT8/FP16 多 batch) |
| 系统 | Ubuntu 20.04 / Windows 10+ | Ubuntu 22.04 |

## 软件依赖

| 组件 | 版本 | 用途 |
|---|---|---|
| CUDA Toolkit | ≥ 11.0 | GPU 计算 |
| cuDNN | ≥ 8.0 | DNN primitives |
| TensorRT | ≥ 8.0 | 推理优化 |
| FFmpeg | 自编译 ≥ 5.0 | 必须带 `--enable-nvdec --enable-nvenc` |

## 安装 CUDA (Ubuntu)

```bash
# 添加 NVIDIA 源
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-keyring_1.1-1_all.deb
sudo dpkg -i cuda-keyring_1.1-1_all.deb
sudo apt update
sudo apt install cuda-toolkit-12-2

# 验证
nvcc --version
nvidia-smi
```

## 安装 cuDNN

```bash
sudo apt install libcudnn8 libcudnn8-dev

# 验证
cat /usr/include/cudnn_version.h | grep CUDNN_MAJOR -A 2
```

## 安装 TensorRT

### 方式 1: apt
```bash
sudo apt install libnvinfer8 libnvinfer-dev libnvinfer-plugin-dev
```

### 方式 2: tar 包
```bash
# 从 https://developer.nvidia.com/tensorrt 下载
tar -xzvf TensorRT-8.x.x.Linux.x86_64-gnu.cuda-12.x.tar.gz
export TENSORRT_DIR=$(pwd)/TensorRT-8.x.x
export LD_LIBRARY_PATH=$TENSORRT_DIR/lib:$LD_LIBRARY_PATH
```

## 编译带 NVDEC/NVENC 的 FFmpeg

默认系统 FFmpeg 通常不带 NVDEC/NVENC，必须自编译：

```bash
# 1) NVIDIA 头文件
git clone https://git.videolan.org/git/ffmpeg/nv-codec-headers.git
cd nv-codec-headers
make install

# 2) FFmpeg 源码
git clone https://git.ffmpeg.org/ffmpeg.git
cd ffmpeg
./configure \
  --enable-nvdec \
  --enable-nvenc \
  --enable-cuda \
  --enable-cuvid \
  --enable-nonfree \
  --enable-libnpp \
  --enable-shared
make -j$(nproc)
sudo make install
```

验证：
```bash
ffmpeg -hwaccels | grep -E "cuda|nvdec"
ffmpeg -encoders | grep nvenc
```

## 模型转换

ONNX → TensorRT engine：

```bash
# FP16
/usr/src/tensorrt/bin/trtexec \
  --onnx=yolov8n.onnx \
  --saveEngine=yolov8n.engine \
  --fp16

# INT8 (需要校准缓存)
/usr/src/tensorrt/bin/trtexec \
  --onnx=yolov8n.onnx \
  --saveEngine=yolov8n_int8.engine \
  --int8 \
  --calib=calibration_cache.bin

# 显式设置 workspace
/usr/src/tensorrt/bin/trtexec \
  --onnx=yolov8n.onnx \
  --saveEngine=yolov8n.engine \
  --fp16 \
  --workspace=4096
```

## 编译项目

```bash
cd vision-inference-pipeline
cmake -S . -B build -DPLATFORM=nvidia
cmake --build build -j$(nproc)
```

Windows 上：
- 用 MSVC (VS 2019/2022)
- CUDA + TensorRT 全套需装在 Windows 版本
- 路径无空格

## 验证

```bash
# GPU 状态
nvidia-smi

# 跑 demo
./build/video_pipeline --backend nvidia --verbose \
  test.mp4 yolov8n.engine 640 640

# 期望 verbose 输出:
# [PIPELINE] stages: NVDEC -> CUDA -> TensorRT -> NVENC
# [TRT] input_binding: images
# [TRT] output_binding: output0
# [TRT] input_mode: device
```

## 性能调优

| 参数 | 效果 |
|---|---|
| `--fp16` | 推理 ~2× 加速，精度损失极小 |
| `--int8` | 推理 ~3-4× 加速，需要校准数据 |
| `--workspace 4096` | 更多 workspace 给层融合 |
| `--gpu 0` | 选择 GPU 设备 |

## 常见问题

### `AV_PIX_FMT_CUDA` not supported
- FFmpeg 必须用 `--enable-cuvid --enable-cuda` 编译
- CUDA 驱动版本要匹配 Toolkit

### TensorRT engine 不兼容
- engine 是平台相关的
- 必须在目标机器上重新构建
- TensorRT 版本必须与运行时一致

### NVENC 编码器不可用
- 确认 GPU 支持 NVENC：`nvidia-smi -q | grep Encoder`
- 确认 FFmpeg 用 `--enable-nvenc` 编译
- 驱动版本 ≥ 470

### Windows 下找不到 TensorRT
- 设置 `TENSORRT_DIR` 环境变量
- 或在 CMake 命令行：`cmake -DTENSORRT_DIR="C:\TensorRT-8.6" ...`

## 多 GPU

```bash
# 列出所有 GPU
nvidia-smi -L

# 选第二张卡
./video_pipeline --backend nvidia --gpu 1 test.mp4 yolov8n.engine
```

每个进程默认独占一张卡。如果要单进程用多卡，需要修改 pipeline_runner 加多 context。

## 相关页面
- [[RK3588环境配置]] / [[构建指南]] / [[性能基准]] / [[部署对比]]
