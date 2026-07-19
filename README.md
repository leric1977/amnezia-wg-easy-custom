# AmnewziaWG Easy

You have found the easiest way to install & manage WireGuard on any Linux host!

<p align="center">
  <img src="./assets/screenshot.png" width="802" />
</p>

## Features

* All-in-one: AmneziaWG + Web UI.
* Easy installation, simple to use.
* List, create, edit, delete, enable & disable clients.
* Show a client's QR code.
* Download a client's configuration file.
* Statistics for which clients are connected.
* Tx/Rx charts for each connected client.
* Gravatar support or random avatars.
* Automatic Light / Dark Mode
* Multilanguage Support
* Traffic Stats (default off)
* One Time Links (default off)
* Client Expiry (default off)
* Prometheus metrics support

## Requirements

* A host with Docker installed.

## Installation

### 1. Install Docker

If you haven't installed Docker yet, install it by running:

```bash
curl -sSL https://get.docker.com | sh
sudo usermod -aG docker $(whoami)
exit
```

And log in again.

### 2. Run AmneziaWG Easy

To automatically install & run wg-easy, simply run:

```
  docker run -d \
  --name=amnezia-wg-easy \
  -e LANG=en \
  -e WG_HOST=<🚨YOUR_SERVER_IP> \
  -e PASSWORD_HASH=<🚨YOUR_ADMIN_PASSWORD_HASH> \
  -e PORT=51821 \
  -e WG_PORT=51820 \
  -v ~/.amnezia-wg-easy:/etc/wireguard \
  -p 51820:51820/udp \
  -p 51821:51821/tcp \
  --cap-add=NET_ADMIN \
  --cap-add=SYS_MODULE \
  --sysctl="net.ipv4.conf.all.src_valid_mark=1" \
  --sysctl="net.ipv4.ip_forward=1" \
  --device=/dev/net/tun:/dev/net/tun \
  --restart unless-stopped \
  ghcr.io/leric1977/amnezia-wg-easy-custom:latest
```

> 💡 Replace `YOUR_SERVER_IP` with your WAN IP, or a Dynamic DNS hostname.
>
> 💡 Replace `YOUR_ADMIN_PASSWORD_HASH` with a bcrypt password hash to log in on the Web UI.
> See [How_to_generate_an_bcrypt_hash.md](./How_to_generate_an_bcrypt_hash.md) for know how generate the hash.

The Web UI will now be available on `http://0.0.0.0:51821`.

The Prometheus metrics will now be available on `http://0.0.0.0:51821/metrics`. Grafana dashboard [21733](https://grafana.com/grafana/dashboards/21733-wireguard/)

> 💡 Your configuration files will be saved in `~/.amnezia-wg-easy`

## Options

These options can be configured by setting environment variables using `-e KEY="VALUE"` in the `docker run` command.

| Env                           | Default           | Example                        | Description                                                                                                                                                                                                              |
|-------------------------------|-------------------|--------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `PORT`                        | `51821`           | `6789`                         | TCP port for Web UI.                                                                                                                                                                                                     |
| `WEBUI_HOST`                  | `0.0.0.0`         | `localhost`                    | IP address web UI binds to.                                                                                                                                                                                              |
| `PASSWORD_HASH`               | -                 | `$2y$05$Ci...`                 | When set, requires a password when logging in to the Web UI. See [How to generate an bcrypt hash.md]("https://github.com/wg-easy/wg-easy/blob/master/How_to_generate_an_bcrypt_hash.md") for know how generate the hash. |
| `WG_HOST`                     | -                 | `vpn.myserver.com`             | The public hostname of your VPN server.                                                                                                                                                                                  |
| `WG_DEVICE`                   | `eth0`            | `ens6f0`                       | Ethernet device the wireguard traffic should be forwarded through.                                                                                                                                                       |
| `WG_PORT`                     | `51820`           | `12345`                        | The public UDP port of your VPN server. WireGuard will listen on that (othwise default) inside the Docker container.                                                                                                     |
| `WG_CONFIG_PORT`              | `51820`           | `12345`                        | The UDP port used on [Home Assistant Plugin](https://github.com/adriy-be/homeassistant-addons-jdeath/tree/main/wgeasy)                                                                                                   |
| `WG_MTU`                      | `null`            | `1420`                         | The MTU the clients will use. Server uses default WG MTU.                                                                                                                                                                |
| `WG_PERSISTENT_KEEPALIVE`     | `0`               | `25`                           | Value in seconds to keep the "connection" open. If this value is 0, then connections won't be kept alive.                                                                                                                |
| `WG_DEFAULT_ADDRESS`          | `10.8.0.x`        | `10.6.0.x`                     | Clients IP address range.                                                                                                                                                                                                |
| `WG_DEFAULT_DNS`              | `1.1.1.1`         | `8.8.8.8, 8.8.4.4`             | DNS server clients will use. If set to blank value, clients will not use any DNS.                                                                                                                                        |
| `WG_ALLOWED_IPS`              | `0.0.0.0/0, ::/0` | `192.168.15.0/24, 10.0.1.0/24` | Allowed IPs clients will use.                                                                                                                                                                                            |
| `WG_PRE_UP`                   | `...`             | -                              | See [config.js](https://github.com/wg-easy/wg-easy/blob/master/src/config.js#L19) for the default value.                                                                                                                 |
| `WG_POST_UP`                  | `...`             | `iptables ...`                 | See [config.js](https://github.com/wg-easy/wg-easy/blob/master/src/config.js#L20) for the default value.                                                                                                                 |
| `WG_PRE_DOWN`                 | `...`             | -                              | See [config.js](https://github.com/wg-easy/wg-easy/blob/master/src/config.js#L27) for the default value.                                                                                                                 |
| `WG_POST_DOWN`                | `...`             | `iptables ...`                 | See [config.js](https://github.com/wg-easy/wg-easy/blob/master/src/config.js#L28) for the default value.                                                                                                                 |
| `WG_ENABLE_EXPIRES_TIME`      | `false`           | `true`                         | Enable expire time for clients                                                                                                                                                                                           |
| `LANG`                        | `en`              | `de`                           | Web UI language (Supports: en, ua, ru, tr, no, pl, fr, de, ca, es, ko, vi, nl, is, pt, chs, cht, it, th, hi).                                                                                                            |
| `UI_TRAFFIC_STATS`            | `false`           | `true`                         | Enable detailed RX / TX client stats in Web UI                                                                                                                                                                           |
| `UI_CHART_TYPE`               | `0`               | `1`                            | UI_CHART_TYPE=0 # Charts disabled, UI_CHART_TYPE=1 # Line chart, UI_CHART_TYPE=2 # Area chart, UI_CHART_TYPE=3 # Bar chart                                                                                               |
| `DICEBEAR_TYPE`               | `false`           | `bottts`                       | see [dicebear types](https://www.dicebear.com/styles/)                                                                                                                                                                   |
| `USE_GRAVATAR`                | `false`           | `true`                         | Use or not GRAVATAR service                                                                                                                                                                                              |
| `WG_ENABLE_ONE_TIME_LINKS`    | `false`           | `true`                         | Enable display and generation of short one time download links (expire after 5 minutes)                                                                                                                                  |
| `MAX_AGE`                     | `0`               | `1440`                         | The maximum age of Web UI sessions in minutes. `0` means that the session will exist until the browser is closed.                                                                                                        |
| `UI_ENABLE_SORT_CLIENTS`      | `false`           | `true`                         | Enable UI sort clients by name                                                                                                                                                                                           |
| `ENABLE_PROMETHEUS_METRICS`   | `false`           | `true`                         | Enable Prometheus metrics `http://0.0.0.0:51821/metrics` and `http://0.0.0.0:51821/metrics/json`                                                                                                                         |
| `PROMETHEUS_METRICS_PASSWORD` | -                 | `$2y$05$Ci...`                 | If set, Basic Auth is required when requesting metrics. See [How to generate an bcrypt hash.md]("https://github.com/wg-easy/wg-easy/blob/master/How_to_generate_an_bcrypt_hash.md") for know how generate the hash.      |
| `JC`                          | `random`          | `5`                            | Junk packet count — number of packets with random data that are sent before the start of the session.                                                                                                                    |
| `JMIN`                        | `50`              | `25`                           | Junk packet minimum size — minimum packet size for Junk packet. That is, all randomly generated packets will have a size no smaller than Jmin.                                                                           |
| `JMAX`                        | `1000`            | `250`                          | Junk packet maximum size — maximum size for Junk packets.                                                                                                                                                                |
| `S1`                          | `random`          | `75`                           | Init packet junk size — the size of random data that will be added to the init packet, the size of which is initially fixed.                                                                                             |
| `S2`                          | `random`          | `75`                           | Response packet junk size — the size of random data that will be added to the response packet, the size of which is initially fixed.                                                                                     |
| `H1`                          | `random`          | `1234567891`                   | Init packet magic header — the header of the first byte of the handshake. Must be < uint_max.                                                                                                                            |
| `H2`                          | `random`          | `1234567892`                   | Response packet magic header — header of the first byte of the handshake response. Must be < uint_max.                                                                                                                   |
| `H3`                          | `random`          | `1234567893`                   | Underload packet magic header — UnderLoad packet header. Must be < uint_max.                                                                                                                                             |
| `H4`                          | `random`          | `1234567894`                   | Transport packet magic header — header of the packet of the data packet. Must be < uint_max.                                                                                                                             |

> If you change `WG_PORT`, make sure to also change the exposed port.

## Updating

To update to the latest version, simply run:

```bash
docker stop amnezia-wg-easy
docker rm amnezia-wg-easy
docker pull ghcr.io/leric1977/amnezia-wg-easy-custom:latest
```

And then run the `docker run -d \ ...` command above again.

## Thanks

Based on [wg-easy](https://github.com/wg-easy/wg-easy) by Emile Nijssen.  
Use integrations with AmneziaWg from [amnezia-wg-easy](https://github.com/spcfox/amnezia-wg-easy) by Viktor Yudov.

---

# AmneziaWG Easy — русская версия

Самый простой способ установить AmneziaWG и управлять им на любом Linux-сервере.

<p align="center">
  <img src="./assets/screenshot.png" width="802" />
</p>

## Возможности

* AmneziaWG и веб-интерфейс в одном контейнере.
* Простая установка и управление.
* Просмотр, создание, редактирование и удаление клиентов.
* Включение и отключение клиентов.
* Отображение QR-кода клиента.
* Скачивание конфигурационного файла клиента.
* Отображение статистики подключённых клиентов.
* Графики переданного и полученного трафика для каждого клиента.
* Поддержка Gravatar и случайных аватаров.
* Автоматическое переключение светлой и тёмной темы.
* Поддержка нескольких языков.
* Подробная статистика трафика — по умолчанию отключена.
* Одноразовые ссылки — по умолчанию отключены.
* Ограничение срока действия клиентов — по умолчанию отключено.
* Поддержка метрик Prometheus.

## Требования

* Сервер или компьютер с установленным Docker.

## Установка

### 1. Установка Docker

Если Docker ещё не установлен, выполните:

```bash
curl -sSL https://get.docker.com | sh
sudo usermod -aG docker $(whoami)
exit
```

После этого снова войдите в систему.

### 2. Запуск AmneziaWG Easy

Для установки и запуска контейнера выполните:

```bash
docker run -d \
  --name=amnezia-wg-easy \
  -e LANG=ru \
  -e WG_HOST=<🚨YOUR_SERVER_IP> \
  -e PASSWORD_HASH=<🚨YOUR_ADMIN_PASSWORD_HASH> \
  -e PORT=51821 \
  -e WG_PORT=51820 \
  -v ~/.amnezia-wg-easy:/etc/wireguard \
  -p 51820:51820/udp \
  -p 51821:51821/tcp \
  --cap-add=NET_ADMIN \
  --cap-add=SYS_MODULE \
  --sysctl="net.ipv4.conf.all.src_valid_mark=1" \
  --sysctl="net.ipv4.ip_forward=1" \
  --device=/dev/net/tun:/dev/net/tun \
  --restart unless-stopped \
  ghcr.io/leric1977/amnezia-wg-easy-custom:latest
```

> 💡 Замените `YOUR_SERVER_IP` на внешний IP-адрес сервера или доменное имя Dynamic DNS.
>
> 💡 Замените `YOUR_ADMIN_PASSWORD_HASH` на bcrypt-хеш пароля для входа в веб-интерфейс.
>
> Инструкция по созданию хеша находится в файле [How_to_generate_an_bcrypt_hash.md](./How_to_generate_an_bcrypt_hash.md).

После запуска веб-интерфейс будет доступен по адресу:

```text
http://IP_АДРЕС_СЕРВЕРА:51821/
```

Локально на сервере панель доступна по адресу:

```text
http://127.0.0.1:51821/
```

Если метрики Prometheus включены, они будут доступны по адресу:

```text
http://IP_АДРЕС_СЕРВЕРА:51821/metrics
```

Для визуализации метрик можно использовать панель Grafana [21733](https://grafana.com/grafana/dashboards/21733-wireguard/).

> 💡 Конфигурация сервера и клиентов сохраняется в каталоге `~/.amnezia-wg-easy`.

## Переменные окружения

Параметры контейнера задаются переменными окружения с помощью аргументов:

```bash
-e KEY="VALUE"
```

| Переменная | Значение по умолчанию | Пример | Описание |
|---|---:|---|---|
| `PORT` | `51821` | `6789` | TCP-порт веб-интерфейса. |
| `WEBUI_HOST` | `0.0.0.0` | `localhost` | IP-адрес, на котором веб-интерфейс принимает подключения. |
| `PASSWORD_HASH` | — | `$2y$05$Ci...` | Bcrypt-хеш пароля для входа в веб-интерфейс. Инструкция приведена в файле [How_to_generate_an_bcrypt_hash.md](./How_to_generate_an_bcrypt_hash.md). |
| `WG_HOST` | — | `vpn.example.com` | Внешний IP-адрес или доменное имя VPN-сервера. |
| `WG_DEVICE` | `eth0` | `ens6f0` | Сетевой интерфейс, через который перенаправляется трафик AmneziaWG. |
| `WG_PORT` | `51820` | `12345` | Внешний UDP-порт VPN-сервера. Контейнер AmneziaWG прослушивает этот порт. |
| `WG_CONFIG_PORT` | `51820` | `12345` | UDP-порт, используемый плагином Home Assistant. |
| `WG_MTU` | `null` | `1420` | Значение MTU, используемое клиентами. Сервер использует стандартное значение MTU интерфейса. |
| `WG_PERSISTENT_KEEPALIVE` | `0` | `25` | Интервал отправки keepalive-пакетов в секундах. Значение `0` отключает keepalive. |
| `WG_DEFAULT_ADDRESS` | `10.8.0.x` | `10.6.0.x` | Диапазон IP-адресов, назначаемых клиентам. |
| `WG_DEFAULT_DNS` | `1.1.1.1` | `8.8.8.8,8.8.4.4` | DNS-серверы, используемые клиентами. Пустое значение отключает назначение DNS. |
| `WG_ALLOWED_IPS` | `0.0.0.0/0, ::/0` | `192.168.15.0/24, 10.0.1.0/24` | Сети и адреса, маршрутизируемые через VPN на стороне клиентов. |
| `WG_PRE_UP` | `...` | — | Команда, выполняемая перед поднятием интерфейса AmneziaWG. Значение по умолчанию указано в `src/config.js`. |
| `WG_POST_UP` | `...` | `iptables ...` | Команда, выполняемая после поднятия интерфейса AmneziaWG. |
| `WG_PRE_DOWN` | `...` | — | Команда, выполняемая перед остановкой интерфейса AmneziaWG. |
| `WG_POST_DOWN` | `...` | `iptables ...` | Команда, выполняемая после остановки интерфейса AmneziaWG. |
| `WG_ENABLE_EXPIRES_TIME` | `false` | `true` | Включает настройку срока действия клиентов. |
| `LANG` | `en` | `ru` | Язык веб-интерфейса. |
| `UI_TRAFFIC_STATS` | `false` | `true` | Включает подробную статистику входящего и исходящего трафика клиентов. |
| `UI_CHART_TYPE` | `0` | `1` | Тип графика: `0` — отключён, `1` — линейный, `2` — с областями, `3` — столбчатый. |
| `DICEBEAR_TYPE` | `false` | `bottts` | Стиль случайных аватаров DiceBear. |
| `USE_GRAVATAR` | `false` | `true` | Включает использование сервиса Gravatar. |
| `WG_ENABLE_ONE_TIME_LINKS` | `false` | `true` | Включает создание одноразовых ссылок для скачивания конфигурации. Ссылка действует пять минут. |
| `MAX_AGE` | `0` | `1440` | Максимальное время существования сессии веб-интерфейса в минутах. При значении `0` сессия действует до закрытия браузера. |
| `UI_ENABLE_SORT_CLIENTS` | `false` | `true` | Включает сортировку клиентов по имени. |
| `ENABLE_PROMETHEUS_METRICS` | `false` | `true` | Включает метрики по адресам `/metrics` и `/metrics/json`. |
| `PROMETHEUS_METRICS_PASSWORD` | — | `$2y$05$Ci...` | Bcrypt-хеш пароля для Basic Authentication при запросе метрик. |
| `JC` | `random` | `5` | Количество мусорных пакетов со случайными данными, отправляемых перед началом сессии. |
| `JMIN` | `50` | `25` | Минимальный размер мусорного пакета. |
| `JMAX` | `1000` | `250` | Максимальный размер мусорного пакета. |
| `S1` | `random` | `75` | Размер случайных данных, добавляемых в пакет инициализации. |
| `S2` | `random` | `75` | Размер случайных данных, добавляемых в ответный пакет. |
| `H1` | `random` | `1234567891` | Магический заголовок пакета инициализации. Значение должно быть меньше `uint_max`. |
| `H2` | `random` | `1234567892` | Магический заголовок ответного пакета. Значение должно быть меньше `uint_max`. |
| `H3` | `random` | `1234567893` | Магический заголовок пакета UnderLoad. Значение должно быть меньше `uint_max`. |
| `H4` | `random` | `1234567894` | Магический заголовок транспортного пакета. Значение должно быть меньше `uint_max`. |

> При изменении `WG_PORT` необходимо также изменить опубликованный UDP-порт в параметре `-p`.

Например, при использовании порта `12345`:

```bash
-e WG_PORT=12345 \
-p 12345:12345/udp \
```

## Установка через Docker Compose

Клонируйте репозиторий:

```bash
git clone https://github.com/leric1977/amnezia-wg-easy-custom.git
cd amnezia-wg-easy-custom
cp .env.example .env
```

Создайте bcrypt-хеш пароля:

```bash
docker run --rm -it \
  ghcr.io/leric1977/amnezia-wg-easy-custom:latest \
  wgpw
```

Откройте файл `.env`:

```bash
nano .env
```

Укажите необходимые параметры:

```env
IMAGE_TAG=latest

LANG=ru
PORT=51821
PASSWORD_HASH='$2b$12$ВАШ_BCRYPT_ХЕШ'

WG_HOST=IP_АДРЕС_СЕРВЕРА
WG_PORT=51820
WG_DEFAULT_DNS=1.1.1.1,8.8.8.8

CONFIG_DIR=./config
```

Проверьте конфигурацию:

```bash
docker compose config --quiet
```

Скачайте образ и запустите контейнер:

```bash
docker compose pull
docker compose up -d
```

Проверьте состояние:

```bash
docker compose ps
docker logs --tail 100 amnezia-wg-easy
```

При установке через Docker Compose конфигурация и данные клиентов сохраняются в каталоге, указанном в переменной `CONFIG_DIR`.

## Обновление

### Обновление при установке через Docker Compose

Перейдите в каталог проекта:

```bash
cd /opt/amnezia-wg-easy-custom
```

Получите последнюю версию файлов репозитория:

```bash
git pull --ff-only origin master
```

Скачайте новую версию контейнерного образа и пересоздайте контейнер:

```bash
docker compose pull
docker compose up -d
```

Проверьте состояние:

```bash
docker compose ps
docker logs --tail 100 amnezia-wg-easy
```

### Обновление контейнера, запущенного через `docker run`

Остановите и удалите старый контейнер:

```bash
docker stop amnezia-wg-easy
docker rm amnezia-wg-easy
```

Скачайте последнюю версию образа:

```bash
docker pull ghcr.io/leric1977/amnezia-wg-easy-custom:latest
```

После этого снова выполните команду `docker run`, приведённую в разделе установки.

Каталог с конфигурацией:

```text
~/.amnezia-wg-easy
```

удалять не нужно. При повторном запуске контейнера существующие серверные настройки и клиенты будут загружены автоматически.

## Благодарности

Проект основан на [wg-easy](https://github.com/wg-easy/wg-easy), созданном Эмилем Нийссеном.

Интеграция AmneziaWG основана на проекте [amnezia-wg-easy](https://github.com/spcfox/amnezia-wg-easy), созданном Виктором Юдовым.
