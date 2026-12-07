# Denetim Verisiyle Riskli Firma Tespiti — ML Dönem Projesi

Makine Öğrenmesi dersi 2026–2027 Güz dönemi grup projesi.
Üç sınıflandırma algoritmasının (KNN, SVM, Karar Ağacı) aynı veri üzerinde karşılaştırılması.

## Grup üyeleri
| Ad Soyad | Öğrenci No |
|---|---|
| 【DOLDURUN】 | 【DOLDURUN】 |
| 【DOLDURUN】 | 【DOLDURUN】 |

## Veri seti
- **Ad:** Audit Data — Hooda, N. (2018)
- **Adres:** https://archive.ics.uci.edu/dataset/475/audit+data
- **Doğrudan indirme:** https://archive.ics.uci.edu/static/public/475/audit+data.zip
- **DOI:** https://doi.org/10.24432/C5930Q
- **Lisans:** CC BY 4.0
- **Kullanılan dosya:** `veri/acilmis/audit_data/audit_risk.csv` (776 satır, 27 sütun)
- **Hedef:** `Risk` (1 = riskli firma, 0 = risksiz firma)

## Klasör yapısı
```
riskli-firma-tespiti/
├── ML_Donem_Projesi.ipynb   ← TESLİM EDİLEN ANA DOSYA (çalıştırılmış, tüm çıktılarıyla)
├── README.md
├── requirements.txt
├── is_bolumu.md             ← grup içi iş bölümü tablosu
├── rapor/rapor.pdf          ← 4–6 sayfalık rapor (kaynağı: rapor/rapor.html)
└── veri/
    ├── audit_data.zip       ← UCI'den indirilen orijinal paket
    └── acilmis/audit_data/  ← audit_risk.csv, trial.csv
```

## Çalıştırma adımları
Python 3.12 ile test edildi.

```bash
git clone https://github.com/ssumeyyedogdu/riskli-firma-tespiti.git
cd riskli-firma-tespiti
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/jupyter notebook ML_Donem_Projesi.ipynb
```
Notebook açılınca menüden **Kernel → Restart & Run All** seçin. Tüm hücreler yaklaşık 10 saniyede, sırayla ve hatasız çalışır. `random_state=42` sabit olduğu için sonuçlar her çalıştırmada aynıdır.

Komut satırından çalıştırmak için:
```bash
.venv/bin/jupyter nbconvert --to notebook --execute --inplace ML_Donem_Projesi.ipynb
```

## Kullanılan kütüphaneler
pandas, numpy, scikit-learn, matplotlib, seaborn, statsmodels, scipy (sürümler `requirements.txt` içinde). Hepsi yönergenin izin verdiği kütüphanelerdir.

## Özet sonuçlar (Test kümesi, 109 firma)
| Model | Seçilen ayar | Accuracy | Macro Precision | Macro Recall | Macro F1 |
|---|---|---|---|---|---|
| KNN | n_neighbors=5 | 0,954 | 0,958 | 0,949 | 0,953 |
| SVM | C=10, kernel=rbf | 0,963 | 0,970 | 0,957 | 0,962 |
| Decision Tree | max_depth=None | **0,982** | **0,981** | **0,981** | **0,981** |

McNemar exact testi (KNN vs Karar Ağacı, validation'a göre önceden seçildi): b=1, c=4, **p=0,375** → anlamlı fark gösterilemedi.
