# 💼 就業市場分析專案（Job Market Analysis）

這是一個針對台灣主流求職平台的就業市場數據分析專案，透過**分散式爬蟲架構**與**自動化排程**，定期收集並儲存職缺資訊，進一步進行統計與視覺化，協助洞察市場趨勢與技能需求。

---

## 📌 主要功能

- 🕷️ **定期爬取**主流求職平台職缺資料  
  - 支援平台：104、1111、人力銀行（Yes123）、LinkedIn、Yourator
- 🧱 **使用 Docker 架構部署**，方便維護與擴展
- 🧵 **分散式爬蟲架構**（RabbitMQ / Celery 等）
- 🌀 **Airflow 自動排程與監控 DAG 任務**
- 🗃️ **儲存至資料庫**（MySQL/PhpMyAdmin）
- 📊 **視覺化分析**：技能需求、熱門職缺、薪資分佈等

---

## 📁 專案子模組（Repositories）

| Repo 名稱           | 說明                                   |
|---------------------|----------------------------------------|
| `crawler-v2`       | 爬蟲核心，包含多平台資料抓取邏輯       |
| `docs`      | 各專案項目說明文件       |
| `database`            | 資料庫 schema 設計與初始化腳本         |
| `dataflow`       | Airflow DAG 設定與排程監控              |
| `visualization`     | 前端視覺化分析頁面|
| `services`         | Docker Compose 環境建置與整體部署       |

> 📌 所有模組皆可透過 Docker 快速啟動與整合。

---

## 🚀 快速啟動（Getting Started）

詳細安裝與啟動請見 docs repo 的 `README.md`。

---

## 🔍 資料應用範例

- 不同地區職缺分布與變化趨勢  
- 熱門技能出現頻率統計  
- 各平台職缺數量比較  
- 薪資範圍與職務需求分析

---

## 🛠️ 使用技術（部分）

- Python, FastAPI, Airflow, MySQL, RabbitMQ
- Streamlit / Plotly（視覺化）
- Docker Swarm
