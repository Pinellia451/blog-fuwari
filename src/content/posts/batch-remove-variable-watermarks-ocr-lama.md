---
title: 批量消除不固定位置与大小的图片水印：RapidOCR 定位 + 精抠 + LaMa 局部修复实操
published: 2026-12-23
description: 针对大批量高分辨率图片中水印位置和字号不固定的场景，拆解「RapidOCR 文字定位与规则过滤 → ROI 内 LAB 白顶帽笔画精抠 → LaMa 局部上下文修复」三段式管线，并总结 LaMa / MAT / MI-GAN / PowerPaint 实测对比与 4K–8K GPU 批处理排坑经验。
tags: [python, ocr, lama, inpainting, opencv, tooling]
category: 环境与系统
draft: false
aigc: Gemini 4 Neon
---

批量去图片水印听起来是个老话题，但真正动手处理几百上千张来源混杂的图片时，网上的常见脚本往往第一轮就翻车：

- 有的图是横屏 `8192×5464`，有的图是竖屏 `1334×2000`，水印字号跟着分辨率飘；
- 有的水印贴在右下角，有的跑到左下角或底部居中，甚至同一批图里混着不同站点的网址文字；
- 直接写死坐标裁剪会毁掉构图，写死右下角固定矩形 Mask 又经常漏框，或者把旁边的正常背景纹理一块糊掉。

折腾了一圈从传统数学反推到多个开源 Inpainting 模型（`OpenCV Telea`、`LaMa`、`MAT`、`MI-GAN`、`PowerPaint v2`）的横向实测后，我最终收敛出一条最稳、也最适合高分辨率大图批跑的三段式管线：

**`RapidOCR` 定位 + 规则过滤 → ROI 内笔画级精抠 → `LaMa` 局部上下文修复**。

这篇文章把这套方案为什么能打、每一步的核心代码与参数，以及在 4K–8K 大图和 GPU 批处理里踩过的坑完整整理出来。

---

## 1. 为什么固定坐标裁剪和固定 Mask 会失效？

在确定三段式架构前，我先试过三种最直观的传统思路，它们在“位置与大小不固定”的批量场景里各有硬伤：

1. **批量裁边**：假设水印只占底部 3% 高度，直接一刀切。听起来省事，但只要图片构图稍紧凑，主体边缘就会被误切，而且所有图片的原始宽高比都会被破坏。
2. **多图反推 Alpha 通道 + 逆混合**：半透明白色水印满足 $I = (1 - \alpha) \cdot B + \alpha \cdot 255$，理论上用几十张图拟合出精确的 $\alpha(x, y)$ 就能数学无损还原底图 $B$。但它有一个死前提——**水印的像素尺寸和偏移坐标必须逐像素对齐**。一旦图库里分辨率不统一、水印发生缩放或位移，这套方法立刻失效；退回到单图估计时，又很容易误伤背景里的亮色高光并留下淡黄色残影。
3. **固定比例 ROI + 全局阈值 Mask**：比如写死截取右下角 `32% × 6.5%` 区域找亮像素。如果水印位置固定在右下角确实能跑通，但只要水印换个角落、或者右下角刚好有和字体一样细的亮色反光，要么直接漏检，要么把正常背景高光一起抹平。

核心矛盾其实很清晰：**“找水印在哪”**和**“把水印擦干净”**必须解耦。先把定位做准，再把修复范围压到最小，后面不管接什么修复模型，效果和稳定性都会直接上一个台阶。

---

## 2. 三段式管线拆解

整个处理流程分三步走，核心原则只有一条：**能不动原图像素就绝不动，只对水印笔画内部做局部重绘。**

```text
原始图片 (任意分辨率 / 4K–8K)
   │
   ▼  [阶段 1] RapidOCR (PP-OCRv4) 检测 + 规则过滤
精确文本框 BBox (映射回原图坐标，过滤正常场景文字)
   │
   ▼  [阶段 2] LAB 亮度通道白顶帽 (Top-Hat) + 连通域过滤 + 膨胀
笔画级精细 Mask (只覆盖字体笔画与 JPEG 压缩边缘，不盖整块矩形)
   │
   ▼  [阶段 3] 带上下文 Padding 裁块 → LaMa 局部推理 → 高斯羽化贴回
干净图片 (99%+ 原图区域保持逐像素无损)
```

### 阶段一：`RapidOCR` 定位 + 规则过滤

对于网址、ID、版权声明这类文字水印，**轻量 OCR（`RapidOCR` / `PaddleOCR PP-OCRv4`）** 比多尺度模板匹配通用得多：

- **不挑位置和大小**：底层文字检测网络（DBNet）不管水印在四角、底边居中、倾斜还是随分辨率缩放，都能直接吐出紧贴文字的多边形框；
- **不误杀正片内容**：顺手拿到文字识别结果（`rec`），配合正则（如匹配域名 `.com/.net/.org`）、黑名单关键词，或者叠加边缘带位置约束，就能精准避开画面里的路牌、海报、衣服印花和对话框文字；
- **推理极快**：基于 ONNX Runtime，在普通独显上单张图的检测耗时只有 **20–50 ms**。

> [!TIP]
> **4K–8K 超大图防漏检技巧**：不要直接把 8K 原图塞给 OCR（既慢又爆显存），也不要无脑把整张图缩到 `640px`（极细的半透明水印缩完直接消失）。工程上比较稳的做法是：先把长边缩放到约 `1600px` 跑一次全局检测，把框坐标按比例映射回原图；如果你的水印特别细小且只出现在画幅四周，改成直接裁剪四条边缘带（例如上下左右各 `12%`）送检，召回率会更高。

如果图库里除了文字水印，还混着**纯图形 Logo 或二维码**，OCR 覆盖不到，可以在这一步按需补充两类检测器：
- **开箱即用**：加一路 **Florence-2** 或 **Grounding DINO**，用 `"watermark"` / `"logo"` 等提示词出框，与 OCR 结果取并集；
- **大批量固定样式天花板**：把已知的几种水印随机缩放、随机透明度贴到无水印底图上自动合成几百张标注数据，用消费级显卡 5–10 分钟就能微调出一个专属 `YOLO11n`，单张 `< 5 ms` 且几乎零误杀。

---

### 阶段二：ROI 内笔画级精抠（为什么不能直接拿 OCR 框当 Mask？）

拿到 OCR 框后，很多脚本会直接把整个矩形涂白丢给修复模型。这样做在复杂背景上非常吃亏——字与字之间的空隙、字母内部原本干净的纹理全被强行重绘，面积越大，模型“脑补失真”的概率就越高。

更好的做法是在 OCR 框（略向外扩几像素作为 ROI）内部，**把真正的文字笔画抠出来做精细 Mask**。针对最常见的浅色/半透明白色水印，用 **LAB 色彩空间 L 通道 + 形态学白顶帽（Top-Hat）** 效果非常稳：

1. 将 ROI 转到 `LAB` 空间，只取亮度通道 `L`（比直接转灰度图对彩色背景抗干扰更强）；
2. 用椭圆结构元做白顶帽 `cv2.MORPH_TOPHAT`：它本质上是 `原图 - 开运算结果`，能精准把比局部背景更亮的细笔画提出来，同时滤掉大面积亮色背景；
3. 二值化（默认 `threshold=20`）后做 8 连通域分析，剔除极小噪点（`< min_area`）和超大误检块（`> 25%` ROI 面积）；
4. 最后做适度膨胀（`dilate_px`），把半透明字体边缘和 JPEG 压缩产生的振铃伪影一并包进 Mask。

> [!NOTE]
> 如果是**深色/黑色水印**，把白顶帽（`cv2.MORPH_TOPHAT`）换成黑帽（`cv2.MORPH_BLACKHAT`）即可；如果水印既有亮字又有暗色描边，把顶帽与黑帽的结果取并集再膨胀。

最容易忽略的一点是**分辨率自适应**。在 `1334×2000` 图上好用的 `tophat_ksize=9`、`dilate_px=3`，直接套到 `7496×4999` 的大图上会明显偏小，导致笔画中心抠漏。按 ROI 高度计算缩放因子 `scale = max(1.0, roi_h / 130.0)`，同步缩放顶帽核尺寸、最小连通域面积和膨胀半径，同一套参数就能通吃 1080p 到 8K。

---

### 阶段三：`LaMa` 局部上下文修复（以及为什么它赢了其他模型）

拿到笔画级 Mask 后，不要把整张 4K/8K 图送进 Inpainting 模型，而是以 OCR 框为中心向外扩充一圈上下文（`context_pad`，按分辨率缩放到 `64–256px`）裁出局部小图块，只对这一小块跑 **LaMa（Large Mask Inpainting）**，最后对 Mask 边缘做极轻微的高斯羽化再贴回原图。

这样一来，**原图 99% 以上的区域根本没有经过模型，保持逐像素无损**。

在最终定型 `LaMa` 之前，我用 15 张 4K–8K 实拍样张横向跑过一轮完整对比，涵盖了 5 个常见方案，实测结论非常反直觉——**参数更大、听起来更高级的模型，在细文字去水印场景里未必打得过 `LaMa`**：

| 模型 / 方案 | 架构类型 | 单张局部推理耗时 (RTX 3060) | 4K–8K 细文字水印实测表现 |
|---|---|---|---|
| **LaMa (`big-lama.pt`)** | 全卷积 (FFC) | **~0.1–0.3 s** | **综合最稳**：支持原分辨率局部块直出，不吃 $O(N^2)$ 显存，细笔画擦除彻底，接缝和纹理连续性好 |
| **MAT** | Transformer | ~0.2–0.4 s | 高分辨率块会触发 $O(N^2)$ 注意力内存暴涨（16 GB 统一内存直接 OOM）；被迫缩到 `512px` 后细笔画丢失导致残影，需配合分块平铺 |
| **MI-GAN** | 轻量 GAN | ~0.1–0.2 s | 同样受限于固定输入尺寸，大图下采样后边缘容易留痕迹，复杂纹理还原度弱于 LaMa |
| **PowerPaint v2** | 扩散模型 (SD 1.5) | ~2–4 s (20–25 步) | 直接喂细笔画 Mask 会把字“标灰”留残影，必须把 Mask 闭运算填成实心条块才能擦干净；速度慢一个量级 |
| **OpenCV Telea** | 传统 PDE | < 0.05 s (CPU) | 零模型极快，但遇到高频纹理或硬边缘会有明显涂抹模糊感 |

这里有两个很值得记下来的踩坑根因：

- **为什么扩散模型（PowerPaint）会把细文字“直接标灰”？**
  SD 1.5 类潜空间扩散模型在 VAE 编码阶段会把输入图和 Mask **再缩小 8 倍**。如果原图里 1–3 像素宽的细笔画 Mask 直接送进去，在潜空间里连 1 个网格都占不满，模型根本没法把它彻底清空重画，解码后就会混成一排灰色的字形残影。扩散模型去水印必须把整行字连成**实心粗条块 Mask**，不能用细笔画 Mask。
- **为什么 `MAT` / `MI-GAN` 缩图后容易留残余，唯独 `LaMa` 很干净？**
  为了防止 Transformer 注意力在 `1696×694` 这类大图块上把内存打爆，把图块和 Mask 下采样到 `512px` 时，如果 Mask 用最近邻缩放（`INTER_NEAREST`），原本就很细的笔画边缘会直接丢像素；模型以为漏掉的亮边是正常背景，放大贴回原图就留下了一圈淡淡的鬼影。而 `LaMa` 是全卷积结构，**不需要强行压到 `512px`**，直接吃原分辨率局部图块，既不爆显存又保留了完整的笔画边界。

---

## 3. 核心代码实现：端到端可运行管线

### 环境与依赖准备（避坑版本约束）

推荐使用 `micromamba` 在项目目录下建独立环境：

```bash
micromamba create -p ./.venv python=3.11 -y
micromamba run -p ./.venv pip install \
  "torch==2.5.1" "torchvision==0.20.1" \
  opencv-python pillow numpy \
  simple-lama-inpainting rapidocr-onnxruntime
```

> [!WARNING]
> **PyTorch 版本坑**：`simple-lama-inpainting` 底层通过 `torch.jit.load` 加载 TorchScript 权重 `big-lama.pt`（约 196 MB）。如果直接装太新的 PyTorch 导致 `torch.jit.load` 行为变更或接口移除，会直接报错；锁定 `torch==2.5.1`（或 `<2.6`）最稳妥。如果是 NVIDIA GPU 环境，按对应 CUDA 版本从 PyTorch 官方 wheel 源安装带 `+cu121` / `+cu124` 的包即可。

### 三段式完整模块 (`pipeline.py`)

下面把三个阶段封装成一个可直接复用的类，支持任意位置、任意缩放的文字水印检测与局部修复，并在上下文退出时自动释放显存：

```python
from __future__ import annotations

import gc
import re
from pathlib import Path
from typing import Iterable, List, Tuple

import cv2
import numpy as np
import torch
from PIL import Image, ImageOps
from rapidocr_onnxruntime import RapidOCR
from simple_lama_inpainting import SimpleLama


# 默认匹配常见网址/域名类水印，可按需替换成自定义关键词或正则
DEFAULT_WATERMARK_PATTERNS = [
    re.compile(r"[a-z0-9\-]+\.(com|net|org|cc|cn|tv|me|io)", re.IGNORECASE),
    re.compile(r"(watermark|example\.com|demo-site)", re.IGNORECASE),
]


def load_image_rgb(path: str | Path) -> np.ndarray:
    """读取图片并自动校正 EXIF 方向，返回 RGB uint8 数组。"""
    with Image.open(path) as img:
        img = ImageOps.exif_transpose(img).convert("RGB")
        return np.asarray(img, dtype=np.uint8)


def save_image_rgb(path: str | Path, rgb: np.ndarray, quality: int = 95) -> None:
    out = Path(path)
    out.parent.mkdir(parents=True, exist_ok=True)
    img = Image.fromarray(rgb, mode="RGB")
    if out.suffix.lower() in {".jpg", ".jpeg"}:
        img.save(out, quality=quality, subsampling=0)
    else:
        img.save(out)


def roi_scale_factor(roi_h: int, ref_roi_h: float = 130.0) -> float:
    return max(1.0, roi_h / ref_roi_h)


def extract_stroke_mask(
    roi_rgb: np.ndarray,
    threshold: int = 20,
    dilate_px: int = 3,
    dark_watermark: bool = False,
) -> np.ndarray:
    """阶段 2：在 OCR 框内通过 LAB 亮度通道 Top-Hat/Black-Hat 提取精确笔画 Mask。"""
    roi_h, roi_w = roi_rgb.shape[:2]
    scale = roi_scale_factor(roi_h)
    l_chan = cv2.cvtColor(roi_rgb, cv2.COLOR_RGB2LAB)[:, :, 0]

    k = min(31, max(9, int(round(9 * scale)) | 1))
    kernel = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (k, k))
    morph_op = cv2.MORPH_BLACKHAT if dark_watermark else cv2.MORPH_TOPHAT
    enhanced = cv2.morphologyEx(l_chan, morph_op, kernel)

    _, binary = cv2.threshold(enhanced, threshold, 255, cv2.THRESH_BINARY)

    # 连通域面积过滤：去噪点、防超大背景高光误入
    num_labels, labels, stats, _ = cv2.connectedComponentsWithStats(binary, connectivity=8)
    filtered = np.zeros_like(binary)
    roi_area = roi_h * roi_w
    min_area = max(4, int(round(4 * scale * scale)))

    for idx in range(1, num_labels):
        area = int(stats[idx, cv2.CC_STAT_AREA])
        if min_area <= area <= 0.25 * roi_area:
            filtered[labels == idx] = 255

    # 适度膨胀以包住抗锯齿边缘与 JPEG 压缩振铃
    eff_dilate = int(round(dilate_px * scale)) if dilate_px > 0 else 0
    if eff_dilate > 0 and np.any(filtered):
        dk = 2 * eff_dilate + 1
        d_kernel = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (dk, dk))
        filtered = cv2.dilate(filtered, d_kernel)

    return filtered


class VariableWatermarkRemover:
    def __init__(
        self,
        device: str = "auto",
        patterns: Iterable[re.Pattern] = DEFAULT_WATERMARK_PATTERNS,
        ocr_max_side: int = 1600,
        edge_only: bool = True,
        edge_margin: float = 0.18,
        threshold: int = 20,
        dilate_px: int = 3,
        context_pad: int = 64,
    ) -> None:
        self.patterns = list(patterns)
        self.ocr_max_side = ocr_max_side
        self.edge_only = edge_only
        self.edge_margin = edge_margin
        self.threshold = threshold
        self.dilate_px = dilate_px
        self.context_pad = context_pad

        self.ocr = RapidOCR()
        self.device = self._resolve_device(device)
        self.lama = SimpleLama(device=self.device)

    @staticmethod
    def _resolve_device(requested: str) -> torch.device:
        if requested != "auto":
            return torch.device(requested)
        if torch.cuda.is_available():
            return torch.device("cuda")
        # Apple Silicon MPS 上 SimpleLama 存在算子兼容问题，自动回退到 CPU 更稳
        return torch.device("cpu")

    def __enter__(self) -> "VariableWatermarkRemover":
        return self

    def __exit__(self, exc_type, exc_val, exc_tb) -> None:
        self.release()

    def release(self) -> None:
        self.lama = None
        gc.collect()
        if torch.cuda.is_available():
            torch.cuda.empty_cache()

    def _is_in_edge_band(self, box: Tuple[int, int, int, int], w: int, h: int) -> bool:
        x1, y1, x2, y2 = box
        cx, cy = (x1 + x2) / 2.0, (y1 + y2) / 2.0
        return (
            cx <= w * self.edge_margin
            or cx >= w * (1.0 - self.edge_margin)
            or cy <= h * self.edge_margin
            or cy >= h * (1.0 - self.edge_margin)
        )

    def detect_watermark_boxes(self, rgb: np.ndarray) -> List[Tuple[int, int, int, int]]:
        """阶段 1：缩放后跑 RapidOCR，按正则与边缘带过滤并映射回原图坐标。"""
        h, w = rgb.shape[:2]
        long_side = max(h, w)
        scale = min(1.0, self.ocr_max_side / long_side)

        if scale < 1.0:
            small = cv2.resize(rgb, (int(w * scale), int(h * scale)), interpolation=cv2.INTER_AREA)
        else:
            small = rgb

        # RapidOCR 接受 BGR 输入
        result, _ = self.ocr(cv2.cvtColor(small, cv2.COLOR_RGB2BGR))
        if not result:
            return []

        boxes: List[Tuple[int, int, int, int]] = []
        for poly, text, score in result:
            if score < 0.45 or not text:
                continue
            if not any(p.search(text) for p in self.patterns):
                continue

            xs = [pt[0] / scale for pt in poly]
            ys = [pt[1] / scale for pt in poly]
            pad = max(6, int(round((max(ys) - min(ys)) * 0.25)))
            box = (
                max(0, int(np.floor(min(xs))) - pad),
                max(0, int(np.floor(min(ys))) - pad),
                min(w, int(np.ceil(max(xs))) + pad),
                min(h, int(np.ceil(max(ys))) + pad),
            )
            if self.edge_only and not self._is_in_edge_band(box, w, h):
                continue
            boxes.append(box)

        return boxes

    def remove_array(self, rgb: np.ndarray) -> np.ndarray:
        """对单张 RGB 图像执行完整三段式去水印。"""
        boxes = self.detect_watermark_boxes(rgb)
        if not boxes:
            return rgb.copy()

        h, w = rgb.shape[:2]
        result = rgb.copy()

        for x1, y1, x2, y2 in boxes:
            roi = result[y1:y2, x1:x2]
            roi_mask = extract_stroke_mask(roi, threshold=self.threshold, dilate_px=self.dilate_px)
            if not np.any(roi_mask):
                continue

            scale = roi_scale_factor(y2 - y1)
            eff_pad = min(256, int(round(self.context_pad * scale)))
            px1, py1 = max(0, x1 - eff_pad), max(0, y1 - eff_pad)
            px2, py2 = min(w, x2 + eff_pad), min(h, y2 + eff_pad)

            patch_rgb = result[py1:py2, px1:px2]
            patch_mask = np.zeros(patch_rgb.shape[:2], dtype=np.uint8)
            patch_mask[y1 - py1 : y2 - py1, x1 - px1 : x2 - px1] = roi_mask

            out_pil = self.lama(
                Image.fromarray(patch_rgb, mode="RGB"),
                Image.fromarray(patch_mask, mode="L"),
            )
            out_patch = np.asarray(out_pil.convert("RGB"), dtype=np.uint8)
            out_patch = out_patch[: patch_rgb.shape[0], : patch_rgb.shape[1]]

            # 仅在笔画 Mask 及其微弱羽化边缘内混合，外部像素 100% 保留原图
            feather_k = min(7, max(3, int(round(3 * scale)) | 1))
            feather = cv2.GaussianBlur(patch_mask.astype(np.float32) / 255.0, (feather_k, feather_k), 0)
            feather = np.maximum(feather, (patch_mask > 0).astype(np.float32))[:, :, None]

            blended = np.clip(
                out_patch.astype(np.float32) * feather + patch_rgb.astype(np.float32) * (1.0 - feather),
                0,
                255,
            ).astype(np.uint8)
            result[py1:py2, px1:px2] = blended

        return result
```

批量调用非常简单：

```python
from pathlib import Path
from pipeline import VariableWatermarkRemover, load_image_rgb, save_image_rgb

input_dir = Path("./input_images")
output_dir = Path("./output_images")

with VariableWatermarkRemover(device="auto") as remover:
    for img_path in sorted(input_dir.rglob("*.jpg")):
        out_path = output_dir / img_path.relative_to(input_dir)
        if out_path.exists():
            continue  # 支持断点续跑
        rgb = load_image_rgb(img_path)
        cleaned = remover.remove_array(rgb)
        save_image_rgb(out_path, cleaned, quality=95)
```

---

## 4. GPU 与 4K–8K 大图批处理实战建议

把这套脚本从几张样张拉到几千张 4K–8K 图片批跑时，有几个工程细节直接决定效率和稳定性：

1. **有 NVIDIA 独显就尽量上 CUDA，差距在 15–40 倍**
   实测对比 Apple M4（16 GB 统一内存）和一台配备 RTX 3060 12 GB 的台式机：
   - `LaMa` 在 Apple MPS 上会因部分算子不支持而回退到 CPU，处理一张 4K–8K 图的局部块约 **3–5 秒**；
   - 切到 RTX 3060 CUDA 后，单张 `LaMa` 局部推理只要 **0.1–0.3 秒**，加上 `RapidOCR` 的 **20–50 ms**，每秒可以稳跑 3–5 张大图。
2. **极淡半透明水印的 OCR 召回兜底**
   如果遇到背景极亮、水印对比度很低导致 OCR 漏检的情况，可以把 `edge_only=True` 的四条边缘带在送入 `RapidOCR` 之前，先做一次轻微的 **CLAHE 局部对比度增强**或高通锐化——只用来“找框”，真正进 `LaMa` 修复的依然是未增强的原始像素。
3. **保留 EXIF 方向并避免反复压缩劣化**
   手机或相机直出的图常带 EXIF 旋转标记，直接用 OpenCV `cv2.imread` 读图容易把竖图读横导致边缘带判断错位；统一用 `Pillow` 的 `ImageOps.exif_transpose()` 读图最省心。保存 JPEG 时显式传 `quality=95, subsampling=0` 可以尽量避免二次压缩掉画质；对画质极其敏感的图直接输出 PNG。
4. **先抽样拼局部放大对比图，再全量开跑**
   批跑几千张图之前，强烈建议先抽 10–15 张涵盖**深色背景、亮色高光、复杂高频纹理、不同分辨率**的样本，把原图 ROI、提取出的笔画 Mask、修复后 ROI 横向拼成一张 `comparison_grid.png` 肉眼过一遍。只要发现残影，优先检查 Mask 是否漏掉笔画边缘（调低 `threshold` 或加 1–2 px `dilate_px`），这比盲目换更大的扩散模型见效快得多。
