# Подготовительные действия
Мой выбор пал на реализацию в Docker-окружении и обусловлен необходимостью обеспечить быстрое развертывание, полную воспроизводимость стенда и строгую изоляцию сервисов на одном хосте. Использование декларативной конфигурации (`docker-compose.yml`) позволяет зафиксировать точные версии компонентов и исключить конфликты зависимостей с основной операционной системой, минимизируя влияние различий в настройках серверов.

Кроме того, контейнеризация упрощает сопровождение и масштабирование инфраструктуры: сетевые взаимодействия между сервисами инкапсулированы во внутренней сети Docker, а привязка к выделенным IP-адресам хоста позволяет избежать пересечения стандартных портов. Такой подход ускоряет восстановление сервисов при сбоях, упрощает обновление версий и делает архитектуру решения прозрачной для всех участников команды.

Первоначально, необходимо установить сам пакет Docker'а:
```bash
sudo apt install -y docker.io docker-compose-v2
```

Проверить наличие установленного пакета можно через запрос его версии:
```bash
admin@srvOoBService01:/opt/netbox-docker$ docker -v
Docker version 29.1.3, build 29.1.3-0ubuntu4.1
```

## Запуск микросервисов на отдельных IP-адресах
Функционал пайплайна можно запустить в рамках одного хоста. Для этого можно навесить дополнительные IP-адреса на сетевой интерфейс хоста, привязать каждый контейнер к собственному IP при публикации портов и при этом объединить все контейнеры в общую пользовательскую сеть bridge-драйвера.

#### Шаг 1. Настройка дополнительных IP-адресов на хосте
Сначала выполним действия на стороне хоста: работать будет в адресном пространстве IPv4:
```bash
admin@srvOoBService01:~$ ip -4 addr show ens3
2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    altname enp0s3
    altname enx005000000500
    inet 10.1.111.11/24 brd 10.1.111.255 scope global ens3
       valid_lft forever preferred_lft forever
```

В моем случае видно, что адрес указан статически. Поэтому привязка дополнительных IP-адресов значительно упрощается:
```bash
ip addr add 10.1.111.12/24 dev ens3
ip addr add 10.1.111.13/24 dev ens3
ip addr add 10.1.111.14/24 dev ens3
```

Указанные выше настройки будут работать до перезагрузки, поэтому желательно данные настройки произвести перманентно.

Если это Ubuntu (как в моем случае), то в современных версиях (начиная с 17.10) сетевые настройки хранятся в YAML-файлах в директории `/etc/netplan/`. Система `Netplan` читает эти файлы и сама передает конфигурацию в сетевой демон (`systemd-networkd` на серверах или `NetworkManager` на десктопах).

Узнать, какие файлы и настройки реально применил Netplan, можно с помощью команды `sudo netplan status`:
```bash
admin@srvOoBService01:~$ sudo netplan status --all
     Online state: online
    DNS Addresses: 127.0.0.53 (stub)
       DNS Search: oob.local

●  1: lo ethernet UNKNOWN/UP (unmanaged)
      MAC Address: 00:00:00:00:00:00
        Addresses: 127.0.0.1/8
                   ::1/128

●  2: ens3 ethernet UP (networkd: ens3)
      MAC Address: 00:50:00:00:05:00 (Red Hat, Inc.)
        Addresses: 10.1.111.11/24
                   10.1.111.12/24
                   10.1.111.13/24
                   10.1.111.14/24
                   fe80::250:ff:fe00:500/64 (link)
    DNS Addresses: 10.1.111.254
                   8.8.8.8
       DNS Search: oob.local
           Routes: default via 10.1.111.254 (static)
                   10.1.111.0/24 from 10.1.111.11 (link)
                   fe80::/64 metric 256
...
```

или проверив сгенерированные конфиги в /run/systemd/network/ (для сервера) и /run/NetworkManager/system-connections/ (для десктопа).

Так как разные типы установок по-умолчанию задействуют разные инструменты: `systemd-networkd` создан для статичных, предсказуемых серверных сетей с минимальной нагрузкой, а `NetworkManager` — для динамических пользовательских устройств ( ноутбуков, рабочих станций), где сеть постоянно меняется, необходимо определить, с каким именно мы сейчас имеем дело (сами системы в остальном мало чем отличаются).

Определить инструмент проще всего через получение положительного ответа (`active`) на одну из следующих команд:
```bash
systemctl is-active systemd-networkd
systemctl is-active NetworkManager
```

Так как я использую Ubuntu-сервер, то мой результат вполне предсказуем:
```bash
admin@srvOoBService01:~$ systemctl is-active systemd-networkd
active
admin@srvOoBService01:~$ systemctl is-active NetworkManager
inactive
```

Соответственно, сами скомпилированные `netplan` файлы будут находиться в директории `/run/systemd/network/`:
```bash
admin@srvOoBService01:~$ sudo ls -la /run/systemd/network/
total 12
drwxr-xr-x  2 root root            100 Nov 20 07:25 .
drwxr-xr-x 23 root root            720 Nov 20 11:31 ..
-rw-r-----  1 root root             78 Nov 20 07:25 10-netplan-ens3.link
-rw-r-----  1 root systemd-network 214 Nov 20 07:25 10-netplan-ens3.network
-rw-r--r--  1 root root            131 Sep  9 13:09 zzzz-dracut-default.network
```

где:
- `10-netplan-ens3.link` — параметры низкоуровневой привязки интерфейса (обычно MAC-адрес или имя устройства);
- `10-netplan-ens3.network` — главный рабочий файл, в который Netplan перевел YAML-конфиг при загрузке системы. Именно по нему `systemd-networkd` сейчас держит IP-адреса на интерфейсе `ens3`.
- `zzzz-dracut-default.network` — резервный конфиг ранней загрузки (`initramfs/dracut`), который срабатывает только если более приоритетные файлы (`10-...`) отсутствуют.

Чтобы безопасно добавить несколько IP-адресов на интерфейс `ens3` в Ubuntu Server, необходимо отредактировать YAML-файл в директории `/etc/netplan/`. Их там может быть несколько, при этом если в `/etc/netplan/` лежит несколько YAML-файлов, Netplan читает их все по очереди в алфавитном (лексикографическом) порядке и склеивает в одну общую конфигурацию.
```bash
admin@srvOoBService01:~$ ls -la /etc/netplan/
total 12
drwxr-xr-x   2 root root 4096 Nov 13 15:02 .
drwxr-xr-x 117 root root 4096 Nov 19 06:22 ..
-rw-------   1 root root  384 Nov 13 15:02 00-installer-config.yaml
```

Можно поступить гибче: не трогать базовый файл установщика (`00-installer-config.yaml`), а создать отдельный файл специально под IP-адреса для Docker-контейнеров — например, `/etc/netplan/60-docker-config.yaml` со следующим содержимым:
```yaml
network:
  version: 2
  ethernets:
    ens3:
      addresses:
        - 10.1.111.12/24  # NetBox
        - 10.1.111.13/24  # OpenBao
        - 10.1.111.14/24  # GitLab
```

Netplan сам объединит их с основным IP из первого файла, но желательно поправить его права следующим образом, чтобы не получить предупреждений:
```bash
sudo chmod 600 /etc/netplan/60-docker-config.yaml
```

Чтобы увидеть итоговый «склеенный» конфиг из всех файлов, используем команду `netplan get`:
```bash
admin@srvOoBService01:~$ sudo netplan get
network:
  version: 2
  ethernets:
    ens3:
      match:
        macaddress: "00:50:00:00:05:00"
      addresses:
      - "10.1.111.11/24"
      - "10.1.111.12/24"
      - "10.1.111.13/24"
      - "10.1.111.14/24"
      nameservers:
        addresses:
        - 10.1.111.254
        - 8.8.8.8
        search:
        - oob.local
      set-name: "ens3"
      routes:
      - to: "default"
        via: "10.1.111.254"
```

Применить изменения Netplan без перезагрузки сервера можно командой `sudo netplan apply` или (в моем случае) безопасным вариантом `sudo netplan try`:
```bash
admin@srvOoBService01:~$ sudo netplan try
Do you want to keep these settings?

Press ENTER before the timeout to accept the new configuration

Changes will revert in 114 seconds
```

Утилита проверяит синтаксис, временно применяет новые настройки и запустит обратный отсчет на 120 секунд. 

Если конфигурация была ошибочной и был потерян доступ к серверу по SSH, через 2 минуты Netplan автоматически вернет предыдущую рабочую конфигурацию. Если же соединение не разорвалось, то надо нажать Enter, чтобы сохранить изменения, о чем, в случае успеха, будет выведено диагностическое сообщение `Configuration accepted.`.

Чтобы в дальнейшем не пересекаться в портах, необходими перенастроить слушатель самого хоста только на основной адрес. В современных версиях Ubuntu (22.10 / 24.04+) порт `22/TCP` по умолчанию слушает не сам сервис `ssh.service`, а сокет-активатор `ssh.socket` (`systemd socket activation`), который игнорирует `ListenAddress` из `sshd_config`.
Из-за этого `systemd` продолжает держать порт `22/TCP` на всех адресах `0.0.0.0:22` и `[::]:22`.

При использовании `ssh.socket` требуется переопределить адрес прослушивания в `systemd`. Сделать это удобнее всего через `sudo systemctl edit ssh.socket`, произведя в открывшемся редакторе следующую коррекцию:
```ini
[Socket]
ListenStream=
ListenStream=10.1.111.11:22
```

> В открывшемся редакторе необъходит обязательно добавить пустую строку `ListenStream=`, чтобы сбросить стандартный биндинг `0.0.0.0:22`.

Если ближе управление через `ssh.service`, то необходимо в файле `/etc/ssh/sshd_config` включить прослушивание директовой `ListenAddress 10.1.111.11` и переключить SSH:
```bash
sudo systemctl disable --now ssh.socket
sudo systemctl enable --now ssh.service
sudo systemctl start --now ssh.service
```

#### Шаг 2. Настройка общей сети Docker
Создадим Docker-сеть с драйвером `bridge` (тип по-умолчанию):
```bash
admin@srvOoBService01:~$ sudo docker network create gitopsnet -d bridge
cde63f699fee423a46c6fd42e65be69e1c81a652b9831c1e63505c66f7ae022c
```

Cозданная через `docker network create` сеть сохраняется после перезагрузки сервера, так как Docker записывает конфигурацию всех пользовательских сетей в свою внутреннюю базу данных (обычно в `/var/lib/docker/network/files/`), а после перезагрузки хоста демон `dockerd` автоматически считывает эту базу и заново поднимает виртуальный мост (`br-...`) с теми же параметрами и именем.

Удалить сеть можно вручную выполнив команду `docker network rm <ИДЕНТИФИКАТОР/ИМЯ>`. Удалиться сеть может и в случае запуска команды очистки неиспользуемых ресурсов `docker network prune` или `docker system prune` в тот момент, когда ни один контейнер не подключен к сети (если к сети подключен хотя бы один запущенный или остановленный контейнер, команда её не тронет).

Чтобы внутренние IP-адреса контейнеров и шлюз сети `gitopsnet` были предсказуемыми и не пересекались с IP-адресацией локальной сети 192.168.1.0/24, можно создавать сеть с явным указанием:
```bash
sudo docker network create --subnet=172.12.11.0/24 -d bridge gitopsnet
```

в резульате чего, получим на хосте следующий интерфейс:
```bash
15: br-4799fda592b6: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
    link/ether b6:a4:d6:53:7f:4a brd ff:ff:ff:ff:ff:ff
    inet 172.12.11.1/24 brd 172.12.11.255 scope global br-4799fda592b6
       valid_lft forever preferred_lft forever
```

> Статус state `DOWN` и флаг `NO-CARRIER` у виртуального моста (`bridge`) означают лишь то, что к нему прямо сейчас не подключен ни один запущенный контейнер.

#### Шаг 3. Настройки контейнеров и безопасность
При поднятии контейнеров, я буду использовать инструмент `Docker Compose`, поэтому сразу опишу свои действия в отношении именно к этому инструменту.

В Docker Compose необходимо настроить привязку портов к конкретным IP хоста и общую пользовательскую сеть `bridge`. Так используемые сервисы смогут слушать стандартные порты (например, 80/443 или 8200) на своем выделенном IP-адресе, а между собой они будут общаться напрямую по именам сервисов.

Здесь проще использовать файлы `docker-compose.override.yml` для каждого развертываемого контейнера — это штатный способ не трогать оригинальные файлы при обновлениях. Docker Compose автоматически подхватывает `docker-compose.override.yml` в той же папке.

Перед запуском `docker compose up -d` необходимо создать файл, аналогичный нижеприведенному (в примере - файл для контейнера Netbox):
```yaml
services:
  netbox:
    ports:
      - "10.1.111.12:80:8080"
    networks:
      - default
      - gitopsnet

networks:
  gitopsnet:
    external: true
```

В Docker Compose действует правило: если у сервиса явно переопределяется блок `networks:`, он автоматически отключается от стандартной сети `default`, если не вписать её в список вручную. Поэтому здесь критически важны обе строки:
- `default` — внутренняя изолированная сеть, которую Docker Compose автоматически создает для текущего проекта (`netbox-docker_default`). В ней работают `postgres`, `redis` и `redis-cache`. Без этой строчки контейнер `netbox` потерял бы связь со своей базой данных и кэшем.
- `gitopsnet` — общая пользовательская сеть типа `bridge`, в которую также включены `GitLab` и `OpenBao`. Благодаря ей контейнеры могут обращаться друг к другу напрямую по именам сервисов (например, http://netbox:8080, http://openbao:8200), минуя внешние IP-адреса хоста и NAT.

Если в инстралляции по тем или иным причинам не используется Docker Compose, то обеспечить описываемую выше связанность можно при запуске контейнеров следующим образом (в примере конфигурация для контейнера OpenBao):
```bash
docker run -d \
  --name openbao \
  --restart unless-stopped \
  --network gitopsnet \
  --cap-add IPC_LOCK \
  -p 10.1.111.13:80:8200 \
  -v /opt/openbao/config:/openbao/config:ro \
  -v /opt/openbao/data:/openbao/data \
  openbao/openbao:latest \
  server -config=/openbao/config/config.hcl
```

Важные нюансы:
- **Исходящий трафик из контейнера**: по умолчанию при обращении контейнера во внешний интернет NAT может использовать основной IP хоста, а не тот, на который повешен порт. Если нужно, чтобы контейнер ходил наружу со «своего» IP, необходимо проверить правила SNAT/MASQUERADE или используйте драйвер `macvlan / ipvlan`, но с ними связь "хост ↔ контейнер" требует отдельной настройки.
- **Файрвол (UFW / iptables)**: Docker сам управляет цепочками `iptables` для проброшенных портов, поэтому требуется убедиться, что правила файрвола не блокируют трафик на нужные IP и порты.

Смотреть и менять правила файрвола нужно через утилиту `iptables` на хосте. Стандартный `ufw status` не показывает правила, которые Docker автоматически создает для контейнеров.

Посмотреть правила проброса (DNAT) и подмены исходящего IP (`MASQUERADE/SNAT`) можно с помощью следующей команды:
```bash
sudo iptables -t nat -L -n -v --line-numbers
```

В цепочке `DOCKER` будут входящие пробросы (`DNAT`), созданные секции `ports`, а в `POSTROUTING` - правило `MASQUERADE` для подсети `gitopsnet`. Именно оно переписывает исходящий IP всех контейнеров на основной IP хоста:
```bash
...
Chain POSTROUTING (policy ACCEPT 3982 packets, 480K bytes)
num   pkts bytes target     prot opt in     out     source               destination         
1        1    60 MASQUERADE  all  --  *      !br-61a9835b4450  172.12.11.0/24       0.0.0.0/0
...
```

Правила фильтрации трафика к контейнерам можно увидеть с помощью следующих команд:
```bash
sudo iptables -L DOCKER-USER -n -v --line-numbers
sudo iptables -L DOCKER -n -v --line-numbers
```

Чтобы каждый контейнер выходил в сеть со своим выделенным IP (а не с основным IP сервера `ens3`), нужно, сначала, закрепить за сервисами статические внутренние IP в сети `gitopsnet` (например, в `docker-compose.override.yml`) дописав их в следующий раздел, наприемер:
```yaml
services:
  netbox:
    networks:
      gitopsnet:
        ipv4_address: 172.20.11.12
```

при этом нужно не понимать, что Docker-сеть должна быть предварительно создана с параметром `--subnet=172.20.11.0/24`.

Далее, необходимо добавить правила `SNAT` в начало цепочки `POSTROUTING` (до общего правила `MASQUERADE` от Docker):
```bash
# NetBox (внутренний 172.20.11.10) выходит наружу с 10.1.111.12
sudo iptables -t nat -I POSTROUTING 1 -s 172.20.11.12/32 ! -o br-4799fda592b6 -j SNAT --to-source 10.1.111.12

# OpenBao (172.20.11.11) выходит наружу с 10.1.111.13
sudo iptables -t nat -I POSTROUTING 1 -s 172.20.11.13/32 ! -o br-4799fda592b6 -j SNAT --to-source 10.1.111.13
```

Чтобы ограничить входящий доступ к контейнерам используется цепочка `DOCKER-USER`. Docker проверяет ее первой для всего трафика, идущего в контейнеры, и никогда не затирает её при перезапуске.

Для примера, разрешим доступ к NetBox (`10.1.111.12`, внутренний порт `80/TCP`) только из подсети администраторов `10.1.10.00/24`, а остальным запретить:
```bash
# Разрешить уже установленные соединения (обязательно первым правилом!)
sudo iptables -I DOCKER-USER 1 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT

# Разрешить доступ к контейнеру NetBox из админской подсети
sudo iptables -I DOCKER-USER 2 -i ens3 -d 172.20.11.12 -p tcp --dport 80 -s 10.1.10.0/24 -j ACCEPT

# Запретить остальной внешний доступ к NetBox
sudo iptables -I DOCKER-USER 3 -i ens3 -d 172.20.11.12 -p tcp --dport 80 -j DROP
```

> Важно отметить, что в `DOCKER-USER` пакет попадает после `DNAT`, поэтому в `-d` и `--dport` указываются внутренний IP и внутренний порт контейнера, а не внешние.

Правила, добавленные через `iptables`, живут только в оперативной памяти до перезагрузки. Чтобы они сохранялись, можно воспользоваться пакетом `iptables-persistent`:
```bash
sudo apt update && sudo apt install -y iptables-persistent
sudo netfilter-persistent save
```

## Запуск микросервисов за обратным прокси
Второй вариант запуска: это запуск через обратный прокси, со стороны пользовательской сети которого висят только открытые порты 80/TCP, 443/TCP, а проксирование осуществляется за счет параметра `Server Name`, 

---
Создадим структуру каталогов для Nginx:
```bash
sudo mkdir -p /opt/nginx-docker/{html,conf.d}
```

и сартовую страницу (`/opt/nginx-docker/html/index.html`) для запросов без валидного имени сервиса или по IP-адресу:
```html
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <title>GitOps Portal</title>
    <style>
        body { font-family: sans-serif; display: flex; justify-content: center; margin-top: 100px; background: #f4f4f9; }
        .card { background: white; padding: 30px; border-radius: 8px; box-shadow: 0 2px 10px rgba(0,0,0,0.1); }
        a { display: block; margin: 15px 0; font-size: 18px; color: #0066cc; text-decoration: none; }
        a:hover { text-decoration: underline; }
    </style>
</head>
<body>
    <div class="card">
        <h2 id="header">Сервисы сервера</h2>
        <a id="netbox-link" href="#">→ NetBox (IPAM / DCIM)</a>
        <a id="openbao-link" href="#">→ OpenBao (Secrets)</a>
    </div>

    <script>
        const currentHost = window.location.hostname;
        const protocol = window.location.protocol;
        
        if (currentHost) {
            document.getElementById('header').textContent = 'Сервисы ' + currentHost;
            document.getElementById('netbox-link').href = protocol + '//netbox.' + currentHost;
            document.getElementById('openbao-link').href = protocol + '//openbao.' + currentHost;
        }
    </script>
</body>
</html>
```

Перед тем, как приступать к конфигурированию Nginx, необходимо знать точные имена контейнеров (`container_name`), получить которые мы можем следующим образом:
```bash
admin@vmSoT01:/opt/nginx-docker$ sudo docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Ports}}"
NAMES                           IMAGE                               PORTS
netbox-docker-netbox-1          netboxcommunity/netbox:v4.7-5.1.2   0.0.0.0:8080->8080/tcp, [::]:8080->8080/tcp
netbox-docker-netbox-worker-1   netboxcommunity/netbox:v4.7-5.1.2   
netbox-docker-postgres-1        postgres:18-alpine                  5432/tcp
netbox-docker-redis-1           valkey/valkey:9.1-alpine            6379/tcp
netbox-docker-redis-cache-1     valkey/valkey:9.1-alpine            6379/tcp
openbao                         openbao/openbao:latest              0.0.0.0:8200->8200/tcp, [::]:8200->8200/tcp
```

Как видно из представленного вывода, контейнер NetBox у нас имеет название `netbox-docker-netbox-1`, а OpenBao - `openbao`. Эти названия нужно будет подставить в файл конфигурации Nginx (`/opt/nginx-docker/conf.d/default.conf`):
```conf
# 1. Главная страница со ссылками (корень)
server {
    listen 80 default_server;
    server_name _;

    location / {
        root /usr/share/nginx/html;
        index index.html;
    }
}

# 2. NetBox
server {
    listen 80;
    server_name ~^netbox\..+$;

    client_max_body_size 25m;

    location / {
        proxy_pass http://netbox-docker-netbox-1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# 3. OpenBao
server {
    listen 80;
    server_name ~^openbao\..+$;

    location / {
        proxy_pass http://openbao:8200;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
В директивах `server_name` лучше использовать регулярные выражения чтобы Nginx принимал запросы с любым суффиксом, полученным по DHCP.

Создадим конфигурационный файл для запуска Nginx (`docker-compose.yml`):
```YAML
services:
  nginx:
    image: nginx:alpine
    container_name: nginx-proxy
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./conf.d:/etc/nginx/conf.d:ro
      - ./html:/usr/share/nginx/html:ro
    networks:
      - gitopsnet

networks:
  gitopsnet:
    external: true
```

Перед запуском необходимо подключить работающие контейнеры к сети `gitopsnet`. Если это необходимо сделать без перезагрузки этих контейнеров, можно использовать команду `sudo docker network connect gitopsnet <имя_контейнера_netbox>`. Но данная команда не перматентная, поэтому необходимо будет поправить файлы `docker-compose.yml` во всех контейнерах.

Далее, контейнер Nginx можно запускать командой `sudo docker compose up -d`, но у меня было недоступно официальное зеркало из-за ебаного уродца.

Можно перейти на открытые зеркала пропишем их:
```bash
sudo tee /etc/docker/daemon.json << 'EOF'
{
  "registry-mirrors": [
    "https://timeweb.cloud",
    "https://huecker.io",
    "https://gcr.io"
  ]
}
EOF
```

перезапустив после редактирования сам Docker `sudo systemctl restart docker`.

После этого поднимаем контейнер и проверяем работу сервисов.

Так как мой хост получает адрес по DHCP, то мне хочется обойтись без хардкода - блок Java-скрипта сам определит имя хоста-носителя с DNS-суффиксом зоны, мне останется настроить клиента так, чтобы он в сторону сервера отдавал обновлял DDNS записи соответствующих сервисов на этот же адрес.

По умолчанию DHCP-клиент (или сам DHCP-сервер при выдаче аренды) регистрирует в DNS только основную A-запись хоста (`vmSoT01.<домен>`). Чтобы автоматически появлялись записи для сервисов (`netbox.vmSoT01.<домен>` и `openbao.vmSoT01.<домен>`), на хосте нужно запускать скрипт при получении/обновлении DHCP-аренды (хук в `networkd-dispatcher` для `systemd-networkd` или `/etc/dhcp/dhclient-exit-hooks.d/` для `dhclient`), который:
1. Берет текущий `hostname`, `DOMAINNAME` и `ADDRESS` из файла аренды `/run/systemd/netif/leases/*`.
2. Отправляет динамическое обновление в DNS-сервер через утилиту `nsupdate` (RFC 2136) или API вашего DNS-сервера, создавая `A-` или `CNAME-`записи вида `netbox.<hostname>.<domain>` и `openbao.<hostname>.<domain>`.

> _Совет_: для сервисов удобнее создавать именно CNAME-записи, указывающие на `<hostname>.<domain>` — тогда при смене IP-адреса хоста достаточно обновиться основной A-записи, а все поддомены продолжат работать автоматически.

В современных версиях Ubuntu (где используется `Netplan` и `systemd-networkd`) классический клиент `dhclient` и его файл `/var/lib/dhcp/dhclient.leases` по умолчанию не используются — за получение адреса отвечает встроенный в `systemd-networkd` DHCP-клиент.

Посмотреть сырой файл аренды от `systemd-networkd` хранятся в директории `/run/systemd/netif/leases/`:
```bash
admin@vmSoT01:/opt/nginx-docker$ cat /run/systemd/netif/leases/*
# This is private data. Do not parse.
ADDRESS=10.1.10.25
NETMASK=255.255.255.0
ROUTER=10.1.10.2
SERVER_ADDRESS=10.1.10.2
T1=12h
T2=21h
LIFETIME=1d
DNS=8.8.8.8 8.8.4.4
DOMAINNAME=castle.local
CLIENTID=ff9f6e852400020000ab1164b1a15f3f7c5809
```

Для `systemd-networkd` оптимально использовать связку `networkd-dispatcher` и `nsupdate`. В отличие от `dhclient`, у `systemd-networkd` нет встроенных хуков на смену IP-адреса, поэтому демон `networkd-dispatcher` отслеживает события перехода интерфейса в состояние `routable` (получение адреса) и запускает скрипт, передавая параметры аренды через переменные окружения (`$ADDR`) и файлы `/run/systemd/netif/leases/*`.

Установим сначала диспетчер событий сети и утилиту `nsupdate`:
```bash
sudo apt update && sudo apt install -y networkd-dispatcher dnsutils
```

и включим `networkd-dispatcher`:
```bash
sudo systemctl enable --now networkd-dispatcher
```

Скрипты для события получения маршрутизируемого IP-адреса кладутся в директорию `/etc/networkd-dispatcher/routable.d/`. Создадим скрипт `/etc/networkd-dispatcher/routable.d/50-ddns-docker-services` следующего содержания:
```bash
#!/bin/bash
# /etc/networkd-dispatcher/routable.d/50-ddns-docker-services

# Проверяем, что событие пришло от реального сетевого интерфейса (игнорируем lo, docker0, br-*, veth*)
case "$IFACE" in
    lo|docker*|br-*|veth*|virbr*)
        exit 0
        ;;
esac

# Получаем индекс интерфейса (ifindex) для чтения файла аренды systemd-networkd
IFINDEX=$(cat "/sys/class/net/${IFACE}/ifindex" 2>/dev/null)
LEASE_FILE="/run/systemd/netif/leases/${IFINDEX}"

# Если для этого интерфейса нет активной DHCP-аренды, выходим
[ ! -f "$LEASE_FILE" ] && exit 0

# Извлекаем данные из файла аренды systemd-networkd
IP_ADDR=$(grep -m1 '^ADDRESS=' "$LEASE_FILE" | cut -d'=' -f2)
DNS_SERVER=$(grep -m1 '^DNS=' "$LEASE_FILE" | cut -d'=' -f2 | awk '{print $1}')
DOMAIN=$(grep -m1 '^DOMAINNAME=' "$LEASE_FILE" | cut -d'=' -f2 | awk '{print $1}')
SHORT_HOST=$(hostname -s)

# Резервный вариант, если DOMAINNAME или DNS не переданы по DHCP
[ -z "$DOMAIN" ] && DOMAIN=$(hostname -d)
[ -z "$DNS_SERVER" ] && DNS_SERVER=$(resolvectl dns "$IFACE" 2>/dev/null | awk '{print $4}')

[ -z "$IP_ADDR" ] || [ -z "$DOMAIN" ] || [ -z "$DNS_SERVER" ] && exit 0

FQDN="${SHORT_HOST}.${DOMAIN}"
TTL=300
KEY_FILE="/etc/systemd/ddns.key"
CONF_FILE="/etc/default/ddns-services"

# Собираем список поддоменов:
# 1. Из файла /etc/default/ddns-services (если есть, например: SUBDOMAINS="netbox openbao")
SUBDOMAINS=""
if [ -f "$CONF_FILE" ]; then
    # shellcheck source=/dev/null
    . "$CONF_FILE"
fi

# 2. Дополняем из меток запущенных контейнеров Docker (label: ddns.subdomain=netbox)
if command -v docker >/dev/null 2>&1; then
    DOCKER_SUBS=$(docker ps --filter "label=ddns.subdomain" --format '{{.Label "ddns.subdomain"}}' 2>/dev/null | tr '\n' ' ')
    SUBDOMAINS="$SUBDOMAINS $DOCKER_SUBS"
fi

# Формируем транзакцию для nsupdate
NSUPDATE_CMD=$(mktemp)
{
    echo "server ${DNS_SERVER}"
    echo "zone ${DOMAIN}."

    # Основная A-запись самого хоста
    echo "update delete ${FQDN}. A"
    echo "update add ${FQDN}. ${TTL} A ${IP_ADDR}"

    # CNAME-записи для каждого сервиса на FQDN хоста
    for sub in $(echo "$SUBDOMAINS" | tr ' ' '\n' | sort -u); do
        [ -z "$sub" ] && continue
        SERVICE_FQDN="${sub}.${FQDN}"
        echo "update delete ${SERVICE_FQDN}. A"
        echo "update delete ${SERVICE_FQDN}. CNAME"
        echo "update add ${SERVICE_FQDN}. ${TTL} CNAME ${FQDN}."
    done

    echo "send"
} > "$NSUPDATE_CMD"

# Отправляем запрос на DNS-сервер (с TSIG-ключом, если он есть)
if [ -f "$KEY_FILE" ]; then
    nsupdate -k "$KEY_FILE" "$NSUPDATE_CMD" >/dev/null 2>&1
else
    nsupdate "$NSUPDATE_CMD" >/dev/null 2>&1
fi

STATUS=$?
rm -f "$NSUPDATE_CMD"

logger -t networkd-ddns "DDNS update for ${FQDN} (${IP_ADDR}) via ${DNS_SERVER} on ${IFACE} finished with status ${STATUS}"
```

Этот скрипт должен быть исполняемым, при этом `networkd-dispatcher` требует, чтобы владельцем был `root`, а права были `755`:
```bash
sudo chown root:root /etc/networkd-dispatcher/routable.d/50-ddns-docker-services
sudo chmod 755 /etc/networkd-dispatcher/routable.d/50-ddns-docker-services
```

Задать список сервисов можно либо через через файл `/etc/default/ddns-services`:
```bash
echo 'SUBDOMAINS="netbox openbao"' | sudo tee /etc/default/ddns-services
```

либо через метку `ddns.subdomain` в `docker-compose.yml`, например:
```bash
services:
  netbox:
    ports:
      - "8080:8080"
    labels:
      - "ddns.subdomain=netbox"       # Описание поддомена netbox.<hostname>.<domain_name>
    networks:
      - default
      - gitopsnet
    healthcheck:
      start_period: 300s

networks:
  gitopsnet:
    external: true
```

Проверить срабатывание можно перегрузив сервис `networkd-dispatcher`:
```bash
admin@vmSoT01:/opt/nginx-docker$ sudo systemctl restart networkd-dispatcher
admin@vmSoT01:/opt/nginx-docker$ journalctl -t networkd-ddns -n 10
Dec 03 15:49:57 vmSoT01 networkd-ddns[436025]: DDNS update for vmSoT01.castle.local (10.1.10.25) via 8.8.8.8 on ens160 finished with status 2
```
В моем случае - не было локального сервера, поддерживающего DDNS, а `8.8.8.8` вернул ошибку, что вполне логично, но при этом скрипт сработал.

Скрипт в `routable.d` срабатывает только при получении сети. Если необходимо развернуть новый сервис, например, `gitlab` с меткой `ddns.subdomain=gitlab`, IP-адрес хоста не изменится и хук сети не вызовется.

Чтобы регистрация в DNS происходила мгновенно при запуске любого контейнера с меткой `ddns.subdomain`, можно создать легковесный фоновый `systemd-сервис` (`/etc/systemd/system/docker-ddns-watcher.service`), который слушает события Docker (`docker events)`:
```ini
[Unit]
Description=Watch Docker container start events for DDNS updates
After=docker.service networkd-dispatcher.service
Requires=docker.service

[Service]
Type=simple
ExecStart=/bin/bash -c 'docker events --filter "event=start" --filter "label=ddns.subdomain" --format "{{.ID}}" | while read -r cid; do IFACE=$(ip route show default | awk "{print \$5; exit}") /etc/networkd-dispatcher/routable.d/50-ddns-docker-services; done'
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Включить и запустить его:
```bash
sudo systemctl daemon-reload
sudo systemctl enable --now docker-ddns-watcher.service
```

Теперь при любом `docker compose up -d` для нового сервиса с меткой `ddns.subdomain=...` в DNS автоматически появится CNAME-запись `<subdomain>.<hostname>.<domain>`.

Остался один момент, который необходимо решить - это закрыть проброс портов в продуктовую сеть. Это можно сделать, удалив серцию `ports:` в `docker-compose.yml` (или `docker-compose.override.yml`). То есть, когда секция `ports:` отсутствует в указанных файлах, Docker не пробрасывает порт на сетевые интерфейсы хоста (`0.0.0.0`), и сервис становится полностью недоступен снаружи напрямую по IP-адресу и порту (например, `http://10.1.10.25:8080`). При этом внутренний порт контейнера (указанный в `EXPOSE` внутри образа, например `8080` у NetBox и `8200` у OpenBao) остаётся открытым внутри общей Docker-сети `gitopsnet` для `nginx-proxy`.

Однако, на что обратить внимание при удалении `ports:`: переопределение через настроек через `docker-compose.override.yml` может не сработать, так как часто уже прописана в основном файле `docker-compose.yml`, который принято оставлять неизменным. Docker Compose при объединении файлов всё равно подхватит `ports:` из основного `docker-compose.yml`. 

Для удаления лучше использовать специальный синтаксис сброса (`!reset`) в `docker-compose.override.yml`, например:
```yaml
services:
  netbox:
    ports: !reset []
    labels:
      - "ddns.subdomain=netbox"
    networks:
      - default
      - gitopsnet
...
```