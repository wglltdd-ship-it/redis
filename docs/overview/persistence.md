# Persistence

Redis supports RDB snapshots and AOF.

- RDB: periodic snapshots via `save` options.
- AOF: append-only log via `appendonly yes`.

Basic commands:

```bash
src/redis-cli BGSAVE
src/redis-cli BGREWRITEAOF
```
