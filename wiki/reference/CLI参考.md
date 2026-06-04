# CLI 参考

> 完整命令行参数手册。所有选项在 `src/app_config.cpp` 中解析，`--help` 也由同一文件输出。

## 用法

```
video_pipeline [options] <video_or_rtsp> <model_file> [width] [height]
```

- `<video_or_rtsp>`：本地文件路径或 `rtsp://...` URL
- `<model_file>`：`.rknn`（Rockchip）/ `.engine`（NVIDIA）/ `.onnx`（如启用 ORT）
- `[width] [height]`：模型输入尺寸，可省略（自动从模型读取）

## 完整选项表

### 后端选择

| 选项 | 取值 | 说明 |
|---|---|---|
| `--backend` | `rockchip` / `mpp` / `nvidia` / `nvdec` | 一键设置 3 个阶段 (decoder+preproc+infer) 的后端预设 |
| `--gpu` | 整数 | GPU 设备 ID，同时设置 `CUDA_DEVICE` 环境变量 |
| `--rknn-core-mask` | `auto`/`0`/`1`/`2`/`0_1`/`0_2`/`1_2`/`0_1_2`/`all` | RKNN 推理核心掩码 |

### 输入控制

| 选项 | 取值 | 说明 |
|---|---|---|
| `--max-frames` | 整数 (0=无限) | 最大处理帧数 |
| `--infer-workers` | 整数 (0=自动) | 推理 worker 数量 (auto: RKNN=3, 其它=1) |
| `--progress-every` | 整数 (默认 30) | 每 N 帧打印一次进度日志 |
| `--rknn-zero-copy` | `true`/`false` (默认 true) | RKNN 优先尝试 DMA RGB 输入，失败回退 host copy |
| `--letterbox` | `true`/`false` (默认 true) | 预处理是否带 letterbox padding |
| `--model-output-layout` | `auto`/`yolov8_flat_8400x84`/`yolov8_rknn_branch_6`/`yolov8_rknn_branch_9`/`yolo26_e2e` | 显式指定模型输出布局 |

### 检测阈值

| 选项 | 取值 | 说明 |
|---|---|---|
| `--conf-threshold` | 浮点 (默认 0.25) | 置信度阈值 |
| `--nms-threshold` | 浮点 (默认 0.45) | NMS IoU 阈值 |
| `--labels-path` | 路径 | 类别标签文件路径（每行一个） |
| `--postproc` | `auto`/`yolov8`/`yolo26`/`yolov5` | 后处理后端 |

### 调试

| 选项 | 说明 |
|---|---|
| `--verbose` | 打开详细日志（后端能力、阶段信息、计时） |
| `--dump-first-frame` | 导出首帧推理输入为 `dump_first_frame.ppm` |

### 可视化与输出

| 选项 | 取值 | 说明 |
|---|---|---|
| `--display` | 标志 | 打开显示窗口 |
| `--display-max-width` | 整数 | 显示路径最大宽度，0=不限制 |
| `--display-max-height` | 整数 | 显示路径最大高度，0=不限制 |
| `--visual-style` | `classic`/`yolo` (默认 yolo) | 检测框/标签风格 |
| `--output-video` | 路径 | 输出带框视频 |
| `--output-rtsp` | URL | 输出带框 RTSP 推流 |
| `--output-overlay` | `cpu`/`rga`/`quality`/`fast` | 输出视频叠加方式 (Rockchip 自动=rga) |

### 编码器

| 选项 | 取值 | 说明 |
|---|---|---|
| `--encoder-output` | 路径 | 写**原始**解码视频流 (无叠加) |
| `--encoder-codec` | `h264`/`avc`/`h265`/`hevc` (默认 h264) | 编码格式 |
| `--encoder-bitrate` | 整数 (0=自动) | 编码码率 bps |
| `--encoder-fps` | 整数 (0=源 fps) | 编码帧率 |
| `--encoder-low-latency` | `true`/`false`/`auto` (RTSP 时自动 true) | 低延迟编码 profile |

### 帮助

| 选项 | 说明 |
|---|---|
| `-h`, `--help` | 打印帮助并退出 |

## RTSP 环境变量

通过 `VIP_RTSP_*` 调整 RTSP 客户端行为：

| 变量 | 取值 | 说明 |
|---|---|---|
| `VIP_RTSP_TRANSPORT` | `tcp` / `udp` | RTSP 传输层 |
| `VIP_RTSP_STIMEOUT_US` | 微秒 | socket 超时 |
| `VIP_RTSP_LOW_DELAY` | `true` / `false` | 低延迟标志 |

## 典型命令集

### 跑通 + 看进度
```bash
./video_pipeline --backend nvidia --verbose test.mp4 yolov8n.engine
```

### 限帧调试
```bash
./video_pipeline --backend nvidia --max-frames 10 --dump-first-frame test.mp4 yolov8n.engine
```

### RK3588 全速跑 RTSP + 推 RTSP
```bash
./video_pipeline --backend rockchip --rknn-core-mask 0_1_2 \
  rtsp://camera/stream yolov8n.rknn 640 640 \
  --output-rtsp rtsp://server/live --encoder-fps 25
```

### 多 GPU 服务器选卡
```bash
./video_pipeline --backend nvidia --gpu 1 test.mp4 yolov8n.engine
```

### 写带框视频 + 原始码流双输出
```bash
./video_pipeline --backend nvidia test.mp4 yolov8n.engine \
  --output-video vis.mp4 \
  --encoder-output raw.h264
```

## 错误信息

启动时报错通常由 `validateAppConfig` 抛出，格式：
```
Requested <stage> backend '<name>' is not available in this build. Available: <list>
```

含义：用户指定的后端在当前二进制里没编进去，需要重新 `cmake -DPLATFORM=...` 或开启对应 `ENABLE_*` 宏。

## 相关页面
- [[快速开始]] / [[后端系统]] / [[系统架构]]
