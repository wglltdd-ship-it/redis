# Quickstart

## Run the server

```bash
make && src/redis-server
```

Use a config file:

```bash
src/redis-server redis.conf
```

## Connect with CLI

```bash
src/redis-cli PING
```

## Basic usage

```bash
src/redis-cli SET mykey "Hello"
src/redis-cli GET mykey
```
