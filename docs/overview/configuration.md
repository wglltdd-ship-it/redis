# Configuration

- Use `redis.conf` for persistent configuration.
- Override any option on the command line: `src/redis-server --port 6380`.
- Reload at runtime:

```bash
src/redis-cli CONFIG SET maxmemory 256mb
src/redis-cli CONFIG REWRITE
```
