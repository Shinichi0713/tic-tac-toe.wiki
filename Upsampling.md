PyTorchの`Upsampling`（正確には`torch.nn.Upsample`や`torch.nn.functional.interpolate`）は、**入力テンソル（画像や特徴マップなど）の空間的なサイズ（高さ・幅）を拡大（アップサンプリング）する処理**を行うレイヤです。

---

## 主な用途
- 画像生成（GAN、VAEなど）やセグメンテーション（U-Netなど）で、**小さくなった特徴マップを元のサイズに戻す**ときによく使われます。
- 畳み込み（Convolution）でダウンサンプリング（縮小）した特徴マップを、アップサンプリング（拡大）で元に戻す役割です。

---

## 代表的な使い方

### 1. レイヤとして使う場合

```python
import torch.nn as nn

upsample = nn.Upsample(scale_factor=2, mode='nearest')
# 入力テンソルのH,Wが2倍に拡大される
```

### 2. 関数として使う場合

```python
import torch.nn.functional as F

output = F.interpolate(input, scale_factor=2, mode='bilinear', align_corners=False)
```

---

## モード（補間方法）の種類

- `'nearest'`：最近傍補間（最も単純、計算が速い）
- `'linear'`：1次線形補間（1D入力用）
- `'bilinear'`：2次線形補間（2D入力用、画像でよく使う）
- `'bicubic'`：3次補間（よりなめらか）
- `'trilinear'`：3次元データ用

---

## まとめ

- **Upsamplingは「画像や特徴マップを拡大する」レイヤ（関数）**
- **畳み込みで縮小した特徴マップを元のサイズに戻すためによく使われる**
- **補間方法（nearest, bilinearなど）を選べる**

