# 🤖 AIDev: AI Kodlama Ajanlarının GitHub Performans Analizi & Merge Tahmini

![BigQuery](https://img.shields.io/badge/Google_BigQuery-4285F4?style=for-the-badge&logo=googlebigquery&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![Data Studio](https://img.shields.io/badge/Data_Studio-4285F4?style=for-the-badge&logo=looker&logoColor=white)

> **AIDev v3** veri seti (**932.791 AI üretimli Pull Request**, **116.211 repository**, **18 Parquet / ~975 MB**, **1 Ağustos 2025'e kadar**) kullanılarak; yapay zekâ kodlama ajanlarının (`OpenAI_Codex`, `Claude_Code`, `Cursor`, `Devin`, `Copilot`) hangi koşullarda başarılı olduğunu, insan geliştiricilerle kıyaslamasını ve açılan bir PR'ın merge edilme olasılığını inceleyen uçtan uca veri mühendisliği, analitik ve makine öğrenmesi projesi.


>



> ## 📊 Data Studio Dashboard Görselleri

<!-- Data Studio'dan "Bağlantıya sahip olan herkes görüntüleyebilir" linki aldıysanız buraya ekleyin: -->
 🔗 **[Canlı İnteraktif Data Studio Raporunu Aç](https://datastudio.google.com/s/jlYblCbHgIE)** --> 

### ⭐ Öne Çıkan Sayfalar

**Genel Bakış**
![Genel Bakış](assets/02_genel_bakis.png)

**AI Agent Karşılaştırması**
![AI Agent Karşılaştırması](assets/03_agent_karsilastirma.png)

**Makine Öğrenmesi Sonuçları ve Aksiyonlar**
![ML Sonuçları](assets/12_ml_sonuclar.png)

<details>
<summary>📂 <b>Tüm 13 Dashboard Sayfasını Görüntülemek İçin Tıklayın</b></summary>

<br>

| Sayfa 1: Kapak | Sayfa 4: Star, Süre ve Repo Analizi |
| :---: | :---: |
| ![Kapak](<img width="1438" height="1078" alt="01_kapak" src="https://github.com/user-attachments/assets/7cd5f80e-2f4c-454a-8d9d-ffe1af854318" />) | ![Star Süre Repo](assets/04_star_sure_repo.png) |

| Sayfa 5: Görev Tipi Karşılaştırması | Sayfa 6: Programlama Dilleri |
| :---: | :---: |
| ![Görev Tipi](assets/05_gorev_tipi.png) | ![Programlama Dilleri](assets/06_diller_performans.png) |

| Sayfa 7: Dillere Göre Agent Performansı | Sayfa 8: Zaman İçindeki Trend & Outlier |
| :---: | :---: |
| ![Dillere Göre Agent](assets/07_diller_agent.png) | ![Zaman Trendi](assets/08_zaman_trendi.png) |

| Sayfa 9: İnsan vs AI Karşılaştırması | Sayfa 10: Repo Popülerliği & Kabul Oranı |
| :---: | :---: |
| ![İnsan vs AI](assets/09_insan_vs_ai.png) | ![Popülerlik Kabul](assets/10_populerlik_kabul.png) |

| Sayfa 11: İstatistiksel Testler | Sayfa 13: Kapanış |
| :---: | :---: |
| ![İstatistiksel Testler](assets/11_istatistiksel_testler.png) | ![Teşekkürler](assets/13_tesekkurler.png) |

</details>

---

## 📑 İçindekiler
- [Proje Özeti & Temel Metrikler](#-proje-özeti--temel-metrikler)
- [Veri Mimarisi & İş Akışı](#-veri-mimarisi--iş-akışı)
- [Kullanılan Teknolojiler](#-kullanılan-teknolojiler)
- [Araştırma Hipotezleri & Öne Çıkan Bulgular](#-araştırma-hipotezleri--öne-çıkan-bulgular)
  - [1. AI Agent Karşılaştırması & Görev Tipleri](#1-ai-agent-karşılaştırması--görev-tipleri)
  - [2. Programlama Dilleri Analizi](#2-programlama-dilleri-analizi)
  - [3. Repository Popülerliği & İstatistiksel Testler](#3-repository-popülerliği--istatistiksel-testler)
  - [4. Zaman İçindeki Değişim & İnsan Geliştirici Karşılaştırması](#4-zaman-içindeki-değişim--insan-geliştirici-karşılaştırması)
- [Makine Öğrenmesi Modellemesi](#-makine-öğrenmesi-modellemesi)
- [Data Studio Dashboard Görselleri](#-data-studio-dashboard-görselleri)
- [Proje Klasör Yapısı](#-proje-klasör-yapısı)
- [Kurulum ve Çalıştırma](#-kurulum-ve-çalıştırma)

---

## 🎯 Proje Özeti & Temel Metrikler

Yapay zekâ kodlama ajanlarının ürettiği Pull Request'lerin gerçek GitHub projelerinde nasıl karşılandığını anlamak amacıyla kapsamlı bir ELT veri hattı, istatistiksel analiz ve tahminleme modeli geliştirilmiştir.

| Metrik | Değer |
| :--- | :--- |
| **Veri Seti** | AIDev v3 (18 Parquet dosyası, ~975 MB, 1 Ağustos 2025'e kadar) |
| **İncelenen Repository** | `116.211` |
| **İncelenen AI Agent** | `5` (`OpenAI_Codex`, `Claude_Code`, `Cursor`, `Devin`, `Copilot`) |
| **Toplam AI PR Sayısı** | `932.791` |
| **Toplam Merged PR** | `790.139` |
| **Genel Merge Oranı** | `%84,71` |

---

## 🏗️ Veri Mimarisi & İş Akışı

```mermaid
flowchart LR
    A["AIDev v3 Veri Seti<br/>(18 Parquet / ~975 MB)"] --> B["Google BigQuery<br/>(Data Warehouse)"]
    B --> C["dbt & Python (Pandas)<br/>(ELT Dönüşüm & Kalite Testleri)"]
    C --> D["Python / Google Colab<br/>(EDA, İstatistiksel Testler & ML)"]
    C --> E["Data Studio<br/>(13 Sayfalık BI Dashboard)"]
    D --> F["Matplotlib & Seaborn<br/>(Görselleştirme)"]
    D --> G["ML Tahmin Modeli<br/>(Logistic Regression & HistGradientBoosting)"]
```

---

## 🛠️ Kullanılan Teknolojiler

### 🗄️ Data Warehouse (Veri Deposu)
- **Google BigQuery:** Ham ve dönüştürülmüş verilerin depolanması, analitik SQL sorguları ve ana veri kaynağı yönetimi.

### 🔄 Data Transformation (Veri Dönüştürme)
- **dbt (data build tool) & Python (Pandas):** Veri modelleme, T/ELT süreçleri ile veri dönüşümü ve veri kalitesi testleri.

### 🐍 Data Science & Analytics (Veri Analizi & İşleme)
- **Python (Google Colab):** Keşifsel veri analizi (EDA), veri temizleme, istatistiksel hipotez testleri (Spearman, Ki-kare, Cramér's V, Bootstrap GA) ve makine öğrenmesi modellemesi.

### 📊 Business Intelligence & Visualization (Görselleştirme)
- **Data Studio:** 13 sayfalık kapsamlı raporlama, etkileşimli dashboard tasarımı ve iş zekası görselleştirmeleri.
- **Matplotlib & Seaborn:** İstatistiksel dağılım, trend ve model çıktılarının görselleştirilmesi.

---

## 🔍 Araştırma Hipotezleri & Öne Çıkan Bulgular

### 1. AI Agent Karşılaştırması & Görev Tipleri

| Agent | Toplam PR | İncelenen Repo | Repo Başına PR | Merge Oranı | Öne Çıkan Bulgu |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **OpenAI_Codex** | `814.522` | `84.551` | `~10` (`9,63`) | **`%87,66`** | En yüksek hacim, en yüksek merge oranı ve en hızlı ortalama sonuçlanma (`~4,83 saat`) |
| **Claude_Code** | `5.137` | `1.909` | `3` | `%76,80` | En düşük PR hacmine rağmen genel başarıda 2. sırada (`build` görevlerinde `%88`) |
| **Cursor** | `32.941` | `12.669` | `3` | `%70,52` | Özellikle `ci` görevlerinde **`%94`** ile tüm ajanlar arasında lider |
| **Devin** | `29.744` | `4.747` | `6` | `%64,45` | Repo başına yüksek PR derinliği; uzun süren bazı otonom görevler ortalamayı yukarı çekiyor |
| **Copilot** | `50.447` | `14.465` | `3` | `%59,06` | `revert` (`%80`) dışında çoğu görev türünde ve tüm star gruplarında en düşük oran |

- **Görev Tipi Dağılımı:** Tüm ajanlarda iş yükünün büyük kısmını yeni özellik (`feat` **%43**) ve hata düzeltme (`fix` **%24,1**) oluşturmaktadır; bunları `docs` (`%11,6`), `test` (`%7`), `refactor` (`%6,8`) ve diğerleri (`%7,5`) izlemektedir.
- **Görev Bazlı Uzmanlaşma:** `OpenAI_Codex` özellikle `docs` (`%92`), `build` (`%87`) ve `ci` (`%86`) görevlerinde yüksek istikrar sağlarken, `Cursor` `ci` (`%94`) süreçlerinde öne çıkmaktadır.

---

### 2. Programlama Dilleri Analizi

- **PR Hacmi:** En çok PR açılan diller sırasıyla **Python** (`252.538` / `%27,1`), **TypeScript** (`172.639` / `%18,5`), **JavaScript** (`148.312` / `%15,9`) ve **HTML** (`74.738` / `%8`) olmuştur.
- **Birleştirme Süreleri:** Ortalama birleştirme süresi en uzun diller **C#** (`6,98 saat`) ve **Rust** (`4,45 saat`) iken; medyan sürelerde **Go** ve **Rust** en yüksek seviyede yer almaktadır.
- **Dil x Agent Performansı:**
  - `OpenAI_Codex` incelenen dillerin büyük çoğunluğunda liderdir (Python `%89,96`, PHP `%90,30`, JavaScript `%89,86`, Go `%88,47`, Dart `%92,55`).
  - `Claude_Code` özellikle **Rust** (`%87,38`) ve **C#** (`%90`) dillerinde güçlü performans göstermektedir.
  - `Copilot` incelenen tüm dillerde diğer ajanların gerisinde kalmaktadır.

---

### 3. Repository Popülerliği & İstatistiksel Testler

> **Ana Bulgu:** Repository yıldız sayısı (popülerlik) arttıkça AI üretimli PR'ların kabul edilme oranı düşmekte ve inceleme süreleri ciddi biçimde uzamaktadır.

- **0 Star vs 1000+ Star Karşılaştırması:**
  - Tamamlanan PR analizinde genel oran `%91,9` iken; `0` star'lı repolarda **`%93,4`**, `1000+` star'lı repolarda **`%58,2`** merge oranı görülmüştür (**A/B farkı: `-34,0` yüzde puan**; kümeli bootstrap %95 GA: `-39 / -29` puan).
  - Tüm ajanlarda `1000+` star'lı repoların merge oranı `0` star'lılara kıyasla **20–26 puan** daha düşüktür (en sert düşüş `Claude_Code`'da `%83,8 → %49,3`).
- **İstatistiksel Testler (`n = 7.565` repo, en az 20 PR):**
  - **Spearman ρ:** `-0,27` (popülerlik ile merge oranı arasında negatif ilişki)
  - **Odds Ratio (star 10 kat artınca):** `0,69` (Mayıs–Temmuz 2025 arası `0,65–0,69`, %95 GA `1`'in altında ve istatistiksel olarak anlamlı)
  - **Cramér's V:** `0,156` (Ki-kare `p < 0,001`: küçük ama anlamlı etki)
- **Merge Süresi Farkı (Dakika):**
  - `0–999` star aralığındaki repolarda medyan merge süresi **3 dakikayı**, 75. yüzdelik **36 dakikayı** geçmemektedir.
  - `1000+` star'lı repolarda medyan süre **192 dakika (`3,2 saat`)**, 75. yüzdelik ise **1.942,2 dakika (`32 saat`)** seviyesine çıkmaktadır.
- *(Not: Veriler gözlemseldir, doğrudan nedensellik iddia edilmemektedir.)*

---

### 4. Zaman İçindeki Değişim & İnsan Geliştirici Karşılaştırması

- **Zaman Trendi (Aralık 2024 – Temmuz 2025):** Aylar ilerledikçe AI üretimli PR'ların birleştirme oranı istikrarlı biçimde artmış, ortalama birleştirme süresi düşüş eğilimine girmiştir.
- **Aykırı Değer (Outlier) Tespiti:** Mart 2025'te ortalama birleştirme süresinin `23,76` saate sıçramasının, `Devin` tarafından `NangoHQ/nango` deposunda açılan ve ortalama `1.019` saat süren **24 PR**'dan kaynaklandığı tespit edilmiştir. Bu PR'lar hariç tutulduğunda Mart ortalaması **`13,51` saate** düşmektedir.
- **İnsan vs AI Kıyaslaması (`816` ortak repo, `500+` star, `14.179` PR):** İnsan geliştiricilerin genel merge oranı daha yüksek olsa da, 2025 Ocak–Temmuz döneminde AI (`ai_actual`) merge oranı hızla yükselerek insan (`human_actual`) performansıyla arasındaki makası kapatmakta ve zaman serisi tahmininde (`forecast`) 2025 sonuna doğru yakınsamaktadır.

---

## 🤖 Makine Öğrenmesi Modellemesi

PR açıldığı anda bilinen özelliklerle (zaman sızıntısı / data leakage olmadan) bir PR'ın **merge edilip edilmeyeceğini** ve riskli/reddedilecek PR'ları öngörmek amacıyla sınıflandırma modelleri eğitilmiştir.

### 📈 Model Performans Sonuçları

| Model | ROC-AUC | PR-AUC (Reddedilen Sınıf) | Değerlendirme |
| :--- | :---: | :---: | :--- |
| **Baseline (Hep Merge)** | `0,50` | `0,08` (`0,083`) | Referans baz çizgisi |
| **Logistic Regression** | **`0,71`** | `0,23` | Basit, hızlı ve açıklanabilir; güçlü baseline artışı |
| **HistGradientBoosting** | **`0,71`** | **`0,24`** | PR-AUC bazlı `~2,7–2,9x` artış; Logistic Regression ile neredeyse denk |

### 🧩 Özellik Grupları & Ablation Analizi
Özellik grupları tek tek çıkarıldığında 5 katlı doğrulamada (CV) gözlenen ortalama AUC düşüşleri:
- **Popülerlik (En Güçlü Sinyal):** Çıkarıldığında 5 bölmenin tamamında AUC düşüyor (ort. `0,013`; aralık `0,005–0,017`). Lojistik regresyonda yıldız sayısı katsayısı negatiftir.
- **PR Özellikleri (İçerik):** `0,011`
- **Dönem (Ay):** `0,007`
- **Dil & Ajan:** Düşük ek katkı (`~0,00–0,01`)
- **Haftanın Günü / Saat:** `≈ 0` (etkisiz)

### 💡 Aksiyon & İş Uygulamaları
- **Risk Odaklı İnceleme:** Model skoru otomatik ret için değil, merge olasılığı düşük PR'ları öncelikli incelemeye almak için kullanılmalıdır.
- **PR Değerlendirmesi:** Gönderim saatini optimize etmek yerine PR içeriğine ve hedef repo özelliklerine odaklanılmalı; popüler repolarda daha sıkı inceleme beklenmelidir.
- **Kaynak Planlaması:** İnsan inceleme kapasitesi, daha fazla desteğe ihtiyaç duyabilecek riskli PR'lara yönlendirilmelidir.

---

## 📊 Data Studio Dashboard Görselleri

13 sayfalık Data Studio raporunun öne çıkan ekranları:

<!-- Ekran görüntülerinizi repo içindeki assets/ klasörüne yükleyip isimleri eşleştirebilirsiniz -->
<!-- Canlı rapor linkiniz varsa: 🔗 **[Data Studio İnteraktif Dashboard'a Git](RAPOR_LINKI)** -->

| Sayfa | İçerik | Görsel |
| :--- | :--- | :--- |
| **Genel Bakış** | 932K PR, 116K repo KPI'ları, görev & dil dağılımları | `assets/02_genel_bakis.png` |
| **AI Agent Karşılaştırması** | 5 ajanın merge oranı, PR hacmi ve aylık trendi | `assets/03_agent_karsilastirma.png` |
| **Star, Süre & Derinlik** | Star grupları, sonuçlanma süresi ve repo başına PR | `assets/04_star_sure_repo.png` |
| **Görev Tipi Matrisi** | Agent x Task Type merge başarı ısı haritası | `assets/05_gorev_tipi.png` |
| **Diller & Zaman Trendi** | Dil bazlı performans ve Mart ayı outlier analizi | `assets/08_zaman_trendi.png` |
| **İnsan vs AI** | 816 ortak 500+ star repoda AI-İnsan yakınsaması | `assets/09_insan_vs_ai.png` |
| **İstatistiksel Testler** | Spearman, Odds Ratio, Cramér's V ve medyan süreler | `assets/11_istatistiksel_testler.png` |
| **ML Sonuç & Aksiyonlar** | ROC-AUC, PR-AUC ve özellik grubu ablation analizi | `assets/12_ml_sonuclar.png` |

![Genel Bakış Dashboard](assets/02_genel_bakis.png)
![AI Agent Karşılaştırması](assets/03_agent_karsilastirma.png)
![ML Sonuçlar ve Aksiyonlar](assets/12_ml_sonuclar.png)

---

## ⚙️ Kurulum ve Çalıştırma

1. **Repoyu klonlayın:**
   ```bash
   git clone https://github.com/<kullanici-adin>/<repo-adin>.git
   cd <repo-adin>
   ```

2. **Python bağımlılıklarını yükleyin:**
   ```bash
   pip install -r requirements.txt
   ```

3. **dbt modellerini ve veri kalitesi testlerini çalıştırın:**
   ```bash
   cd dbt_project
   dbt run
   dbt test
   ```

4. **Notebook'ları ve Dashboard'u inceleyin:**
   - `notebooks/` klasöründeki analiz ve modelleme notebook'larını Google Colab veya Jupyter üzerinde çalıştırabilirsiniz.
   - Data Studio rapor görsellerine `assets/` klasöründen (veya paylaşılan canlı rapor bağlantısından) ulaşabilirsiniz.

---

## 👤 İletişim

- **Geliştirici:** `Omer Faruk Inan`
- **LinkedIn:** `www.linkedin.com/in/omerfarukinan`
- **GitHub:** `https://github.com/omerinan54`
