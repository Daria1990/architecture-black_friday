# mongo-sharding-repl

Шардированный кластер MongoDB с репликацией: `configSrv` + два шарда, у каждого по 3 реплики (`shard1-1/2/3`, `shard2-1/2/3`) + роутер `mongos_router`. Приложение `pymongo_api` подключается к `mongos_router`.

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

### 3. Инициализировать replica set для шарда `shard1` (3 реплики)

Команду выполняем на первом узле — он станет `primary`, остальные подтянутся как `secondary`.

```shell
docker compose exec -T shard1-1 mongosh --port 27018 --quiet --eval "rs.initiate({_id:'shard1',members:[{_id:0,host:'shard1-1:27018'},{_id:1,host:'shard1-2:27018'},{_id:2,host:'shard1-3:27018'}]})"
```

### 4. Инициализировать replica set для шарда `shard2` (3 реплики)

```shell
docker compose exec -T shard2-1 mongosh --port 27018 --quiet --eval "rs.initiate({_id:'shard2',members:[{_id:0,host:'shard2-1:27018'},{_id:1,host:'shard2-2:27018'},{_id:2,host:'shard2-3:27018'}]})"
```

### 5. Добавить шарды в кластер и включить шардирование коллекции

В строке подключения к каждому шарду перечисляем все его реплики.

```shell
docker compose exec -T mongos_router mongosh --port 27017 --quiet --eval "sh.addShard('shard1/shard1-1:27018,shard1-2:27018,shard1-3:27018'); sh.addShard('shard2/shard2-1:27018,shard2-2:27018,shard2-3:27018'); sh.enableSharding('somedb'); sh.shardCollection('somedb.helloDoc', {name: 'hashed'})"
```

### 6. Заполнить коллекцию 1000 документов через `mongos_router`

```shell
docker compose exec -T mongos_router mongosh --port 27017 --quiet --eval "for (var i = 0; i < 1000; i++) db.getSiblingDB('somedb').helloDoc.insertOne({age: i, name: 'ly' + i})"
```

## Как проверить

### Приложение

Откройте http://localhost:8080 — в ответе должно быть:
- `mongo_topology_type: Sharded`
- `mongo_is_mongos: true`
- в поле `shards` для каждого шарда указана строка вида `shard1/shard1-1:27018,shard1-2:27018,shard1-3:27018` — то есть по 3 реплики на шард
- `collections.helloDoc.documents_count`: `1000`

### Общее количество документов

```shell
docker compose exec -T mongos_router mongosh --port 27017 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```

### Количество документов в каждом шарде

```shell
docker compose exec -T shard1-1 mongosh --port 27018 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```

```shell
docker compose exec -T shard2-1 mongosh --port 27018 --quiet --eval "db.getSiblingDB('somedb').helloDoc.countDocuments()"
```

Сумма по шардам должна быть равна 1000.

### Статус replica set (кто primary, кто secondary)

```shell
docker compose exec -T shard1-1 mongosh --port 27018 --quiet --eval "rs.status().members.forEach(m => print(m.name, m.stateStr))"
```

```shell
docker compose exec -T shard2-1 mongosh --port 27018 --quiet --eval "rs.status().members.forEach(m => print(m.name, m.stateStr))"
```

Ожидается по 1 `PRIMARY` и 2 `SECONDARY` в каждом replica set.
