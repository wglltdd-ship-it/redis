# CLI Usage

- Start an interactive session:

```bash
src/redis-cli
```

- Send a single command:

```bash
src/redis-cli INCR counter
```

- Pipelining:

```bash
printf "SET a 1\nINCR a\nGET a\n" | src/redis-cli --pipe
```

- Authenticate and select DB:

```bash
src/redis-cli -a "$REDIS_PASSWORD" -n 1 PING
```
