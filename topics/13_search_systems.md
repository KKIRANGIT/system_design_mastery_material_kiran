# 13 - Search Systems

## 1️⃣ Big Picture

Search systems help users find relevant content quickly using indexing instead of scanning databases.

## 2️⃣ Fundamentals

Think of search index like the index page of a book. You don’t read every page; you jump directly to matching words.

## 3️⃣ Architecture Diagram

```text
Write Path:
Service -> DB
        -> Event -> Indexer -> Search Index

Read Path:
User -> Search API -> Search Index -> Results
```

## 4️⃣ Component Breakdown

- Inverted index: term -> list of documents.
- Analyzer: tokenizes and normalizes text.
- Ranking: orders results by relevance.
- Shards: split index.
- Replicas: scale reads and availability.

## 5️⃣ Data Flow / Request Flow

Data is written to main DB. An event triggers indexer. Indexer updates search engine. Search requests query search index, not DB.

## 6️⃣ Scaling & Performance

- Use async indexing for write performance.
- Use replicas for query throughput.
- Use sharding for large indexes.
- Cache popular search queries.

## 7️⃣ Trade-offs & Design Decisions

- Search index may be eventually consistent with DB.
- More ranking features improve relevance but increase complexity.
- Elasticsearch/OpenSearch is powerful but needs tuning.

## 8️⃣ Real-World Scenarios

- Product updated in DB but search result still old until index refresh.
- Large query traffic requires query cache.
- Bad analyzer leads poor results.

## 9️⃣ Interview Perspective

Interviewers ask autocomplete, inverted index, async indexing, search consistency. Common mistake: using SQL LIKE for large-scale search.

## 🔟 Quick Revision Notes

- Search uses inverted index.
- DB is source of truth.
- Search index is derived/read model.
- Async indexing gives eventual consistency.
