# Capacity Estimation Cheat Sheet

## Core Formulas

```text
Requests per day = DAU × requests/user/day
Average QPS = requests per day / 86400
Peak QPS = average QPS × peak factor
Storage/day = writes/day × average record size
Bandwidth/sec = QPS × average payload size
```

## Quick Conversion

```text
1 KB × 1M = ~1 GB
1 MB × 1M = ~1 TB
1 day = 86,400 seconds
1 month = ~30 days
1 year = ~365 days
```

## Example: Chat Messages

```text
DAU = 10M
Messages/user/day = 50
Messages/day = 500M
Average QPS = 500M / 86400 = ~5.8K/s
Peak QPS = 5x = ~29K/s
Message size = 1 KB
Storage/day = 500GB/day
Storage/year = ~182TB/year before replication
```

## Example: URL Shortener

```text
Create short URL QPS = low write
Redirect QPS = high read
Read:Write ratio may be 100:1 or higher
Cache popular short code mappings
```

## Interview Tip

Do not overcalculate. Show approximate thinking.

```text
I will use rough numbers to guide architecture decisions rather than exact math.
```
