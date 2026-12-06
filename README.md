# 何子洋 · Ziyang He

**端侧视觉部署 / 视觉推理工程实习生**<br>
南京农业大学农业工程硕博连读 · 2026.12–2027.06 可全职实习（6 个月），接受异地或远程<br>
✉️ [heziyang@stu.njau.edu.cn](mailto:heziyang@stu.njau.edu.cn)

![C++](https://img.shields.io/badge/C%2B%2B-334155?style=flat-square&logo=cplusplus&logoColor=white)
![Android NDK](https://img.shields.io/badge/Android%20NDK-334155?style=flat-square&logo=android&logoColor=white)
![ncnn](https://img.shields.io/badge/ncnn-334155?style=flat-square)
![ONNX Runtime](https://img.shields.io/badge/ONNX%20Runtime-334155?style=flat-square&logo=onnx&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-334155?style=flat-square&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-334155?style=flat-square&logo=opencv&logoColor=white)

<p align="center">
  <a href="./assets/yqm_demo.gif"><img src="./assets/yqm_demo.gif" width="22%" alt="YieldQuant-M 在 Android 真机上执行密集麦穗检测，可点开大图" /></a>
  <a href="./assets/stb_demo.gif"><img src="./assets/stb_demo.gif" width="72%" alt="STB-Diastudio 在 Windows 上执行离线表型分析、人工审核和单图重跑，可点开大图" /></a>
</p>

<p align="center"><a href="#yieldquant-m">Android · YieldQuant-M</a>　·　<a href="#stb-diastudio">桌面 · STB-Diastudio</a>　·　<a href="#wht-vit">WHT-ViT</a>　·　<a href="https://github.com/HZYO-0/edge-vision-inference-benchmarks">公开基准</a></p>

## YieldQuant-M

**Android 端侧麦穗密集检测 · 独立核心重构**

将旧版 TFLite 的 Java 逐像素处理迁移至 Android NDK，使用 C++、ncnn、opencv-mobile 和 CMake 完成四架构 ABI 构建。通过内存池复用、JNI 引用缓存和无 NMS 解码缩短推理外耗时，支持大视野密集图自适应分块。

| 实测 | 结果 |
| --- | --- |
| YOLOv10s 验证集 mAP@0.5 | **94.6%** |
| PyTorch / ORT / ncnn 对齐 | 框匹配 **99.78%**，计数偏差 **−0.45%** |
| 同源模型体积 | FP32 ONNX **28.94 MB** → ncnn FP16 权重 **14.47 MB**（**−50%**） |
| 640 单图真机 P50 | **163.6 → 48.3 ms**（1 → 8 线程） |
| 640 真机 4 线程 | 前后处理与 JNI **2.1 ms**，占 **2.7%** |
| 自适应分块演示 | 单图 **9 分块 / 293 ms** |
| 旧版 300² → 新版 800²（约 7× 像素） | 预处理 **2.7–5.1×**，模型资产 **−34.4%** |
| 旧 YOLOv5 → 新版解码 | 无 NMS 后处理约 **23–53×**（按表中显示精度） |
| 旧默认版 → 新版大图 Java 堆 PSS | **50.7 → 2.2 MiB**（**>95%** 降幅） |

**推理链路**：`Android Bitmap` → `JNI` → `C++ / opencv-mobile 预处理` → `ncnn FP16（内存池复用）` → `无 NMS DFL 解码` → `JNI 缓存回传`

新旧对照在同一台骁龙 8 至尊版手机上完成。新版 800 单帧总耗时高于两套旧链路。三张对照图缺少人工标注真值。

[实验 1 · Android 真机分段](https://github.com/HZYO-0/edge-vision-inference-benchmarks/tree/main/yqm-android-ncnn-benchmark) · [实验 2 · 跨框架数值对齐](https://github.com/HZYO-0/edge-vision-inference-benchmarks/tree/main/yqm-cross-framework-parity) · [实验 A · 同机新旧对照](https://github.com/HZYO-0/edge-vision-inference-benchmarks/tree/main/yqm-old-tflite-vs-new-ncnn)

## STB-Diastudio

**双任务病害视觉推理与离线分析软件 · 全链路独立开发 · 共同一作（署名第 1）**

基于 ConvNeXt V2-Tiny 联合完成病斑分割与孢子壳计数。将 QReader 检测模型改为 **47.4 MB ONNX**，配合 `pyzbar` 与主模型实现脱离 PyTorch 的离线运行。软件交付剑桥 NIAB 实验室，支持 Windows 与 macOS（Apple Silicon）独立安装。

| 实测 | 结果 |
| --- | --- |
| 模型效果 | 分割 **83.98% mIoU**，坏死 **90.84% IoU**，计数误差较最优单任务降 **28.8%** |
| 双任务联合 vs 双单任务串行 | 参数与体积 **−49.7%**，单块 **1.69–1.78×**（延迟降 **41%–44%**），整叶约 **1.50–1.70×** |
| ORT 多核调优 | i7-14700KF 默认 → 8 线程，单块 **2.39×** |
| ORT CUDA vs CPU 8 线程 | 单块 **25.1×**，整叶 **11.3×**（**0.23 s/叶**） |
| QR 头部保留 FP32 的 INT8 PTQ | **−56.5%** 体积，CPU 8 线程 **1.13×**，FP32 参考框匹配 **60/60** |
| 主模型 INT8 PTQ | CPU 8 线程 P50 增加 **19%–30%**，生产采用 FP32 |

**23,985 张原图**离线处理，**98.16%** 自动完成，产出 **127,078 条单叶记录**。工作台支持人工快速审核与单图重跑，闭环复核 **2,052 张**。紧凑归档由 **122.6 GiB** 降至 **11.25 GiB**（**>90%**）。

**离线闭环**：`实验原图` → `QReader ONNX + pyzbar（读码与 ROI 裁剪）` → `ONNX Runtime 双任务推理（病斑分割 + 孢子计数）` → `结构化记录` ⇄ `人工快速审核与单图重跑` → `紧凑归档`

[多后端与线程调优](https://github.com/HZYO-0/edge-vision-inference-benchmarks/tree/main/stb-ort-multi-ep) · [INT8 PTQ](https://github.com/HZYO-0/edge-vision-inference-benchmarks/tree/main/stb-ort-int8-ptq) · [实验 B · 双任务与双单任务串行](https://github.com/HZYO-0/edge-vision-inference-benchmarks/tree/main/stb-dual-vs-single-task)

## WHT-ViT

**田间双视角识别与多教师蒸馏 · 共同一作（署名第 1）· 剑桥大学–NIAB 联合课题**

双视角 DeiT-B 学生网络在训练期用 6 个冻结 ResNet-18 教师监督，推理期由单学生完成识别与多维形态预测。GPU 速度对照在同一台 RTX 4080 SUPER 上完成。

| 实测 | 结果 |
| --- | --- |
| 80 类细粒度识别 | **90.55% Top-1**（较 ViT-B **+10.5 个百分点**） |
| 多维形态回归 | 较教师模型归一化 RMSE 降 **59.9%** |
| GPU 单样本 P50 | **7.6 ms** |
| GPU vs 六教师串行 | **2.1×**（延迟降 **51.5%**） |
| GPU vs YOLO11n-seg + 六教师串行成本参考 | **5.2×**（延迟降 **80.7%**） |
| 手机 → DJI 无人机跨传感器 | 轻量微调后 **75.13% Top-1**（较 ViT-B **+14.8 个百分点**），**Pearson r 0.73–0.95** |

迁移结果来自 38 个品种、1,596 对验证样本。速度对照采用 38 类学生权重，与 80 类识别结果属于不同实验。CPU 8 线程下学生 P50 为 230.09 ms，六教师串行为 141.66 ms。

[实验 C · 单学生、六教师和分割加六教师](https://github.com/HZYO-0/edge-vision-inference-benchmarks/tree/main/wht-student-vs-teacher)
