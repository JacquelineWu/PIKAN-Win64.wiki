# GPU 加速（CUDA 优先）

PIKAN 自带一层 CUDA 加速：**不装 CUDA Toolkit、不引任何 NuGet 包**，
直接 P/Invoke 驱动自带的 `nvcuda.dll`（CUDA Driver API），把手写的 PTX 交给驱动 JIT 编译执行。

```
GpuAccel.cs       CUDA 上下文 + PTX JIT + kernel 调度 + 设备缓冲复用（失败自动降级）
GpuResampler.cs   BitmapSource ↔ CUDA 的桥接，不可用时回落 WIC
Kernels/pikan.ptx kernel 源码（文本，随输出目录复制，驱动运行时 JIT）
```

## kernel

| kernel | 用途 | 说明 |
|---|---|---|
| `resize_mitchell` | 主视图精修 | Mitchell-Netravali，带 area sampling（缩放比越大核越宽，抗走样），每方向最多 16 taps，权重归一化 |
| `resize_bilinear` | 兜底重采样 | 结构最简单，Mitchell 不可用时顶上 |
| `gauss_h` / `gauss_v` | 分离高斯模糊 | 权重由 host 预计算后上传，半径取 3σ。原用于切图对焦动画，该动画已取消，kernel 保留备用 |

## 介入点

**主视图精修**：清晰图解码完成后，GPU 把它重采样到「屏幕实际显示像素」尺寸
（原图尺寸 × FitFactor × zoom × DPI）。输出恰好等于显示像素，WPF 不再二次采样，
且降采样用的是 Mitchell 而不是 WPF 的插值。缩放 / 旋转停止 **140 ms** 后重做一次，
连续操作只保留最后一次。**放大不精修**（那只会凭空造像素），交给 `RenderTransform`。

## 降级链：CPU 上的 AVX2 Mitchell

CUDA 不可用（无 NVIDIA 卡 / 驱动太旧 / PTX 加载失败）时**不降画质**——
精修改由 `CpuResampler` 在 CPU 上跑同一套 Mitchell-Netravali：
`System.Runtime.Intrinsics` 的 AVX2 + FMA，分离式两趟（水平 → 垂直），权重表预计算并紧凑打包。
没有 AVX2 的机器再退到标量版，最后才落回 WIC。

高频测试图（3px 棋盘 + 细条纹 + 噪点，1536×960 → 983×614）实测：

| 实现 | 耗时 | 与 CUDA 版逐字节平均差 | PSNR |
|---|---|---|---|
| CUDA（PTX kernel，2D 卷积） | 2–3 ms | — | — |
| **CPU AVX2（分离两趟）** | 20–23 ms | **0.38**（最大 1） | 52.4 dB |
| WIC `TransformedBitmap` | 5–8 ms | 9.06 | — |

也就是说：**WIC 快 3 倍，但画质明显不如**；CPU 版在高频细节上几乎复刻了 CUDA 的结果
（差 0.38 个灰阶，肉眼不可见）。`--cmp` 会把这三个数都量出来。

## kernel 验证

每个 kernel 都写了独立的 CPU 参考实现做逐字节比对（随机噪声图，容差 1/255）：

| kernel | 用例 | 结果 |
|---|---|---|
| `resize_mitchell` | 8×8→4×4、4×4→8×8、8×8→8×8、16×9→7×5、64×48→16×12 | 全部 **maxDiff = 0** |
| `gauss_h` / `gauss_v` | 12×12、σ=2、r=6 | **maxDiff = 0** |
| 常数图归一化自检 | 1×1→4×4、4×4→8×8、8×8→4×4、7×5→16×9 | 偏差 **0** |

实测（RTX 3080 Laptop / 48 SM / sm_86 / CUDA 13.4，含 H2D + D2H）：

- 重采样 1920×1080 → 960×540：**约 3.7 ms**
- 高斯模糊 1920×1080、r=42：**约 6.6 ms**

## 开关

- **Ctrl+G** 切换 CUDA / CPU 后端，状态栏右端显示当前后端与设备名
- `--nogpu` 强制 CPU 渲染（走 AVX2），便于对比
- `--noavx` 关掉 CPU 的 AVX2 Mitchell，回落到 WIC 双线性
- `--novram` 关掉显存常驻 + 结果缓存
- `--vram=50` 设定显存缓存可占总显存的百分比（默认 50，夹 5–80）
- `--tightvram` 让显存缓存紧跟随窗口（旧行为）
- `--nowrap` 让预载窗口回到线性截断
- `--noreuse` 关掉复用位图
- `--nod3d` 关掉 D3D9 零拷贝通道，强制走复用位图
- `--nogpupref` 禁止程序自动向 Windows 图形首选项申请高性能 GPU
- `--cmp <图片或目录>` 自检：同一张图分别用 GPU / CPU / WIC 重采样，比对差异与耗时，写 `gpu.log` 后退出

诊断日志在 `%LOCALAPPDATA%\PIKAN\gpu.log`（只记初始化与异常，正常路径几乎不写盘）。

## 两个坑

**① CUDA 初始化要 1~2 秒。** 凡是界面上读 GPU 状态的地方都用 `GpuAccel.IsReady`
（不触发初始化），否则 UI 线程会被这 2 秒整个卡住（实测启动冻结 2 秒，就是状态栏绑定
同步等 init 造成的）。初始化交给后台 `InitGpuAsync`，完成后再刷新一次界面。

**② PTX 的 `.target`** 会在加载失败时按 `sm_86 → sm_75 → sm_70` 依次改写重试，
覆盖 Volta 及之后的绝大多数 NVIDIA 显卡。

## 混合显卡笔记本

零拷贝的硬前提是 **CUDA 设备和 D3D9 设备必须是同一块 GPU**。D3D9 的适配器列表
只包含「有输出」的适配器，独显休眠时不在列表里。程序会自动写 HKCU `UserGpuPreferences`
申请高性能 GPU，**下一次启动**通道自动建立。

如果 `gpu.log` 出现 `RegOpenKeyEx=5` 且令牌诊断显示 `完整性=S-1-16-4096`（低完整性），
说明 exe 被打了低强制标签（某些受管控的工作目录会整棵树继承），此时写不了 HKCU——
把程序拷到别处运行即可，`Publish.ps1` 出包时也会自动把标签拉回 Medium。
