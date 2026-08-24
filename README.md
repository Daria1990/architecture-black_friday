# Проектная работа 4 спринта

- `mongo-sharding/` — задание 2
- `mongo-sharding-repl/` — задание 3
- `sharding-repl-cache/` — задание 4, **используется для проверки**
- `architecture.drawio` — схемы (задания 1, 5, 6)

## Запуск

```shell
cd sharding-repl-cache
docker compose up -d
```

Инициализация кластера и заполнение БД — по шагам в [sharding-repl-cache/README.md](sharding-repl-cache/README.md).

## Проверка

http://localhost:8080 — JSON с `mongo_topology_type: Sharded`, `shards` (2 шарда по 3 реплики), `collections.helloDoc.documents_count: 1000`, `cache_enabled: true`.
