[🇹🇷 Türkçe](README.md) | 🇬🇧 English

# Social Media and Content Automation

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![aiohttp](https://img.shields.io/badge/aiohttp-2C5BB4?style=for-the-badge&logo=aiohttp&logoColor=white) ![aiogram](https://img.shields.io/badge/aiogram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white) ![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=for-the-badge&logo=anthropic&logoColor=white) ![Google Drive API](https://img.shields.io/badge/Google_Drive_API-4285F4?style=for-the-badge&logo=googledrive&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white) 

## 📌 Overview

A **family of services** that automate social media and content work: API integrations, a messaging bot, workflow automation, AI assistance and a shared panel to manage them.

## 📊 Scale

| 2 repositories | 110+ Python files | 40+ test files | Containerized services |
| :---: | :---: | :---: | :---: |

## 📈 Development statistics

| 19 pull requests | 24 branches |
| :---: | :---: |

## 🧩 Services

| Service | Responsibility | Technology |
| --- | --- | --- |
| Social media service | Platform integration and reporting | Python, aiohttp |
| Content bot | Content flow through messaging | aiogram, SQLite, Google Drive API |
| Management panel | Shared interface for the services | Python, aiohttp |
| Automation | Workflows | n8n |
| Integration service | Connection to Google services | Python, aiohttp |

## 🛠️ Tech stack

| Area | Tools |
| --- | --- |
| Services | Python, aiohttp, aiogram |
| AI | Claude API (Anthropic SDK) |
| Image processing | OpenCV, Pillow, NumPy |
| Reporting | openpyxl, python-docx, ReportLab, Matplotlib |
| Data and security | SQLite, cryptography |
| Integrations | Google Drive API, OAuth, Telegram Bot API, n8n |
| Testing and delivery | pytest, Docker, Docker Compose, GitHub Actions |

## ⚙️ Engineering approach

- Independent services shipped as containers
- Integration-heavy design with asynchronous Python
- Automated releases with versioned images
- Automated tests

## 🔄 Development and release process

```mermaid
flowchart LR
    A[Issue] --> B[Development] --> C[Pull request] --> D[Review and testing] --> E[Staging] --> F[Production]
```

| Stage | What happens |
| --- | --- |
| Planning | Work is defined and an issue is opened |
| Development | The change is made on a separate branch |
| Quality control | The pull request is tested |
| Staging | The change is verified in a production-like environment |
| Production | The approved version is released |

## 👤 My role: Technical Team Lead

I managed the flow from defining the work to putting it live:

- **Planning:** Turning needs into issues
- **Quality control:** Testing pull requests
- **Staging releases:** Deploying changes to staging and verifying them
- **Production releases:** Shipping approved versions

---

> 🔒 This is a private codebase. Source code, business logic and client information are not shared.
