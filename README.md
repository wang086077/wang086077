<div align="center">

# nana

**xiangqi NNUE · algorithms · build & verify**

![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)
![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=for-the-badge&logo=webassembly&logoColor=white)

</div>

---

## 🚀 Featured Projects

### ♟️ [xiangqi-nnue](https://github.com/wang086077/xiangqi-nnue)

中国象棋 NNUE 引擎 — C++ 搜索 + HalfKAv2 NNUE，自博弈生成 **1500 万局面**训练。

> 🏆 冠军 **v43**：vs v42 **+164.8 Elo** · vs v39 **+140.4 Elo**（120 局/场，裁判复核）

[![Play Online](https://img.shields.io/badge/🎮_Play_Online-v43-b91c1c?style=for-the-badge)](https://wang086077.github.io/xiangqi-nnue/)
[![Release](https://img.shields.io/github/v/release/wang086077/xiangqi-nnue?style=for-the-badge&color=b91c1c)](https://github.com/wang086077/xiangqi-nnue/releases)

### 🎬 [videopack](https://github.com/wang086077/videopack)

VidVault — 把任意文件无损嵌入视频容器再完整提取，AES-256-GCM 加密，纯本地零上传。

> 🔐 MP4 `uuid` 盒 · SHA-256 校验 · 单文件 HTML

[![Try Online](https://img.shields.io/badge/🎬_Try_Online-VidVault-4f46e5?style=for-the-badge)](https://wang086077.github.io/videopack/)

## 🛠️ Tech Stack

<div align="center">

`Bitboards` · `PVS / TT` · `NNUE` · `AVX2` · `Quantized Inference` · `Self-Play Data` · `Kaggle GPU`

</div>

## 📐 Principles

- **先测量，再结论** — 每代引擎打 120 局公平赛 + 独立裁判复核才算数
- **速度和精度一起算账** — 50ms 快棋下，慢 23% 的评估再准也输
