
# Semantic Segmentation LandCover.ai Menggunakan ResUNet

## 1. Deskripsi Proyek
Proyek ini merupakan implementasi semantic segmentation pada citra
aerial menggunakan dataset LandCover.ai dan arsitektur ResUNet.

Tujuan penelitian adalah mengidentifikasi dan mengklasifikasikan
tutupan lahan ke dalam lima kelas.

## 2. Dataset
Dataset: LandCover.ai

Jumlah data:
- Train: 7.470 patch
- Validation: 1.602 patch
- Test: 1.602 patch

Ukuran citra: 512 x 512 piksel.

## 3. Kelas Segmentasi
| Label | Kelas |
|---|---|
| 0 | Background |
| 1 | Building |
| 2 | Woodland |
| 3 | Water |
| 4 | Road |

## 4. Metode
Model yang digunakan adalah ResUNet dengan kombinasi
Residual Network dan U-Net.

Konfigurasi:
- Input: RGB (512 x 512)
- Output: 5 kelas
- Optimizer: AdamW
- Batch size: 4
- Loss Function: Weighted Cross Entropy + Dice Loss

## 5. Eksperimen
Experiment 1:
- Epoch: 5
- Learning Rate: 0.0001
- Weight Decay: 0.0001

Experiment 2:
- Epoch tambahan: 5
- Total epoch: 10
- Learning Rate: 0.00005
- Weight Decay: 0.0001

## 6. Hasil Evaluasi

### Perbandingan Eksperimen

| Metrik | Experiment 1 | Experiment 2 |
|---|---:|---:|
| Mean IoU | 62.75% | 70.84% |
| Mean Dice | 75.92% | 81.79% |
| Pixel Accuracy | 87.69% | 91.40% |

### IoU Per Kelas Experiment 2

| Kelas | IoU |
|---|---:|
| Background | 86.53% |
| Building | 56.56% |
| Woodland | 85.16% |
| Water | 79.78% |
| Road | 46.16% |

## 7. Kesimpulan
Berdasarkan hasil pengujian, Experiment 2 menghasilkan performa
lebih baik dibandingkan Experiment 1.

Mean IoU meningkat dari 62.75% menjadi 70.84%.
Kelas dengan performa terbaik adalah Background, sedangkan
kelas dengan performa terendah adalah Road.

## 8. Teknologi
- Python
- PyTorch
- Google Colab
- NumPy
- Matplotlib
- Seaborn
- Albumentations
- Scikit-learn
