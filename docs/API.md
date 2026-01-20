# Bot Commands & API

## Telegram Bot Commands

### General Commands

| Command | Description | Example |
|---------|-------------|---------|
| `/start` | Initialize bot in chat | `/start` |
| `/help` | Show available commands | `/help` |

### Contest Commands

| Command | Description | Example |
|---------|-------------|---------|
| `/upcoming` | List upcoming contests | `/upcoming` |
| `/standings <contest_id>` | Show group standings | `/standings 1234` |

### Group Commands

| Command | Description | Example |
|---------|-------------|---------|
| `/addmember <handle>` | Add CF handle to group | `/addmember tourist` |
| `/removemember <handle>` | Remove member | `/removemember tourist` |
| `/members` | List all members | `/members` |

### Rating Commands

| Command | Description | Example |
|---------|-------------|---------|
| `/ratings` | Show all member ratings | `/ratings` |
| `/changes <contest_id>` | Rating changes after contest | `/changes 1234` |

## Response Formats

### Upcoming Contests
```
📅 Upcoming Contests

1. Codeforces Round #XXX
   🕐 Starts: 2024-01-20 19:35 UTC
   ⏱️ Duration: 2 hours
   
2. Educational Round #XXX
   🕐 Starts: 2024-01-22 14:35 UTC
   ⏱️ Duration: 2 hours
```

### Standings
```
🏆 Standings - Round #XXX

Rank | Handle    | Solved | Penalty
-----|-----------|--------|--------
1    | tourist   | 6/6    | 120
2    | user123   | 5/6    | 180
```

---

*Last updated: YYYY-MM-DD*
