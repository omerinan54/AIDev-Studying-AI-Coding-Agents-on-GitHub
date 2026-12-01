# 🤖 AI Coding Agents Pull Request Analizi & Merge Tahmini (AIDev v3)

![BigQuery](https://img.shields.io/badge/Google_BigQuery-4285F4?style=for-the-badge&logo=googlebigquery&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![Data Studio](https://img.shields.io/badge/Data_Studio-4285F4?style=for-the-badge&logo=looker&logoColor=white)

> **932.791 AI üretimli Pull Request** ve **116.211 repository** verisi üzerinden, AI coding agent'larının açtığı Pull Request'lerin hangi koşullarda birleştirildiğini (merge) inceleyen uçtan uca veri mühendisliği, analitik ve makine öğrenmesi projesi.

---

## 📑 İçindekiler
- [Proje Özeti](#-proje-özeti)
- [Veri Seti Hakkında](#-veri-seti-hakkında)
- [Veri Mimarisi & İş Akışı](#-veri-mimarisi--iş-akışı)
- [Kullanılan Teknolojiler](#-kullanılan-teknolojiler)
- [Araştırma Hipotezleri & Analizler](#-araştırma-hipotezleri--analizler)
- [Makine Öğrenmesi Modellemesi](#-makine-öğrenmesi-modellemesi)
- [Dashboard & Görselleştirmeler](#-dashboard--görselleştirmeler)
- [Proje Klasör Yapısı](#-proje-klasör-yapısı)
- [Kurulum ve Çalıştırma](#-kurulum-ve-çalıştırma)

---

## 🎯 Proje Özeti

Yapay zeka tabanlı kodlama asistanlarının (AI coding agents) yazılım geliştirme süreçlerindeki rolü hızla artarken, bu araçların ürettiği Pull Request'lerin gerçek projelerde kabul edilme dinamiklerini anlamak kritik hale gelmektedir.

Bu projede **AIDev v3** veri seti kullanılarak:
- Farklı AI agent'ların PR başarı (merge) oranları analiz edilmiş,
- Programlama dili, repository popülerliği ve zaman boyutunun merge kararına etkisi araştırılmış,
- Uçtan uca bir **ELT veri hattı (BigQuery + dbt + Python)** kurulmuş,
- Etkileşimli **Data Studio dashboard'ları** ve istatistiksel görselleştirmeler oluşturulmuş,
- Açılan bir PR'ın **merge edilip edilmeyeceğini / merge edilme olasılığını** tahmin eden makine öğrenmesi modelleri geliştirilmiştir.

---

## 📦 Veri Seti Hakkında

Projede **AIDev v3** veri seti kullanılmıştır:

| Özellik | Detay |
| :--- | :--- |
| **Veri Seti** | AIDev v3 |
| **Toplam Pull Request** | 932.791 (AI üretimli PR) |
| **Toplam Repository** | 116.211 |
| **Dosya Yapısı & Boyut** | 18 Parquet dosyası (~975 MB) |
| **Zaman Kapsamı** | 1 Ağustos 2025'e kadar |

---

## 🏗️ Veri Mimarisi & İş Akışı

```mermaid
flowchart LR
    A["AIDev v3 Veri Seti<br/>(18 Parquet / ~975 MB)"] --> B["Google BigQuery<br/>(Data Warehouse)"]
    B --> C["dbt & Python (Pandas)<br/>(ELT Dönüşüm & Kalite Testleri)"]
    C --> D["Python / Google Colab<br/>(EDA, Hipotez Analizleri & ML)"]
    C --> E["Data Studio<br/>(Dashboard & İş Zekası Raporları)"]
    D --> F["Matplotlib & Seaborn<br/>(İstatistiksel Görselleştirme)"]
    D --> G["ML Tahmin Modeli<br/>(PR Merge Olasılığı / Sınıflandırma)"]
```

---

## 🛠️ Kullanılan Teknolojiler

### 🗄️ Data Warehouse (Veri Deposu)
- **Google BigQuery:** Ham ve dönüştürülmüş verilerin depolanması, büyük ölçekli analitik SQL sorguları ve ana veri kaynağı yönetimi.

### 🔄 Data Transformation (Veri Dönüştürme)
- **dbt (data build tool) & Python (Pandas):** Veri modelleme, T/ELT süreçleri ile veri dönüşümü ve veri kalitesi testleri.

### 🐍 Data Science & Analytics (Veri Analizi & İşleme)
- **Python (Google Colab):** Keşifsel veri analizi (EDA), veri temizleme, hipotez testleri ve makine öğrenmesi / istatistiksel modelleme.

### 📊 Business Intelligence & Visualization (Görselleştirme)
- **Data Studio:** Raporlama, etkileşimli dashboard tasarımı ve iş zekası görselleştirmeleri.
- **Matplotlib & Seaborn:** Dağılım, korelasyon ve model çıktılarının istatistiksel görselleştirilmesi.

---

## 🔍 Araştırma Hipotezleri & Analizler

Analiz sürecinde aşağıdaki temel hipotezler test edilmiştir:

1. **AI Agent Karşılaştırması:** Farklı AI coding agent'lar tarafından açılan PR'ların kabul edilme (merge) oranları ve kapatılma davranışları arasında anlamlı farklar var mıdır?
2. **Programlama Dilleri:** PR'ın açıldığı projenin veya değişikliğin ana programlama dili, merge edilme oranını nasıl etkilemektedir?
3. **Repository Popülerliği:** Repository'nin popülerliği (ör. yıldız/fork sayısı, topluluk büyüklüğü) AI tarafından üretilen PR'ların kabul edilme olasılığını artırıyor mu yoksa azaltıyor mu?
4. **Zaman İçindeki Değişim:** 1 Ağustos 2025'e kadar olan süreçte AI üretimli PR sayısı ve merge oranları zamanla nasıl bir eğilim göstermiştir?

<!-- İsteğe bağlı: Her hipotezden çıkardığınız 1-2 cümlelik net bulguyu buraya ekleyebilirsiniz. -->

---

## 🤖 Makine Öğrenmesi Modellemesi

Projede, yeni açılan bir AI üretimli Pull Request'in **merge edilip edilmeyeceğini (sınıflandırma)** ve **merge edilme olasılığını** tahmin etmeye yönelik makine öğrenmesi modelleri geliştirilmiştir.

- **Hedef Değişken:** `is_merged` (Binary Classification / Merge olasılığı tahmini)
- **Modelleme Adımları:**
  - Özellik mühendisliği (Feature Engineering) ve veri ön işleme
  - Eğitim / doğrulama / test seti ayrımı
  - Model karşılaştırmaları ve hiperparametre optimizasyonu

### 📈 Model Performans Sonuçları

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `[Model 1 - Örn: Logistic Regression]` | `-` | `-` | `-` | `-` | `-` |
| `[Model 2 - Örn: Random Forest / XGBoost / LightGBM]` | `-` | `-` | `-` | `-` | `-` |

> **Not:** Model metriklerini ve öne çıkan en etkili özellikleri (Feature Importance) kendi deney sonuçlarınıza göre güncelleyin.

---

## 📊 Dashboard & Görselleştirmeler

Data Studio üzerinde hazırlanan dashboard ve Python ile üretilen grafiklere ait ekran görüntüleri:

<!-- Canlı rapor linkiniz varsa ekleyebilirsiniz:
🔗 **[Data Studio İnteraktif Dashboard'a Git](RAPOR_LINKI)** -->

<!-- Görselleri repo içindeki assets/ klasörüne yükleyip yollarını güncelleyin -->
![Data Studio Dashboard](assets/data_studio_dashboard.png)
*Data Studio - AI Coding Agents PR & Merge Analizi Dashboard'u*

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

3. **dbt modellerini ve testlerini çalıştırın:**
   ```bash
   cd dbt_project
   dbt run
   dbt test
   ```

4. **Analiz ve ML Notebook'larını çalıştırın:**
   - `notebooks/` klasöründeki dosyaları Google Colab veya Jupyter üzerinden çalıştırabilirsiniz.

5. **Data Studio Dashboard'unu inceleyin:**
   - Paylaşılan canlı Data Studio rapor bağlantısı üzerinden veya `reports/` klasöründeki PDF çıktısından dashboard'u inceleyebilirsiniz.

---

## 👤 İletişim

- **Geliştirici:** `Omer Faruk Inan`
- **LinkedIn:** `www.linkedin.com/in/omerfarukinan`
- **GitHub:** `https://github.com/omerinan54`
