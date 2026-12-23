# Minecraft Server Management

## Общая информация

Основной хост: Lenovo B590 (Ubuntu Server).

Текущая тестовая конфигурация:
- Minecraft: `1.21.11`
- Java: `21`
- Fabric Loader: `0.19.3`
- View distance: `20`
- Simulation distance: `6`
- Max players: `5`
- Online mode: `false`
- Port: `25565`

Корневая директория серверов:

```text
/opt/minecraft/servers/
```

Структура:

```text
servers/
├── native-test/
│   ├── data/
│   └── backups/
└── docker-test/
    ├── data/
    └── backups/
```

---

## 1. Native server

### Запуск

Переключиться на системного пользователя `minecraft`:

```bash
sudo -u minecraft bash
```

Перейти в директорию сервера:

```bash
cd /opt/minecraft/servers/native-test/data
```

Запустить:

```bash
java -Xms1G -Xmx2G -jar fabric-server-launch.jar nogui
```

### Консоль

После запуска команды сервер работает в текущем терминале.

Можно вводить Minecraft-команды напрямую:

```text
list
tps
say Server is running!
save-all
```

### Остановка

Ввести в консоли:

```text
stop
```

Дождаться завершения сохранения мира. Не завершать процесс принудительно во время сохранения.

После остановки вернуться к обычному пользователю:

```bash
exit
```

### Проверка процесса

```bash
pgrep -af 'fabric-server-launch.jar'
```

Если команда ничего не вывела — процесс сервера не найден.

---

## 2. Docker server

### Запуск существующего контейнера

```bash
sudo docker start mc-docker-test
```

### Проверка статуса

```bash
sudo docker ps -a
```

### Просмотр логов

```bash
sudo docker logs mc-docker-test
```

Следить за логами в реальном времени:

```bash
sudo docker logs -f mc-docker-test
```

Выйти из просмотра логов: `Ctrl+C`. Контейнер продолжит работать.

### Подключение к консоли

```bash
sudo docker attach mc-docker-test
```

Теперь можно вводить Minecraft-команды так же, как в Native-консоли.

Чтобы отсоединиться от консоли, не останавливая сервер:

1. Нажать `Ctrl+P`.
2. Затем нажать `Ctrl+Q`.

**Важно:** не используй `Ctrl+C` для выхода из `docker attach`, если хочешь оставить сервер работающим.

### Отправка отдельной команды без подключения к консоли

```bash
sudo docker exec -i mc-docker-test rcon-cli list
```

Например, сохранить мир:

```bash
sudo docker exec -i mc-docker-test rcon-cli save-all
```

### Остановка

```bash
sudo docker stop --timeout 120 mc-docker-test
```

Docker отправит сигнал остановки и даст серверу время сохранить мир.

### Удаление контейнера

```bash
sudo docker rm mc-docker-test
```

**Внимание:** удаляется контейнер, но не данные мира, поскольку они хранятся в bind mount:

```text
/opt/minecraft/servers/docker-test/data/
```

---

## 3. Общие команды диагностики

### Использование оперативной памяти

```bash
free -h
```

### Процессы и нагрузка CPU/RAM

```bash
htop
```

### Статистика Docker-контейнера

```bash
sudo docker stats mc-docker-test
```

### Проверка занятого порта Minecraft

```bash
sudo ss -ltnp | grep 25565
```

### Размер мира

```bash
sudo du -sh /opt/minecraft/servers/native-test/data/world
```

### Количество файлов регионов

```bash
sudo find /opt/minecraft/servers/native-test/data/world \
  -type f -name '*.mca' | wc -l
```

---

## 4. Важные замечания

- Не запускать Native и Docker варианты одновременно: они используют один порт `25565`.
- Перед копированием или переносом мира останавливать сервер.
- Не удалять директории `data`, если требуется сохранить мир.
- Для штатного завершения Native использовать `stop`, для Docker — `docker stop`.
- При `online-mode=false` сервер не проверяет подлинность аккаунтов Minecraft. Возможна подмена имени игрока.