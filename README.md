# Food-101 Classification with Transfer Learning

ResNet18 transfer learning ile Food-101 yemek görüntüleri sınıflandırma.
## 📊 Sonuçlar

| Metric | Value |
|--------|-------|
| Dataset | Food-101 (101 sınıf) |
| Model | ResNet18 (pretrained) |
| Test Accuracy | 74.8% |
| Epochs | 20 |

## 🔧 Kullanılan Teknikler

- **Transfer Learning:** ImageNet pretrained weights
- **Layer Freezing:** Sadece layer4 + fc katmanları eğitildi
- **Mixed Precision:** AMP (Automatic Mixed Precision)
- **Label Smoothing:** 0.1
- **LR Scheduler:** CosineAnnealingLR
- **Memory Format:** channels_last

## 📝 Data Augmentation

- Resize(256) → RandomCrop(224)
- RandomHorizontalFlip
- ColorJitter
- TrivialAugmentWide

## 🛠️ Gereksinimler

torch torchvision tqdm scikit-learn matplotlib seaborn

## 🚀 Kullanım

Jupyter Notebook'u açıp hücreleri sırayla çalıştırın.

## 👤 Yazar

Emir - 2026