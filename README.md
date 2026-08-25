# Проектная работа 4 спринта

- `mongo-sharding/` — задание 2
- `mongo-sharding-repl/` — задание 3
- `sharding-repl-cache/` — задание 4, **используется для проверки**
- `architecture.drawio` — исходник схем, превью в `diagrams/`

## Схемы

### Задание 1.1 — шардирование

![Задание 1.1](diagrams/architecture-Задание%201.1.drawio.png)

### Задание 1.2 — шардирование + репликация

![Задание 1.2](diagrams/architecture-Задание%201.2.drawio.png)

### Задание 1.3 — + кеш Redis

![Задание 1.3](diagrams/architecture-Задание%201.3.drawio.png)

### Задание 5 — + API Gateway и Consul

![Задание 5](diagrams/architecture-Задание%205.drawio.png)

### Задание 6 — + CDN

![Задание 6](diagrams/architecture-Задание%206.drawio.png)

## Запуск

```shell
cd sharding-repl-cache
docker compose up -d
```

Инициализация кластера и заполнение БД — по шагам в [sharding-repl-cache/README.md](sharding-repl-cache/README.md).

## Проверка

http://localhost:8080 — JSON с `mongo_topology_type: Sharded`, `shards` (2 шарда по 3 реплики), `collections.helloDoc.documents_count: 1000`, `cache_enabled: true`.
