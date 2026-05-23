# 🎥 Video Compression Algorithm: IPP Structure

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE.md)
[![Video Compression](https://img.shields.io/badge/Domain-Video%20Compression-orange.svg)]()

A modular and optimized video codec implementation based on the **IPP structure** (Intra, Predicted, Predicted...). This project leverages **Motion Estimation/Compensation**, **2D Discrete Cosine Transform (DCT)**, and **Rate-Distortion Optimization (RDO)** to achieve efficient video coding.

---

## 🚀 Key Features

*   **Temporal Redundancy Removal**: Efficient motion estimation with **Three-Step Search (TSS)** and full search options.
*   **Spatial Redundancy Removal**: High-performance **2D-DCT** and quantization.
*   **Smart GOP Management**: Configurable Group of Pictures (GOP) size for flexible IPP patterns.
*   **Rate-Distortion Optimization (RDO)**: Intelligent block-level mode decision (Intra vs. Inter) using Lagrangian optimization.
*   **Multithreaded Processing**: Optimized ME/MC operations for faster encoding.
*   **Modular Architecture**: Easily swap color transforms, spatial transforms, or entropy codecs.

---

## 🛠 Project Structure

```text
.
├── notebooks/
│   └── IPP_implementation.ipynb    # Comprehensive analysis & evaluation (Cleared Outputs)
├── src/
│   ├── IPP.py                      # Core IPP temporal filtering logic
│   ├── main.py                     # Application entry point
│   ├── parser.py                   # Argument parsing framework
│   ├── 2D-DCT.py                   # Spatial transform implementation
│   ├── YCoCg.py                    # Default color transform
│   ├── deadzone.py                 # Quantization logic
│   └── entropy_image_coding.py      # Base for entropy codecs
├── requirements.txt                # Project dependencies
└── README.md                       # You are here!
```

---

## 📦 Installation

Ensure you have Python 3.8+ installed. Then, install the required dependencies:

```bash
pip install -r requirements.txt
```

> [!NOTE]
> Some dependencies are hosted on GitHub. Ensure you have `git` available in your environment.

---

## 🖥 Usage

### Encoding a video
```bash
python src/IPP.py encode --input path/to/video.mp4 --output encoded_video -G 10 -M 16 -S 8
```

### Decoding a video
```bash
python src/IPP.py decode --input encoded_video --output decoded_video.mp4
```

---

## 📊 Evaluation Results

The provided Jupyter notebook [`IPP_implementation.ipynb`](notebooks/IPP_implementation.ipynb) contains detailed analysis including:
- **PSNR vs. Bitrate** curves.
- **SSIM** measurements.
- Comparison between different **QSS** (Quantization Step Sizes).
- Impact of **RDO lambda** on compression efficiency.

---

## 👥 Authors

*   **HAMZA EL QADIRI**
*   **YOUSSEF ZERBOUH**

---

*This project was developed as part of a Video Compression Algorithm course/research.*
