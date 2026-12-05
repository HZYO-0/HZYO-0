# 你好，我是何子洋 (Ziyang He)

**南京农业大学（211）农业工程硕博连读（前沿交叉研究院 / 中科院分子植物卓越中心联培）**  
聚焦方向：**Android C++/JNI 端侧部署 · ncnn / ONNX Runtime 跨平台推理优化 · 离线视觉推理与数值评测**

> 📮 联系邮箱：`heziyang@stu.njau.edu.cn`  
> 🎯 求职意向：视觉推理与端侧部署相关日常实习（2026.12–2027.04 全职，接受异地/远程）

---

## 实机与桌面软件演示（Live Demos）

<table>
  <tr>
    <th align="center" width="32%">Android 端侧麦穗密集检测（YieldQuant-M）</th>
    <th align="center" width="68%">多任务病害推理与离线分析软件（STB-Diastudio）</th>
  </tr>
  <tr>
    <td align="center" valign="middle">
      <img src="./assets/yqm_demo.gif" width="230" alt="YieldQuant-M Android On-Device Demo" />
    </td>
    <td align="center" valign="middle">
      <img src="./assets/stb_demo.gif" width="560" alt="STB-Diastudio Desktop Inference & Review Demo" />
    </td>
  </tr>
  <tr>
    <td valign="top">
      <sub>真机（骁龙 8 至尊版）<b>ncnn FP16（14.47 MB）+ C++/JNI</b> 实跑：加载模型 → 选取 3159×3159 高密度田间大图 → 自适应分块推理（<b>124 穗 / 293 ms</b>）→ 缩放核验与本地记录归档。</sub>
    </td>
    <td valign="top">
      <sub>Windows 离线桌面端（<b>ONNX Runtime 多后端，脱离 PyTorch</b>）：二维码自动裁叶（YOLOv8s-seg + pyzbar）→ ConvNeXt V2-Tiny 双任务病斑分割与孢子计数热图 → 结构化结果表 → <b>异常人工复核与单图重跑闭环</b>。</sub>
    </td>
  </tr>
</table>

---

## 核心技术栈

- **原生与跨平台开发**：C++（Android NDK / JNI 桥接 / ncnn 内存池配置 / 原生前后处理）、Python、Java、CMake
- **推理框架与工程部署**：ncnn（Android `arm64-v8a` / FP16 权重存储）、ONNX Runtime（`ORT_ENABLE_ALL` 图优化 / CUDA · DirectML · CPU 多 EP 选型 / INT8 PTQ 敏感层分析）、`opencv-mobile`、PyInstaller（Windows / macOS `arm64`）、Codemagic CI
- **视觉建模与评测**：PyTorch、YOLOv10 / YOLOv8、ConvNeXt V2、DeiT-B 跨视角知识蒸馏、跨框架数值对齐与确定性回归

---

## 代表项目概览

> 说明：因相关英文论文处于在投阶段，原始科研训练与业务仓库保持 `private`；**可公开复现的跨平台推理基准、量化权衡脚本、C++ 桥接源码与实测报告**已完整整理在公开仓 👉 **[edge-vision-inference-benchmarks](https://github.com/HZYO-0/edge-vision-inference-benchmarks)**。

| 项目 | 定位与职责 | 核心工程与实测亮点 |
| :--- | :--- | :--- |
| **[edge-vision-inference-benchmarks](https://github.com/HZYO-0/edge-vision-inference-benchmarks)** | **公开基准与证据库**（持续更新） | 汇总 ONNX Runtime 多 EP 基准、INT8 PTQ 敏感层回退分析、以及 `PyTorch ↔ ONNX ↔ ncnn` 位级同源核查与 C++ 桥接代码 |
| **YieldQuant-M (YQM)** | Android 端侧麦穗检测部署（核心算法与部署） | 主检测路径迁移至 **ncnn + opencv-mobile 4.10**（四架构 ABI），配置 `UnlockedPoolAllocator` / `lightmode` 与 JNI 引用缓存；FP16 权重 `14.47 MB`（较同源 FP32 ONNX 减小 50.0%）；9 张田间高密度样图（897 穗）三端框匹配率 **99.78%**、均值 IoU **0.9995**、总计数偏差 **-0.45%** |
| **STB-Diastudio** | 多任务视觉推理与离线分析软件（全链路独立开发 · 共同一作第 1 · 剑桥 NIAB 联合课题） | ConvNeXt V2-Tiny 五类分割+密度回归（`121.2 MB` ONNX）+ YOLOv8s-seg 二维码检测（`47.4 MB` ONNX + `pyzbar`），**彻底脱离 PyTorch**；i7-14700KF（8T 调优）vs RTX 4080 SUPER 实测图块 P50 **625.2 / 24.9 ms（25.1×）**、整叶 P50 **2.61 s / 231.3 ms（11.3×）**；GPU 离线处理 **23,985 张原图 / 127,078 条单叶记录**，紧凑归档降容 **>90%** |
| **WHT-ViT** | 跨视角视觉建模与特征蒸馏（共同一作第 1 · 剑桥大学–NIAB CSC 联合课题） | DeiT-B 双视角学生网络 + 6 个冻结 ResNet-18 特征教师（推理期仅跑学生网络）；80 基因型分类 Top-1 **90.55%**（+10.5 pp），5 连续性状 CCC **0.929–0.996**，基因型平均归一化 RMSE 降 **59.9%** |

---

## 精选工程实测直达（[edge-vision-inference-benchmarks](https://github.com/HZYO-0/edge-vision-inference-benchmarks)）

1. **[STB ONNX Runtime 多执行后端基准](https://github.com/HZYO-0/edge-vision-inference-benchmarks/tree/main/stb-ort-multi-ep)**  
   在混合架构 `i7-14700KF (8P+12E)` 上定位超 8 线程性能倒挂（调优至 8T 较 ORT 默认提速 **2.39×**）；基于公允 8T 基线实测 RTX 4080 SUPER 加速 **25.1×（图块）/ 11.3×（整叶）** 并以 Amdahl 定律量化前后处理瓶颈。
2. **[STB ONNX Runtime INT8 PTQ 权衡与敏感层分析](https://github.com/HZYO-0/edge-vision-inference-benchmarks/tree/main/stb-ort-int8-ptq)**  
   解决 ONNX `opset 12 → 13` per-channel `DequantizeLinear(axis)` 规范问题；从图级标定出 YOLOv8 输出 `Concat`（`scale=2.539, zp=4`）导致置信度归零的数学根因，排除 `/model.22/` 后 Recall 从 **0% 恢复至 100%**（IoU `0.9965`、体积 `-56.5%`、CPU 8T `1.13×`）；同步验证 ConvNeXt V2 在无 AVX-512 VNNI 的桌面 x86 CPU 上 INT8 反慢 `19%–30%`，形成数据驱动的 FP32 留存决策。
3. **[YQM PyTorch ↔ ONNX ↔ ncnn 位级同源核查与跨框架对齐](https://github.com/HZYO-0/edge-vision-inference-benchmarks/tree/main/yqm-cross-framework-parity)**  
   通过 C++ ncnn 桥接与 85 层卷积（`7,200,480` 核元素 + `17,891` bias）逐位核验锁定生产权重血统，定位 Android PSA Attention 静态 `Reshape`（`800` vs `640`）尺寸失配，并完成 9 张高密度田间样图（897 穗）与 29 张带标注样本的双口径三端对齐。
4. **[YQM Android 真机 ncnn 分段基准（骁龙 8 至尊版）](https://github.com/HZYO-0/edge-vision-inference-benchmarks/tree/main/yqm-android-ncnn-benchmark)**  
   在 realme GT 7 Pro（`SM8750`, `arm64-v8a`）上完成全部内存预解码真机实测：冷加载 `21 ms`，640 单图 `1T→4T→8T` P50 为 **`163.6 → 76.2 → 48.3 ms`（3.39×）**，前后处理+JNI 合计仅占 **`2.1 ms`（2.7%）**，活进程 Total PSS **`226.3 MiB`**，并实锤了 800 静态 `.param` 强跑 640 的不崩溃静默退化（IoU 跌至 `0.9008`）。
