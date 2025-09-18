# Replication & Clustering

- Replication: configure replicas with `replicaof`.

```bash
src/redis-cli REPLICAOF 127.0.0.1 6379
```

- Sentinel and Cluster modes are available; see `sentinel.conf` and `redis.conf`.
