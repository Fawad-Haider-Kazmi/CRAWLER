# 📄 Scheduled PDF Web Crawler (Python)

A Python-based web crawler that recursively scans a website, detects Google Drive–embedded PDFs, converts them into direct download links, and downloads a limited number of PDFs per run. The crawler runs automatically using a scheduler and supports Google Colab ZIP export.

## 🚀 Features
- Recursive crawling within the same domain
- Automatic PDF downloading
- Google Drive iframe PDF support
- Scheduled execution (runs every N minutes)
- Configurable PDF download limit
- Automatic download directory creation
- ZIP export for Google Colab

## 🛠️ Tech Stack
- Python 3
- requests
- beautifulsoup4
- urllib3
- schedule

## 📁 Project Structure
.
├── crawler.py
└── README.md

## ⚙️ Installation
pip install requests beautifulsoup4 urllib3 schedule

## 🔧 Configuration
START_URL = "https://lib.zu.edu.pk/"
DOWNLOAD_DIR = "downloads"
MAX_PDFS = 5

## ▶️ How It Works
1. Starts crawling from START_URL
2. Visits internal links only
3. Detects Google Drive iframe PDFs
4. Converts them to direct download links
5. Downloads PDFs until MAX_PDFS is reached
6. Repeats automatically using a scheduler

## ⏱️ Scheduler
The crawler runs every 1 minute by default.
schedule.every(1).minutes.do(job)

## 📦 Google Colab ZIP Export
Downloaded PDFs are compressed into notes.zip and downloaded automatically.

## 📌 Notes
- Use only on websites where crawling is allowed
- Educational purposes only
- Respect robots.txt and copyright laws

## 👨‍💻 Author
Syed Fawad Haider Kazmi
