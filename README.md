## Описание

Данное решение обеспечивает автоматическое развертывание ClickHouse в Docker с настройкой:
- Версии ClickHouse
- Пользователей с паролями
- Параметров подключения

## Требования

- **Docker** - для запуска контейнера

## Файлы проекта

### 1. Файл `.env` - параметры развертывания

```env
CLICKHOUSE_VERSION=23.3
HTTP_PORT=8123
TCP_PORT=9000
ADMIN_PASSWORD=StrongAdmin123!
USER_PASSWORD=user123
```

### 2. Файл `config/users.xml` - конфигурация пользователей
 ```<?xml version="1.0"?>
<clickhouse>
    <users>
        <admin>
            <password>StrongAdmin123!</password>
            <networks><ip>::/0</ip></networks>
        </admin>
        <user>
            <password>user123</password>
            <networks><ip>::/0</ip></networks>
        </user>
    </users>
</clickhouse>
```

## Параметры конфигурации

| Заголовок 1 | Заголовок 2 | Заголовок 2 |
| ----------- | ----------- | ----------- |
| CLICKHOUSE_VERSION	|23.3|	Версия ClickHouse для установки|
HTTP_PORT|8123|	Порт для HTTP подключения (веб-интерфейс, REST API)|
TCP_PORT|	9000|	Порт для TCP подключения (clickhouse-client)|
ADMIN_PASSWORD|	StrongAdmin123!|	Пароль администратора|
USER_PASSWORD|	user123|	Пароль обычного пользователя

## Установка

### Создание директории
```bash
mkdir -p clickhouse-docker/config
cd clickhouse-docker
```
### Создание файла config/users.xml
```bash
cat > config/users.xml << 'EOF'
<?xml version="1.0"?>
<clickhouse>
    <users>
        <admin>
            <password>StrongAdmin123!</password>
            <networks><ip>::/0</ip></networks>
        </admin>
        <user>
            <password>user123</password>
            <networks><ip>::/0</ip></networks>
        </user>
    </users>
</clickhouse>
EOF
```
### Запуск ClickHouse
```bash
source .env
docker run -d \
  --name clickhouse \
  -p ${HTTP_PORT}:8123 \
  -p ${TCP_PORT}:9000 \
  -v $(pwd)/config/users.xml:/etc/clickhouse-server/users.d/users.xml \
  clickhouse/clickhouse-server:${CLICKHOUSE_VERSION}
```
## Проверка HTTP подключения
```bash
curl -u admin:StrongAdmin123! "http://localhost:8123/?query=SELECT%201"
```



