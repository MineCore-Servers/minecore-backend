# Minecraft Server Setup

## Общая информация

Основной хост: Lenovo B590 (Ubuntu Server).

Текущая конфигурация серверов:

| Параметр | Значение |
|---|---|
| Minecraft Version | `1.21.11` |
| Java | `21` |
| Server Type | Fabric |
| Fabric Loader | `0.19.3` |
| Fabric Installer | `1.1.1` |
| View Distance | `20` |
| Simulation Distance | `6` |
| Max Players | `5` |
| Online Mode | `false` |
| Minecraft Port | `25565` |
| Initial Heap | `1G` |
| Maximum Heap | `2G` |

Корневая директория:

```text
/opt/minecraft/servers/
```

Каждый сервер должен иметь собственную директорию с данными и резервными копиями:

```text
servers/
└── server-name/
    ├── data/
    └── backups/
```

---

## 1. Native server

Сервер запускается непосредственно через Java, без Docker.

### 1.1. Создание директорий

Создать директорию нового сервера:

```bash
sudo mkdir -p /opt/minecraft/servers/server-name/{data,backups}
```

Назначить владельца:

```bash
sudo chown -R minecraft:minecraft \
  /opt/minecraft/servers/server-name
```

Вместо `server-name` использовать уникальное имя сервера.

### 1.2. Установка Fabric

Перейти во временную директорию:

```bash
cd /tmp
```

Скачать Fabric Installer:

```bash
wget https://maven.fabricmc.net/net/fabricmc/fabric-installer/1.1.1/fabric-installer-1.1.1.jar
```

Запустить установщик от имени пользователя `minecraft`:

```bash
sudo -u minecraft java -jar /tmp/fabric-installer-1.1.1.jar \
  server \
  -dir /opt/minecraft/servers/server-name/data \
  -mcversion 1.21.11 \
  -loader 0.19.3 \
  -downloadMinecraft
```

Установщик скачает необходимые файлы и создаст структуру сервера, включая:

- `fabric-server-launch.jar`
- `server.jar`
- `libraries/`

### 1.3. Принятие EULA

```bash
sudo -u minecraft bash -c \
  'echo "eula=true" > /opt/minecraft/servers/server-name/data/eula.txt'
```

### 1.4. Первоначальный запуск

Переключиться на пользователя `minecraft`:

```bash
sudo -u minecraft bash
```

Перейти в директорию сервера:

```bash
cd /opt/minecraft/servers/server-name/data
```

Запустить сервер:

```bash
java -Xms1G -Xmx2G -jar fabric-server-launch.jar nogui
```

При первом запуске Minecraft создаст стандартные конфигурационные файлы и мир.

Дождаться сообщения:

```text
Done (...)! For help, type "help"
```

### 1.5. Настройка server.properties

Остановить сервер:

```text
stop
```

Открыть конфигурацию:

```bash
nano /opt/minecraft/servers/server-name/data/server.properties
```

Основные параметры:

```properties
server-port=25565
max-players=5
online-mode=false
view-distance=20
simulation-distance=6
```

Сохранить файл: `Ctrl+O`, `Enter`, `Ctrl+X`.

**Важно:** если на хосте уже работает другой сервер на порту `25565`, необходимо выбрать другой свободный порт.

### 1.6. Готово

Сервер установлен и первоначально настроен.

Для дальнейшего управления использовать инструкции из `server-management.md`.

---

## 2. Docker server

Сервер запускается внутри Docker-контейнера.

Данные мира хранятся на хосте в bind mount, поэтому удаление контейнера не удаляет сам мир.

### 2.1. Создание директорий

```bash
sudo mkdir -p /opt/minecraft/servers/server-name/{data,backups}
```

Назначить владельца:

```bash
sudo chown -R minecraft:minecraft \
  /opt/minecraft/servers/server-name
```

### 2.2. Загрузка Docker image

Используется официальный образ проекта itzg/minecraft-server:

```bash
sudo docker pull itzg/minecraft-server:java21
```

### 2.3. Создание и запуск контейнера

```bash
sudo docker run -d \
  --name mc-server-name \
  -p 25565:25565 \
  -e EULA=TRUE \
  -e TYPE=FABRIC \
  -e VERSION=1.21.11 \
  -e FABRIC_LOADER_VERSION=0.19.3 \
  -e FABRIC_LAUNCHER_VERSION=1.1.1 \
  -e UID=105 \
  -e GID=108 \
  -e INIT_MEMORY=1G \
  -e MEMORY=2G \
  -e VIEW_DISTANCE=20 \
  -e SIMULATION_DISTANCE=6 \
  -e MAX_PLAYERS=5 \
  -e ONLINE_MODE=FALSE \
  -v /opt/minecraft/servers/server-name/data:/data \
  itzg/minecraft-server:java21
```

Заменить `server-name` на уникальное имя сервера.

`mc-server-name` — имя Docker-контейнера. Оно должно быть уникальным.

Если порт `25565` уже занят, изменить левую часть параметра `-p`, например:

```bash
-p 25566:25565
```

В таком случае игроки подключаются к порту `25566` на хосте.

### 2.4. Проверка запуска

Просмотреть логи:

```bash
sudo docker logs -f mc-server-name
```

Дождаться сообщения:

```text
Done (...)! For help, type "help"
```

Выйти из просмотра логов можно через `Ctrl+C`. Контейнер продолжит работать.

### 2.5. Настройка server.properties

После первого запуска Docker создаст файл:

```text
/opt/minecraft/servers/server-name/data/server.properties
```

Остановить контейнер:

```bash
sudo docker stop --timeout 120 mc-server-name
```

Открыть конфигурацию:

```bash
sudo nano /opt/minecraft/servers/server-name/data/server.properties
```

Основные параметры:

```properties
server-port=25565
max-players=5
online-mode=false
view-distance=20
simulation-distance=6
```

Сохранить изменения и запустить контейнер:

```bash
sudo docker start mc-server-name
```

### 2.6. Готово

Сервер создан и настроен.

Для дальнейшего управления использовать инструкции из `server-management.md`.

---

## 3. Важные замечания

### Имена серверов

Каждый сервер должен иметь:
- Уникальное имя директории.
- Уникальное имя Docker-контейнера (для Docker).
- Собственную директорию `data`.
- Собственную директорию `backups`.

### Порты

На одном хосте каждый одновременно работающий Minecraft-сервер должен использовать отдельный порт.

Пример:

| Сервер | Порт |
|---|---:|
| Server 1 | `25565` |
| Server 2 | `25566` |
| Server 3 | `25567` |

### Java и память

Native использует JVM-параметры:

```bash
-Xms1G -Xmx2G
```

Docker использует:

```bash
-e INIT_MEMORY=1G
-e MEMORY=2G
```

Оба варианта имеют одинаковые начальный и максимальный размеры Java heap.

### Online mode

При `online-mode=false` сервер не проверяет подлинность аккаунтов Minecraft. Это позволяет подключаться как лицензированным, так и нелицензированным клиентам, но создаёт риск подмены имени игрока.

### Резервные копии

Перед переносом, копированием или изменением файлов мира необходимо штатно остановить сервер.

Не следует одновременно запускать два экземпляра сервера с одной директорией `data`.