# Brain — EEG / BCI Sınıflandırma Ortamı

Emotiv EPOC EEG kayıtlarından, deneklerin gördüğü **0–9 rakamlarını** tahmin eden bir beyin-bilgisayar arayüzü (BCI) çalışma alanı. Veri ön işleme **MNE-Python** ile, sınıflandırma **PyTorch 1D-CNN** ile yapılır; geliştirme ortamı **Docker + JupyterLab** üzerinden ayağa kalkar.

Veri kaynağı: [1.2M Brain Signal Data](https://www.kaggle.com/datasets/vijayveersingh/1-2m-brain-signal-data/data) (Kaggle) — bu projede `MindBigData-EP-v1.0` altındaki `EP1.01.txt` kullanıldı.

## Sonuçlar (notebook çıktıları)

500 olaylık dilimde yapılan denemelerden özet:

| Kurulum | Doğruluk |
|---------|----------|
| Ham EEG (normalize yok) | **%12.8** (rastgele ~%10) |
| Z-score normalize | **%83.6** |
| Tam boru hattı (ICA + CAR + Z-score) | Loss **2.33 → 0.01** (15 epoch) |

![Eğitim kaybı ve doğruluk karşılaştırması](docs/images/training-results.png)

![Tam boru hattı eğitim kaybı](docs/images/pipeline-loss.png)

### Ham EEG sinyali

Tek bir denemeden 5 kanal (AF3–T7), ~2 saniye / 260 örnek:

![Ham EEG kanalları](docs/images/eeg-raw-channels.png)

### 50 Hz şebeke gürültüsü — notch filtresi

Filtre öncesi spektrumda 50 Hz bölgesi belirgin; notch sonrası aynı frekansta çentik oluşuyor:

| Önce | Sonra |
|------|-------|
| ![PSD filtre öncesi](docs/images/psd-before-filter.png) | ![PSD filtre sonrası](docs/images/psd-after-filter.png) |

### ICA — artefakt ayıklama

Bağımsız bileşen haritaları (göz kırpma / kas gürültüsü adayları):

![ICA bileşen topomap’leri](docs/images/ica-components.png)

Bileşen özellikleri (topomap + epoch görüntüsü + spektrum):

![ICA bileşen özellikleri](docs/images/ica-component-properties.png)

![ICA artefakt adayı](docs/images/ica-blink-candidate.png)

## Ne yapıyor?

1. `EP1.01.txt` içindeki tab-ayrılı EEG satırlarını olay (`event_id`) bazında matrise çevirir  
2. 50 Hz şebeke gürültüsünü notch filtresiyle temizler  
3. ICA ile göz kırpma / kas artefaktlarını ayıklar, isteğe bağlı CAR (ortalama referans) uygular  
4. Sinyal uzunluklarını hizalar (padding / truncate → tipik olarak 260 zaman adımı)  
5. 1D evrişimli ağ (`EEGClassifier`) ile 10 sınıflı rakam tahmini eğitir

Örnekleme frekansı: **128 Hz** · Kanal seti: Emotiv **14 kanal** (AF3, F7, F3, …)

## Proje yapısı

```
brain/
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
├── README.md
├── docs/images/            # README görselleri (notebook çıktıları)
└── workspace/
    ├── EP1.01.txt          # EEG veri seti (~2.7 GB, repoda yok — lokal ekle)
    └── Untitled.ipynb      # Analiz ve eğitim notebook'u
```


## Veri seti

| | |
|---|---|
| Kaynak | [1.2M Brain Signal Data](https://www.kaggle.com/datasets/vijayveersingh/1-2m-brain-signal-data/data) (Kaggle · vijayveersingh) |
| Boyut | ~3.57 GB (tam paket) |
| İçerik | MindBigData alt kümeleri: **EP**, IN, MU, MW |
| Bu projede | `MindBigData-EP-v1.0` → `EP1.01.txt` (Emotiv EPOC) |

İndirme: Kaggle sayfasından indirip `EP1.01.txt` dosyasını `workspace/` altına koyun (repoda yok; boyut limiti).

## Veri formatı (`EP1.01.txt`)

Tab (`\t`) ile ayrılmış, başlıksız satırlar:

| Sütun     | Anlam                          |
|-----------|--------------------------------|
| `id`      | Satır kimliği                  |
| `event_id`| Olay kimliği (deneme grubu)    |
| `device`  | Cihaz kodu (`EP`)              |
| `channel` | Elektrot adı                   |
| `label`   | Hedef rakam (0–9)              |
| `size`    | Zaman adımı sayısı             |
| `data`    | Virgülle ayrılmış EEG örnekleri|

Aynı `event_id` altında 14 kanal bir denemeyi oluşturur. Notebook’ta incelenen 500 örnekte sinyal uzunluğu **248–272** arasında; medyan **260**.

## Gereksinimler

- [Docker](https://docs.docker.com/get-docker/) ve Docker Compose  
- Yerelde çalıştıracaksanız: Python 3.10+ ve `requirements.txt` paketleri  
- `workspace/EP1.01.txt` dosyasının mevcut olması (~2.7 GB; **repoda yok**, GitHub boyut limiti nedeniyle `.gitignore`’da)

## Hızlı başlangıç (Docker — önerilen)

Proje kökünde:

```bash
docker compose up --build
```

Konteyner adı: `bci_jupyter` · JupyterLab: **http://localhost:8888**

`workspace/` klasörü konteyner içinde `/app/workspace` olarak görünür. Notebook’taki yollar buna göre `workspace/EP1.01.txt` şeklindedir.

Durdurmak için:

```bash
docker compose down
```

## Yerel kurulum (opsiyonel)

```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux / macOS
# source .venv/bin/activate

pip install -r requirements.txt
jupyter lab
```

## Bağımlılıklar

| Paket          | Rol                          |
|----------------|------------------------------|
| `jupyterlab`   | İnteraktif geliştirme        |
| `pandas` / `numpy` | Veri okuma ve matris işlemleri |
| `mne`          | EEG ön işleme, ICA, PSD      |
| `torch` (+ vision/audio) | 1D-CNN eğitimi     |
| `scikit-learn` | Yardımcı ML araçları         |
| `matplotlib`   | Görselleştirme               |

## Notebook özeti (`workspace/Untitled.ipynb`)

| Adım | İçerik |
|------|--------|
| Veri keşfi | İlk satırları okuma, sütun adlandırma, tek olay → `(kanal × zaman)` matrisi |
| Filtreleme | 50 Hz notch, PSD karşılaştırması |
| Model iskeleti | `EEGClassifier` (Conv1d → MaxPool → FC), CrossEntropy + Adam |
| Toplu eğitim | ~7000 satırdan tam 14 kanallı olaylar, batch eğitim |
| Hizalama | Değişken uzunluk → 260 örnek (medyan) |
| Normalizasyon | Kanal bazlı Z-score |
| ICA / CAR | Göz kırpma ve kas gürültüsü temizliği |
| Uçtan uca pipeline | Temizlenmiş epoch’lar üzerinde CNN eğitimi |

Not: Dosya çok büyük olduğu için notebook çoğu yerde `nrows` ile kısmi okuma kullanır; tam veri seti için RAM ve süre ihtiyacı artar. Yukarıdaki doğruluklar **eğitim seti** üzerindendir (ayrı test split yok).

## Model mimarisi (özet)

```
EEG (kanallar × 260)
  → Conv1d(16) + ReLU + MaxPool
  → Conv1d(32) + ReLU + MaxPool
  → Flatten
  → Linear(128) → Linear(10)   # rakam sınıfları
```

## İpuçları

- İlk denemelerde `nrows` ile küçük dilimler kullanın; tam `EP1.01.txt` bellek tüketir.  
- Jupyter token’ı terminal / `docker compose logs` çıktısında görünür.  
- Notebook hücreleri sıralı bağımlıdır; temiz oturumda üstten alta çalıştırın.

## Lisans / veri

EEG verisi [Kaggle — 1.2M Brain Signal Data](https://www.kaggle.com/datasets/vijayveersingh/1-2m-brain-signal-data/data) üzerinden gelir; kullanım koşulları Kaggle / orijinal MindBigData lisansına tabidir. Veriyi dağıtmadan önce kaynak sayfasındaki lisansı kontrol edin.
