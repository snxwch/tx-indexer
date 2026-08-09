# tx-indexer

> Lightweight Solana transaction indexer with a REST query API and PostgreSQL storage.

[![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)](https://python.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://postgresql.org)
[![asyncpg](https://img.shields.io/badge/asyncpg-latest-informational)](https://magicstack.github.io/asyncpg/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Overview

Subscribes to Solana account or program logs via RPC, parses incoming transactions, and stores them in PostgreSQL with structured fields. Exposes a query API so you can filter transactions by program ID, account, instruction type, or time range without hitting RPC on every request.

Designed to be simple and self-hosted. No Kafka, no heavy infrastructure. Just Python, asyncpg, and Postgres.

## Use Cases

- Index all transactions for a specific program or account
- Build historical trade data for a DEX
- Track token transfers for a set of wallets
- Power analytics dashboards without hammering RPC

## Features

- Subscribes to Solana `logsSubscribe` and `accountSubscribe` via WebSocket
- Parses and stores transactions with structured metadata
- Handles gaps with backfill from `getSignaturesForAddress`
- REST API built with FastAPI for querying stored data
- Supports multiple simultaneous subscriptions
- Prometheus metrics for monitoring lag and throughput

## Installation

```bash
git clone https://github.com/snxwch/tx-indexer.git
cd tx-indexer
pip install -r requirements.txt
cp .env.example .env

# Run migrations
python -m alembic upgrade head

# Start indexer
python indexer.py

# Start API (separate process)
uvicorn api.main:app --port 8001
```

## Configuration

```env
SOLANA_WS_URL=wss://api.mainnet-beta.solana.com
DATABASE_URL=postgresql+asyncpg://user:pass@localhost/txindexer
PROGRAMS_TO_INDEX=JUP6LkbZbjS1jKKwapdHNy74zcZ3tLUZoi5QDFbjuDo,dRiftyHA39MWEi3m9aunc5MzRF1JYuBsbn6VPcn33UH
BACKFILL_LIMIT=1000
```

## API

```
GET /transactions?program=JUP6...&limit=100
GET /transactions?account=ABC...&since=2024-01-01T00:00:00Z
GET /transactions/{signature}
GET /stats
```

## Schema

```sql
CREATE TABLE transactions (
    signature   TEXT PRIMARY KEY,
    slot        BIGINT,
    block_time  TIMESTAMPTZ,
    program_id  TEXT,
    accounts    TEXT[],
    instruction TEXT,
    status      TEXT,
    fee         BIGINT,
    raw         JSONB
);
```
