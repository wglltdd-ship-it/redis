# Modules

- Build and load modules with `loadmodule` in `redis.conf` or `--loadmodule`.
- The Module C API is documented in `modules/api.md`.

Example load:

```bash
src/redis-server --loadmodule ./mymodule.so
```
