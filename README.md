🇹🇷 Türkçe | [🇬🇧 English](README.en.md)

# Sosyal Medya ve İçerik Otomasyonu

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![aiohttp](https://img.shields.io/badge/aiohttp-2C5BB4?style=for-the-badge&logo=aiohttp&logoColor=white) ![aiogram](https://img.shields.io/badge/aiogram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white) ![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=for-the-badge&logo=anthropic&logoColor=white) ![Google Drive API](https://img.shields.io/badge/Google_Drive_API-4285F4?style=for-the-badge&logo=googledrive&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) 

## 📌 Genel Bakış

Sosyal medya ve içerik işlerini otomatikleştiren **servis ailesi**: API entegrasyonları, mesajlaşma botu, iş akışı otomasyonu, yapay zeka desteği ve hepsini yöneten ortak bir panel.

## 📊 Ölçek

| 2 depo | 110+ Python dosyası | 40+ test dosyası | Container tabanlı servisler |
| :---: | :---: | :---: | :---: |

## 📈 Geliştirme İstatistikleri

| 19 pull request | 24 dal |
| :---: | :---: |

## 🧩 Servisler

| Servis | Görevi | Teknoloji |
| --- | --- | --- |
| Sosyal medya servisi | Platform entegrasyonu ve raporlama | Python, aiohttp |
| İçerik botu | Mesajlaşma üzerinden içerik akışı | aiogram, SQLite, Google Drive API |
| Yönetim paneli | Servislerin ortak arayüzü | Python, aiohttp |
| Otomasyon | İş akışları | n8n |
| Entegrasyon servisi | Google servisleri bağlantısı | Python, aiohttp |

## 🛠️ Teknoloji Yığını

| Alan | Araçlar |
| --- | --- |
| Servisler | Python, aiohttp, aiogram |
| Yapay zeka | Claude API (Anthropic SDK) |
| Görüntü işleme | OpenCV, Pillow, NumPy |
| Raporlama | openpyxl, python-docx, ReportLab, Matplotlib |
| Veri ve güvenlik | SQLite, cryptography |
| Entegrasyon | Google Drive API, OAuth, Telegram Bot API, n8n |
| Test ve dağıtım | pytest, Docker, Docker Compose, GitHub Actions |

## ⚙️ Mühendislik Yaklaşımı

- Birbirinden bağımsız çalışan, container içinde yayınlanan servisler
- Asenkron Python ile entegrasyon ağırlıklı yapı
- Sürümlenen imajlarla otomatik yayın akışı
- Otomatik testler

## 🔄 Geliştirme ve Yayın Süreci

```mermaid
flowchart LR
    A[Issue] --> B[Geliştirme] --> C[Pull request] --> D[İnceleme ve test] --> E[Staging] --> F[Production]
```

| Aşama | Yapılan iş |
| --- | --- |
| Planlama | İş tanımlanır ve issue açılır |
| Geliştirme | Değişiklik ayrı bir dalda yapılır |
| Kalite kontrol | Pull request test edilir |
| Staging | Değişiklik canlıya benzer ortamda doğrulanır |
| Production | Onaylanan sürüm yayınlanır |

## 👤 Rolüm: Teknik Ekip Lideri

Projede işin tanımlanmasından canlıya alınmasına kadarki akışı yönettim:

- **İş planlama:** İhtiyaçları issue'lara dönüştürmek
- **Kalite kontrol:** Pull request'leri test etmek
- **Staging yayınları:** Değişiklikleri staging ortamına almak ve doğrulamak
- **Production yayınları:** Onaylanan sürümleri canlıya almak

---

> 🔒 Bu proje özel bir kod tabanıdır. Kaynak kod, iş mantığı ve müşteri bilgileri paylaşılmaz.
