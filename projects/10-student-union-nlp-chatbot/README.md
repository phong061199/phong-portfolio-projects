# 10. Student Union NLP Chatbot (Chatbot AI Đoàn Hội)

> **Category:** AI · Running · **Languages:** `Python (FastAPI)` · **Runtime:** FastAPI · Uvicorn · ML Pipeline

## Overview
- **EN:** Closed-domain Q&A chatbot built with Python, FastAPI, and Uvicorn, implementing a multi-stage NLP pipeline for accurate answers over student union regulations and FAQs.
- **VI:** Hệ thống chatbot hỏi đáp quy chế và thông tin Đoàn Hội xây dựng trên Python + FastAPI + Uvicorn, ứng dụng pipeline NLP nhiều tầng để đảm bảo độ chính xác cao trên dữ liệu miền đóng.

## Architecture & Execution Flow

```mermaid
flowchart LR
    A["User Question"] -->|"FastAPI Endpoint"| B["TF-IDF / n-gram Retriever"]
    B -->|"Top Passages"| C["BERT Extractive Reader (SQuAD)"]
    C -->|"Candidate Answers"| D["GBDT Re-ranker"]
    D -->|"Answer / Log Unanswered"| E["User Response & Log DB"]
```

## Key Features & Modules
### English
- 3-stage NLP pipeline: TF-IDF/n-gram retrieval, BERT extractive QA (SQuAD), and GBDT re-ranker.
- FastAPI + Uvicorn REST backend for student union FAQ retrieval.
- Unanswered query logging for continuous dataset curation.

### Tiếng Việt
- Pipeline 3 tầng: TF-IDF/n-gram retrieval -> BERT extractive QA (SQuAD) -> GBDT re-ranker.
- API FastAPI tốc độ cao phục vụ web widget hỏi đáp quy chế, hoạt động Đoàn Hội.
- Hệ thống log câu hỏi chưa có đáp án để quản trị viên bổ sung dữ liệu huấn luyện.

## Tech Stack
`Python`, `FastAPI`, `BERT / GBDT`, `scikit-learn`

---
*Part of [Trương Quốc Phong's IT & Automation Portfolio](../../README.md).*
