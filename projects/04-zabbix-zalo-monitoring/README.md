# 04. Infrastructure monitoring (Giám sát hạ tầng)

> **Category:** Monitor · Running · **Languages:** `SQL`, `Bash / Python`, `YAML` · **Runtime:** Docker Compose · Zabbix Server · MySQL 8.0

## Overview
- **EN:** Self-hosted Docker Compose monitoring stack featuring Zabbix Server, Web frontend, and memory-tuned MySQL 8.0, wired with custom alertscripts and externalscripts for real-time Zalo incident notifications.
- **VI:** Hệ thống giám sát hạ tầng IT tự host trên Docker Compose gồm Zabbix Server, Web UI và MySQL 8.0 được tinh chỉnh giới hạn RAM/InnoDB, kết hợp các custom alertscripts và externalscripts gửi cảnh báo sự cố trực tiếp về Zalo.

## Preview

![Infrastructure monitoring](../../assets/monitor-zabbix.png)

## Architecture & Execution Flow

```mermaid
flowchart LR
    A["Windows Hosts / Servers"] -->|"Zabbix Agent Metrics"| B["Zabbix Server (Docker)"]
    B <-->|"Store History"| C["MySQL 8.0 (Tuned InnoDB)"]
    B -->|"Trigger CPU / RAM > 80%"| D["Custom Alertscript"]
    D -->|"Instant Alert"| E["Zalo Bot Notification"]
```

## Key Features & Modules
### English
- Zabbix Server, Web UI, and memory-tuned MySQL 8.0 orchestrated via Docker Compose.
- Custom alertscripts pushing instant Zalo Bot notifications on CPU/RAM spikes.
- External monitoring scripts checking Windows hosts and network service uptime.

### Tiếng Việt
- Zabbix Server + Web UI + MySQL 8.0 tinh chỉnh giới hạn RAM và InnoDB buffer pool.
- Custom alertscripts tích hợp Zalo Bot API bắn cảnh báo tức thời khi CPU/RAM > 80%.
- Custom externalscripts kiểm tra tình trạng dịch vụ và thiết bị Windows/mạng nội bộ.

## Tech Stack
`Zabbix`, `MySQL 8`, `Docker`, `Zalo Bot`

---
*Part of [Trương Quốc Phong's IT & Automation Portfolio](../../README.md).*
