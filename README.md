# Akıllı Fabrika: Arıza Tahmini ve Makine Segmentasyonu

Endüstriyel sensör verileri üzerinden **kestirimci bakım (arıza tahmini)** ve **etiketsiz makine segmentasyonu** gerçekleştiren yapay öğrenme çalışmasıdır.

Farklı çalışma rejimlerine sahip üretim makinelerinde aynı sensör ölçümü farklı anlamlar taşıdığı için önce makinelerin çalışma profilleri çıkarılmış, ardından arıza tahmini her makinenin kendi profiline göre yaptığı sapmalar üzerinden modellenmiştir.

---

## Problem Tanımı

Bir üretim tesisinde konveyör bantları, CNC tezgâhları, kompresörler ve hidrolik presler birlikte çalışmaktadır. Tesiste çözülmesi hedeflenen iki temel problem bulunmaktadır:

1. **Beklenmedik Makine Arızaları (Sınıflandırma):** Plansız duruşları önlemek amacıyla sensör ölçümlerinden arıza riskini önceden tahmin etmek. Veri setinde arıza kayıtları azınlıkta (`%12,73`) olduğu için model başarısı doğruluk (accuracy) yerine arıza sınıfının **F1 skoru** ile değerlendirilmiştir.
2. **Kayıp Makine Tipi Bilgisi (Kümeleme ve Boyut İndirgeme):** Veri aktarımı sırasında makine tipi etiketi silinen 800 makineyi yalnızca sensör profillerine bakarak anlamlı gruplara ayırmak ve sensör uzayının yapısını **PCA** ile analiz etmek.

---

## Eldeki Veriler

Girdi verileri `Proje Dosyaları/` dizininde yer alır:

| Dosya | Kayıt Sayısı | Açıklama |
| :--- | :---: | :--- |
| `train.csv` | 3.000 | Eğitim verisi (`ariza`: `1` = arıza, `0` = normal; 382 arıza kaydı) |
| `test.csv` | 1.000 | Etiketsiz test verisi (`tahmin_ariza.csv` bu küme için üretilir) |
| `kumeleme.csv` | 800 | Makine tipi bilgisi bulunmayan sensör kayıtları (`tahmin_kume.csv` için) |

### Veri Alanları

- **Sensör Ölçümleri:** `sicaklik_c`, `sicaklik_f`, `titresim_mm_s`, `basinc_bar`, `devir_rpm`, `akim_a`, `nem_yuzde`, `gurultu_db`
- **Operasyon ve Bakım Bilgileri:** `vardiya` (`Sabah`, `Aksam`, `Gece`), `calisma_saati`, `son_bakim_gun`
- **Kimlik ve Kayıt Alanları:** `id`, `seri_no`, `kalibrasyon_kodu`, `teknisyen_cagrildi`

---

## İstenen Görevler

1. **Veri Analizi ve Hazırlık:** Eksik ölçümlerin, hatalı sensör kodlarının, tekrar eden veya hedef sızıntısı (data leakage) yaratan sütunların tespit edilip temizlenmesi.
2. **Makine Segmentasyonu (Kümeleme):** 800 makinenin uygun sensörlerle kümelenmesi ve seçilen küme sayısının gerekçelendirilmesi.
3. **Boyut İndirgeme (PCA):** Sensör değişkenlerine Temel Bileşen Analizi uygulanarak açıklanan varyans oranlarının yorumlanması.
4. **Arıza Tahmini (Sınıflandırma):** Farklı sınıflandırma algoritmalarının uygun bir çapraz doğrulama düzeniyle karşılaştırılması, en başarılı modelin seçilmesi ve test tahminlerinin üretilmesi.

---

## Yapılan Çalışma

### 1. Veri Temizliği ve Ön İşleme

- **Hedef Sızıntısının Önlenmesi:** `teknisyen_cagrildi` sütunu arızalı kayıtların büyük bölümünde (`349 / 382`) yer almakta olup arıza sonrası müdahaleyi yansıttığı ve tahmin anında bilinemeyeceği için model girdilerinden çıkarıldı.
- **Geçersiz Sensör Kayıtları:** Sensörlerdeki `-999` hata kodları ve fiziksel sınır dışındaki (`%0–100` harici) nem ölçümleri eksik değer (`NaN`) olarak işaretlendi.
- **Sıcaklık Dönüşümü:** Eksik `sicaklik_c` hücreleri aynı satırdaki `sicaklik_f` ölçümünden `(°F − 32) / 1,8` bağıntısıyla tamamlandı; birebir tekrar eden (`r = 0,99993`) `sicaklik_f` sütunu çıkarıldı.
- **Gerçek Uç Değerlerin Korunması:** `150 bar` üzerindeki basınç kayıtları sensör hatası değil, yüksek basınçlı makine grubunun doğal çalışma rejimi olduğu için kırpılmadı.
- **Eksik Değer Ataması:** Kalan boşluklar her doğrulama katının yalnızca eğitim alt kümesinde **medyan** ile dolduruldu ve eksiklik gösterge sütunları eklendi.

### 2. K-Means ile Makine Segmentasyonu (`k = 4`)

- Makine yükünü birlikte temsil eden 5 sensör (`sicaklik_c`, `titresim_mm_s`, `basinc_bar`, `akim_a`, `gurultu_db`) kullanıldı. Yüksek basınçlı grubun düşük basınçlı gruplar arasındaki farkı bastırmaması için basınca doğal logaritma dönüşümü ve `StandardScaler` uygulandı.
- `k = 2..8` aralığında yapılan aramada **Calinski–Harabasz** skorunun zirve yaptığı (`2.273,20`) ve hata kareler toplamındaki (WCSS) düşüşün dengelendiği **`k = 4`** seçildi.

| Küme | Makine Sayısı | Ort. Sıcaklık | Ort. Basınç | Ort. Titreşim | Ort. Akım | Çalışma Profili Yorumu |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **0** | 170 | 38,40 °C | 2,00 bar | 2,04 mm/s | 9,85 A | Hafif yük (Konveyör profili) |
| **1** | 255 | 48,12 °C | 5,95 bar | 2,98 mm/s | 18,11 A | Orta yük (CNC yardımcı sistemi) |
| **2** | 173 | 74,91 °C | 9,88 bar | 4,98 mm/s | 30,06 A | Yüksek sıcaklık (Kompresör profili) |
| **3** | 202 | 62,64 °C | 180,64 bar | 7,66 mm/s | 42,38 A | Yüksek basınç ve akım (Hidrolik pres) |

### 3. Temel Bileşen Analizi (PCA)

- Yedi sensörün tamamı standartlaştırılarak PCA uygulandı. Toplam varyansın en az `%95`'ini koruma hedefi **4 bileşen (`%95,17`)** ile sağlandı.
- `PC1 (%56,71)` akım, titreşim ve gürültünün ortak yük artışını; `PC2` ve `PC3` devir ile ortam nemini; `PC4 (%9,82)` ise yüksek sıcaklık ile yüksek basınç profilleri arasındaki ayrımı temsil etmektedir.

### 4. Profil Bazlı Özellik Dönüşümü ve Sınıflandırma

Aynı titreşim değeri (örneğin `5 mm/s`) Küme 0 için yüksek bir arıza sinyaliyken Küme 3 için olağan sınırlar içindedir. Bu nedenle:

1. Eğitim ve test kayıtları gözlenen sensörleri üzerinden en yakın K-Means merkezine atandı.
2. `sicaklik_c`, `titresim_mm_s` ve `akim_a` değerleri her eğitim katında makinenin kendi profil ortalaması ve standart sapmasına göre standartlaştırıldı (`ProfilDonusumu`).
3. Tekrarlanan `seri_no` kayıtlarının eğitim ve doğrulama arasında bölünmemesi için **5 dış katlı `StratifiedGroupKFold`**, karar eşiği seçimi için ise her dış eğitim katı içinde **3 iç katlı doğrulama (`TunedThresholdClassifierCV`)** kullanıldı.

---

## Model Karşılaştırma Sonuçları

Altı farklı sınıflandırma modeli aynı dış doğrulama katlarında arıza (`1`) sınıfı için karşılaştırılmıştır:

| Model | Kesinlik (Precision) | Duyarlılık (Recall) | Doğrulama F1 |
| :--- | :---: | :---: | :---: |
| **Yapay Sinir Ağı (MLP — 12 Nöron, tanh)** | **0,8415** | 0,8063 | **0,8235** |
| Karar Ağacı (`max_depth=6`) | 0,8184 | 0,7906 | 0,8043 |
| SVM (`RBF`, `C=5.0`) | 0,7388 | **0,8220** | 0,7782 |
| Lojistik Regresyon | 0,7111 | 0,7539 | 0,7319 |
| kNN (`k=15`, mesafe ağırlıklı) | 0,6905 | 0,7592 | 0,7232 |
| Perceptron | 0,5416 | 0,6309 | 0,5828 |

- **Seçilen Model:** Doğrusal olmayan sensör etkileşimlerini en az yanlış alarmla (`58 FP`, `308 TP`, `74 FN`) yakalayan **Yapay Sinir Ağı (MLP)** seçilmiştir.
- **En Etkili Özellikler (Permutation Importance):** `titresim_mm_s` sapması (`−0,504 F1`), `sicaklik_c` sapması (`−0,265 F1`) ve `son_bakim_gun` (`−0,254 F1`).
- **Test Çıktısı:** Tüm eğitim verisinde yeniden öğrenilen `0,45` karar eşiği ile 1.000 test kaydında **120 arıza (`%12,0`)** tahmini üretilmiştir.

---

## Klasör Yapısı

```text
.
├── Proje Dosyaları/
│   ├── train.csv                   # 3.000 satırlık etiketli eğitim verisi
│   ├── test.csv                    # 1.000 satırlık etiketsiz test verisi
│   ├── kumeleme.csv                # 800 makinelik segmentasyon verisi
│   └── ozet.json                   # Çıktı özet şablonu
├── notebook.ipynb                  # Uçtan uca analiz, modelleme ve doğrulama çalışması
├── ozet.json                       # Üretilen model metrikleri ve yöntem özeti
├── tahmin_ariza.csv                # Test seti arıza tahminleri (1.000 kayıt)
├── tahmin_kume.csv                 # Makine segmentasyonu küme atamaları (800 kayıt)
└── requirements.txt                # Python kütüphane bağımlılıkları
```

---

## Kurulum ve Çalıştırma

Sanal ortam oluşturup bağımlılıkları yüklemek için:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

JupyterLab üzerinden `notebook.ipynb` dosyasını açıp tüm hücreleri sırayla çalıştırmak için:

```powershell
.\.venv\Scripts\jupyter-lab.exe notebook.ipynb
```
