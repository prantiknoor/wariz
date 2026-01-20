# Architecture

## System Overview

> High-level description of the system

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Telegram Bot  │────▶│   Bot Server    │────▶│  Codeforces API │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                               │
                               ▼
                        ┌─────────────────┐
                        │    Database     │
                        └─────────────────┘
```

## Tech Stack Decisions

| Component | Choice | Rationale |
|-----------|--------|-----------|
| Language | <!-- e.g., Python/Go/Node --> | <!-- Why? --> |
| Bot Framework | <!-- e.g., python-telegram-bot --> | <!-- Why? --> |
| Database | <!-- e.g., SQLite/PostgreSQL --> | <!-- Why? --> |
| Hosting | <!-- e.g., VPS/Railway/Fly.io --> | <!-- Why? --> |
| Scheduler | <!-- e.g., APScheduler/Cron --> | <!-- Why? --> |

## Core Components

### 1. Bot Handler
> Handles Telegram commands and messages

### 2. Codeforces Client
> Fetches data from Codeforces API

### 3. Scheduler
> Runs periodic tasks (contest checks, notifications)

### 4. Data Store
> Manages groups, members, and settings

## Data Models

### Group
```
- id
- telegram_chat_id
- name
- created_at
```

### Member
```
- id
- group_id
- telegram_user_id
- codeforces_handle
- added_at
```

## API Endpoints (Codeforces)

| Endpoint | Purpose |
|----------|---------|
| `contest.list` | Get upcoming contests |
| `contest.standings` | Get contest standings |
| `user.info` | Get user rating |
| `user.rating` | Get rating history |

## Deployment Strategy

> How will the bot be deployed and run?

---

*Last updated: YYYY-MM-DD*
