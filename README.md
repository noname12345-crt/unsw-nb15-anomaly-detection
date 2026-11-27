# UNSW-NB15 Ağ Anomali Tespiti

**Proje:** Makine Öğrenmesi Algoritmalarıyla Ağ Trafiğindeki Anormal Davranışların Tespit Edilmesi ve Performanslarının Karşılaştırılması  
**Öğrenci:** Büşra Sert (252195534)

Bu depo UNSW-NB15 resmî eğitim/test CSV dosyalarıyla normal (0) ve saldırı (1) ikili sınıflandırması için hazırlanmıştır. Lojistik regresyon, karar ağacı ve Random Forest modelleri karşılaştırılır.

## Veri
- [UNSW resmî kaynak](https://research.unsw.edu.au/projects/unsw-nb15-dataset)
- [Hugging Face alternatif kaynak](https://huggingface.co/datasets/lacg030175/UNSW-NB15)

Resmî `UNSW_NB15_training-set.csv` ve `UNSW_NB15_testing-set.csv` dosyalarını `data/` klasörüne koyun. Büyük veri dosyaları GitHub'a yüklenmez.

## Kurulum ve çalıştırma

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
pip install -r requirements.txt
python src/week2_data_profile.py
python src/train_and_evaluate.py --models logistic tree
python src/train_and_evaluate.py --models logistic tree forest
```

Çıktılar `outputs/` klasörüne yazılır: sınıf dağılımı, değişken sözlüğü, eksik değer sayıları, sınıflandırma metrikleri ve karışıklık matrisi görselleri. **Model sonuçları kod çalıştırılmadan oluşturulmuş veya raporlanmış değildir.**

## Haftalara göre
- 1. hafta: Literatür, kapsam ve veri bağlantıları (README)
- 2. hafta: `src/week2_data_profile.py` → veri sözlüğü ve dağılım tabloları
- 3. hafta: `src/preprocessing.py` → sızıntısız kodlama ve ölçekleme
- 4. hafta: `src/train_and_evaluate.py --models logistic tree` → iki çalışan model
- 5. hafta: `outputs/metrics.csv` ve `outputs/confusion_*.png` → gerçek test metrikleri

**Önemli:** `label` hedef değişkendir; `id` ve `attack_cat` girdiye alınmaz. Resmî test kümesi eğitime/parametre seçimine dahil edilmez. Eğitim veri örneklemesi isteğe bağlıdır.
