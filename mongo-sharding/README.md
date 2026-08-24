# mongo-sharding

Шардированный кластер MongoDB: `configSrv` + два шарда (`shard1`, `shard2`) + роутер `mongos_router`. Приложение `pymongo_api` подключается к `mongos_router`.

> Команды ниже используют `mongosh --eval "..."` — работают одинаково в bash, PowerShell и Git Bash.

## Как запустить

### 1. Поднять контейнеры

```shell
docker compose up -d
```

### 2. Инициализировать replica set конфиг-сервера

```shell
docker compose exec -T configSrv mongosh --port 27019 --quiet --eval "rs.initiate({_id:'config_server',configsvr:true,members:[{_id:0,host:'configSrv:27019'}]})"
```

### 3. Инициализировать replica set каждого шарда

```shell
docker compose exec -T shard1 mongosh --port 27018 --quiet --eval "rs.initiate({_id:'shard1',members:[{_id:0,host:'shard1:27018'}]})"
```

```shell
docker compose exec -T shard2 mongosh --port 27018 --quiet --eval "rs.initiate({_id:'shard2',members:[{_id:0,host:'shard2:27018'}]})"
```

### 4. Добавить шарды в кластер и включить шардирование коллекции

```shell
docker compose exec -T mongos_router mongosh --port 27017 --quiet --eval "sh.addShard('shard1/shard1:27018'); sh.addShard('shard2/shard2:27018'); sh.enableSharding('somedb'); sh.shardCollection('somedb.helloDoc', {name: 'hashed'})"
```

### 5. Заполнить коллекцию 1000 документов через `mongos_router`

```shell
docker compose exec -T mongos_router mongosh --port 27017 --quiet --eval "for (var i = 0; i < 1000; i++) db.getSiblingDB('somedb').helloDoc.insertOne({age: i, name: 'ly' + i})"
```

## Как проверить

### Приложение

Откройте http://localhost:8080 — в ответе должно быть:
- `mongo_topology_type: Sharded`
- `mongo_is_mongos: true`
- список шардов в поле `shards`
- `collections.helloDoc.documents_count`: `1000`

### Общее количество документов

```shell
docker compose exec -T mongos_router mongosh --port 27017 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```

### Количество документов в каждом шарде

```shell
docker compose exec -T shard1 mongosh --port 27018 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```

```shell
docker compose exec -T shard2 mongosh --port 27018 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```

Сумма по шардам должна быть равна 1000.
