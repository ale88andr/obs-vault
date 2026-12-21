## Как устроен SystemD

как systemd запускает сервисы, чем отличается `start` от `enable`, как работают зависимости и `network.target`, почему сервис перестаёт перезапускаться, что значит «зелёный, но не работает», как читать журнал и находить OOM, таймеры и лимиты памяти, за что systemd ненавидят и почему он победил.

---

### Сервис не пережил перезагрузку

Классическая ситуация: сервер с сайтом работает, всё поднято. После перезагрузки сайт не отвечает. Администратор заходит, запускает сервис вручную — работает. До следующей перезагрузки.

Причина в различии двух действий:

- **`systemctl start`** — запустить сервис **сейчас**;
- **`systemctl enable`** — **включить автозапуск** при загрузке (создаёт символическую ссылку в каталоге `.wants` нужного target).

Сервис когда-то запустили вручную (`start`), но не включили (`enable`) — после ребута systemd его просто не поднимает.

```bash
systemctl status nginx
systemctl is-enabled nginx     # enabled / disabled / static / masked
systemctl is-active nginx      # active / inactive / failed
```

---

### Диагностика

Порядок действий, когда сервис не работает:

```bash
# 1. Что со статусом и кодом выхода
systemctl status nginx

# 2. Включён ли автозапуск
systemctl is-enabled nginx

# 3. Список упавших юнитов
systemctl --failed

# 4. Последние логи конкретного юнита
journalctl -u nginx -n 50 --no-pager

# 5. Логи с ошибками за текущую загрузку
journalctl -u nginx -p err -b

# 6. Что реально запускалось при загрузке (дерево зависимостей)
systemctl list-dependencies nginx
systemd-analyze critical-chain nginx.service
systemd-analyze blame | head -20
```

`systemd-analyze blame` показывает, какие юниты дольше всего стартовали, `critical-chain` — критический путь загрузки. `systemctl status` внизу показывает последние строки лога и подсказки (`journalctl -xeu nginx`).

---

### Кто все запускает

**systemd — это PID 1**, первый процесс в пространстве пользователя. Ядро после инициализации запускает именно его, и дальше systemd:

- монтирует файловые системы (по `.mount`-юнитам / fstab);
- запускает остальные сервисы, сокеты, таймеры, устройства;
- отслеживает упавшие процессы и при необходимости перезапускает;
- принимает сигналы от `systemctl` и управляет cgroups.

**Что было до systemd:**
- **SysV init** — скрипты в `/etc/init.d/`, симлинки в `/etc/rc*.d/`, уровни выполнения (runlevels 0–6), запуск **последовательный**; зависимости описывались условно (`Required-Start` в LSB-заголовках).
- **Upstart** — событийный init (Ubuntu), быстрее, но со временем вытеснен systemd.

**Что изменил systemd:**

| Аспект           | SysV init                | systemd                              |
| ---------------- | ------------------------ | ------------------------------------ |
| Запуск           | последовательный         | **параллельный**                     |
| Описание сервиса | shell-скрипт             | **декларативный unit-файл**          |
| Зависимости      | условные                 | явные (`Wants`, `Requires`, `After`) |
| Учёт ресурсов    | нет                      | **cgroups** (память, CPU, процессы)  |
| Логи             | текстовые файлы/`syslog` | **journald** (бинарный журнал)       |
| Перезапуск       | вручную/через обёртки    | встроенный (`Restart=`)              |
| Сокеты/таймеры   | отдельные костыли        | socket activation, systemd timers    |

Типы юнитов: `.service`, `.socket`, `.timer`, `.target`, `.mount`, `.automount`, `.device`, `.path`, `.slice`, `.scope`, `.swap`.

---

### Запустить и включить

```bash
# Сейчас и в автозагрузку
systemctl enable --now nginx

# Только автозагрузка
systemctl enable nginx

# Выключить автозагрузку / остановить
systemctl disable nginx
systemctl stop nginx

# Перезапуск / перечитывание конфигурации
systemctl restart nginx
systemctl reload nginx

# Перечитать изменённые unit-файлы
systemctl daemon-reload
```

**Где лежат unit-файлы (приоритет сверху вниз):**

| Путь | Назначение |
|---|---|
| `/etc/systemd/system/` | локальные администраторские юниты и переопределения (высший приоритет) |
| `/run/systemd/system/` | временные юниты, созданные во время работы |
| `/usr/lib/systemd/system/` | юниты из пакетов дистрибутива |

Один и тот же сервис может иметь юнит в `/usr/lib` и override в `/etc` — действует `/etc`. Смотреть:

```bash
systemctl cat nginx          # полный текст юнита и всех drop-in'ов
systemctl edit nginx         # создать override (drop-in) без правки пакетного файла
systemctl show nginx         # все свойства юнита
```

**Пример unit-файла:**

```ini
[Unit]
Description=My Web App
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=app
WorkingDirectory=/opt/app
ExecStart=/opt/app/bin/server --port 8080
Restart=on-failure
RestartSec=3
MemoryMax=512M

[Install]
WantedBy=multi-user.target
```

Секция `[Install]` и определяет, что делает `enable`: куда кладётся симлинк (`WantedBy=multi-user.target` → `/etc/systemd/system/multi-user.target.wants/`).

---

### Включен, но лежит

Главная мысль главы: **enabled ≠ active**.

- **enabled** — симлинк в `.wants`-каталоге есть, значит, при загрузке юнит **попытаются** запустить;
- **active (running)** — процесс сейчас работает;
- **inactive (dead)** — не запущен;
- **failed** — попытка запуска завершилась ошибкой;
- **activating (auto-restart)** — идёт цикл перезапусков;
- **static** — у юнита нет секции `[Install]`, его запускают другие юниты (нельзя `enable`);
- **masked** — юнит полностью заблокирован (симлинк в `/dev/null`), его нельзя запустить даже вручную.

```bash
systemctl list-unit-files --type=service   # enabled/disabled/static/masked
systemctl mask nginx                       # запретить запуск
systemctl unmask nginx
```

**Зависимости и порядок запуска:**

| Директива | Смысл |
|---|---|
| `Wants=` | мягкая зависимость: попробовать запустить, но если зависимость не поднялась — юнит всё равно стартует |
| `Requires=` | жёсткая зависимость: если зависимость не запустилась, юнит тоже не запустится |
| `BindsTo=` | сильнее `Requires`: при остановке зависимости юнит тоже останавливается |
| `PartOf=` | остановка/перезапуск «родителя» затрагивает юнит |
| `After=` | только **порядок**: запускать после указанного юнита |
| `Before=` | запускать раньше указанного юнита |

**Ловушка `network.target`.** Многие пишут:

```ini
After=network.target
```

и думают, что сеть готова. На деле `network.target` означает лишь, что **сетевой стек инициализирован**, а не то, что интерфейс получил IP-адрес и есть связь. Если сервису нужен реально настроенный сетевой интерфейс, используется `network-online.target`:

```ini
[Unit]
After=network-online.target
Wants=network-online.target
```

`Wants=` нужен, чтобы цель была притянута к запуску (сам по себе `After=` не тянет зависимость). `network-online.target` активируется через `systemd-networkd-wait-online.service` или `NetworkManager-wait-online.service`.

---

### Автоперезапуск

Директива `Restart=` в секции `[Service]`:

| Значение      | Когда перезапускать                                                                                                                  |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------ |
| `no`          | никогда (по умолчанию)                                                                                                               |
| `always`      | всегда, при любом завершении (включая `systemctl stop`? нет — при штатном `stop` не перезапускает; но при любом падении/выходе — да) |
| `on-success`  | только при коде выхода 0                                                                                                             |
| `on-failure`  | при ненулевом коде, сигнале, таймауте, watchdog                                                                                      |
| `on-abnormal` | при сигнале, таймауте, watchdog (без обычных ошибок)                                                                                 |
| `on-abort`    | только при необработанном сигнале                                                                                                    |
| `on-watchdog` | только по срабатыванию watchdog                                                                                                      |

Дополнительно:
- **`RestartSec=`** — пауза перед перезапуском (например, `3s`);
- **`StartLimitIntervalSec=`** и **`StartLimitBurst=`** (в секции `[Unit]`) — ограничитель частоты попыток: сколько раз можно запустить юнит за интервал (по умолчанию 5 попыток за 10 секунд в современных версиях systemd);
- **`ExecStartPre=`**, **`ExecStartPost=`** — команды до/после старта.

```bash
systemctl show nginx -p Restart -p RestartUSec -p StartLimitBurst -p StartLimitIntervalSec
```

---

### Почему systemd сдался

Если сервис падает сразу после старта, `Restart=always` превращает это в бесконечный цикл. systemd это замечает и **перестаёт перезапускать**, чтобы не грузить систему. В статусе появляется:

```
Active: failed (Result: start-limit-hit)
...
start request repeated too quickly
```

или

```
nginx.service: Start request repeated too quickly.
nginx.service: Failed with result 'start-limit-hit'.
```

**Как исправить:**

1. Найти настоящую причину падения (а не просто перезапустить):
   ```bash
   journalctl -u myservice -n 100 --no-pager
   ```
   Типичные причины: нет каталога/прав, занят порт (`Address already in use`), битый конфиг, отсутствует зависимость, не хватает памяти.
2. Сбросить счётчик неудачных попыток:
   ```bash
   systemctl reset-failed myservice
   ```
3. Запустить снова:
   ```bash
   systemctl start myservice
   ```
4. При необходимости поднять лимит (осознанно, если сервис может падать временно):
   ```ini
   [Unit]
   StartLimitIntervalSec=60
   StartLimitBurst=10
   ```
   или отключить ограничение (`StartLimitIntervalSec=0`), но это лечит симптом, а не причину.

---

### Зелёный, но не работает

`systemctl status` показывает `active (running)`, а сайт не отвечает. Почему так бывает:

- **`Type=simple`** (по умолчанию) — systemd считает сервис запущенным **сразу после `execve`**, не проверяя, что приложение открыло порт и готово принимать запросы. Процесс жив → статус зелёный, даже если он завис на инициализации или слушает не тот порт.
- **`Type=forking`** — родительский процесс завершается, а systemd считает запущенным дочерний; без PIDFile возможны ошибки.
- **`Type=exec`** — как simple, но дожидается успешного `execve` (ловит ошибки запуска бинарника).
- **`Type=notify`** — приложение само сообщает systemd о готовности через `sd_notify()` (например, `READY=1`); самый честный вариант для демонов, поддерживающих протокол.
- **`Type=dbus`** — готовность по получению имени в D-Bus.
- **`Type=oneshot`** — для одноразовых задач, завершается и переходит в `inactive (dead)`.
- **`Type=idle`** — запуск откладывается до завершения других задач.

**Как убедиться, что сервис реально работает:**

```bash
# Проверить, слушает ли процесс порт
ss -tulpn | grep 8080

# Проверить ответ приложения
curl -fsS http://127.0.0.1:8080/health

# Посмотреть, что реально запущено
systemctl status myservice
ps -ef | grep myservice
```

**Решения:**
- перевести сервис на `Type=notify` (если приложение умеет) + `WatchdogSec=` для контроля зависаний;
- добавить `ExecStartPost=` с проверкой готовности (healthcheck);
- использовать внешний мониторинг (проверка порта/HTTP);
- `Type=exec` вместо `simple`, чтобы хотя бы ошибки `execve` не терялись.

---

### 14:46 — Журнал

**journalctl** — основной инструмент чтения логов systemd.

| Команда | Что делает |
|---|---|
| `journalctl` | весь журнал (pager) |
| `journalctl -u nginx` | лог конкретного юнита |
| `journalctl -u nginx -f` | «хвост» в реальном времени |
| `journalctl -u nginx -n 100 --no-pager` | последние 100 строк без пейджера |
| `journalctl -u nginx -p err` | только ошибки и выше (emerg, alert, crit, err) |
| `journalctl -b` | только с текущей загрузки |
| `journalctl -b -1` | с предыдущей загрузки |
| `journalctl --since "10 min ago"` | за последние 10 минут |
| `journalctl --since "2026-12-21 10:00" --until "11:00"` | за интервал |
| `journalctl -k` | сообщения ядра (аналог `dmesg`) |
| `journalctl -xeu nginx` | с пояснениями и расшифровкой ошибок |
| `journalctl -o verbose` | все поля события |
| `journalctl -p err -b --no-pager` | ошибки текущей загрузки |
| `journalctl --disk-usage` | сколько занимает журнал |
| `journalctl --vacuum-size=500M` | подчистить журнал |
| `journalctl -u nginx -o json-pretty` | JSON для анализа |

**Где хранится журнал:**
- `/run/log/journal/` — в памяти (volatile), теряется при перезагрузке;
- `/var/log/journal/` — на диске (persistent), переживает перезагрузки.

Чтобы логи сохранялись после ребута, нужно создать каталог `/var/log/journal` (или включить `Storage=persistent` в `/etc/systemd/journald.conf`):

```bash
sudo mkdir -p /var/log/journal
sudo systemd-tmpfiles --create --prefix /var/log/journal
sudo systemctl restart systemd-journald
```

Ротация и лимиты в `/etc/systemd/journald.conf`:
```ini
[Journal]
Storage=persistent
SystemMaxUse=1G
SystemKeepFree=500M
MaxRetentionSec=30day
```

**Сигнал 9 (SIGKILL) от ядра.** Если процесс был убит сигналом 9 и это сделал не администратор, а ядро — почти наверняка сработал **OOM killer** (Out-Of-Memory). В журнале:

```
kernel: Out of memory: Killed process 12345 (java) total-vm:... 
kernel: Memory cgroup out of memory: Killed process 12345 (java)
```

Искать так:
```bash
journalctl -k -b | grep -i -E "out of memory|killed process|oom"
dmesg -T | grep -i -E "oom|killed process"
```

В `systemctl status` это видно как `Result: oom-kill` или `signal=KILL`.

---

### 17:06 — Кто съел память

Инструменты, чтобы понять, какой сервис/группа процессов ест память:

```bash
# Топ cgroups по памяти (аналог top, но по группам systemd)
systemd-cgtop
systemd-cgtop -m          # сортировка по памяти

# Дерево cgroups
systemd-cgls

# Память конкретного сервиса
systemctl status myservice
systemctl show myservice -p MemoryCurrent -p MemoryMax -p MemoryHigh

# Текущее потребление из cgroup-файлов
cat /sys/fs/cgroup/system.slice/myservice.service/memory.current
cat /sys/fs/cgroup/system.slice/myservice.service/memory.max

# Кто в системе ест память
ps aux --sort=-%mem | head -15
```

**Как работает OOM killer:** ядро (или cgroup) выбирает жертву по **oom_score** (badness) — учитываются объём памяти, привилегии, длительность работы и т. д. Если у сервиса задан `MemoryMax`, то при превышении лимита OOM-killer убивает процесс **внутри этой cgroup**, не задевая остальную систему. В этом и плюс cgroups: падает один сервис, а не весь сервер.

---

### 18:44 — Таймеры и лимит памяти

**systemd timers** — замена cron. Таймер состоит из пары файлов: `backup.timer` (расписание) и `backup.service` (что запускать).

```ini
# /etc/systemd/system/backup.timer
[Unit]
Description=Run backup daily

[Timer]
OnCalendar=*-*-* 03:30:00
Persistent=true
Unit=backup.service

[Install]
WantedBy=timers.target
```

```ini
# /etc/systemd/system/backup.service
[Unit]
Description=Backup

[Service]
Type=oneshot
ExecStart=/usr/local/bin/backup.sh
```

Ключевые директивы `[Timer]`:
- **`OnCalendar=`** — расписание в формате календаря (`daily`, `weekly`, `*-*-* 03:30:00`, `Mon..Fri 09:00`);
- **`OnBootSec=`** — через сколько после загрузки;
- **`OnUnitActiveSec=`** — периодически после последнего запуска;
- **`OnActiveSec=`** — через сколько после активации таймера;
- **`Persistent=true`** — если машина была выключена в момент срабатывания, выполнить задачу при следующем включении;
- **`AccuracySec=`** — допустимая задержка (по умолчанию 1 мин).

Управление:
```bash
systemctl list-timers --all
systemctl enable --now backup.timer
systemctl status backup.timer
systemd-analyze calendar "*-*-* 03:30:00"   # проверить расписание
```

**Лимиты памяти (и не только) для сервиса в `[Service]`:**

```ini
[Service]
MemoryHigh=384M     # мягкий лимит: при превышении процессы начинают тормозить (reclaim)
MemoryMax=512M      # жёсткий лимит: при превышении OOM-killer убивает процесс
MemorySwapMax=0     # запрет swap для сервиса
CPUQuota=50%        # не более 50% одного ядра
TasksMax=100        # максимум процессов/потоков
```

`MemoryHigh` — «предупреждение»: ядро активнее вытесняет страницы, процесс замедляется. `MemoryMax` — «стена»: превышение ведёт к OOM-kill внутри cgroup.

Проверка и временный запуск:
```bash
systemctl daemon-reload
systemctl restart myservice
systemctl show myservice -p MemoryMax -p MemoryHigh -p MemoryCurrent

# Быстрый эксперимент без правки юнита
systemd-run --scope -p MemoryMax=100M stress-ng --vm 1 --vm-bytes 200M
```

---

### 20:30 — За что его ненавидят

Претензии критиков systemd:

1. **Нарушение философии Unix** «одна программа — одна задача». systemd — это уже не просто init, а целая платформа: journald, logind, networkd, resolved, timesyncd, udevd, tmpfiles, homed, systemd-nspawn, cgroups-менеджмент, D-Bus API.
2. **Монолитность и связность**: компоненты сильно связаны, заменить один journald на syslog без последствий сложно.
3. **Сложность отладки**: декларативные юниты, десятки директив, неочевидные порядки зависимостей и target'ов.
4. **Бинарный журнал**: `journalctl` вместо `grep` по текстовым файлам; хотя есть `journalctl -o export` и пересылка в syslog.
5. **Linux-only**: опирается на cgroups, namespaces, специфичные API ядра — не переносится на BSD/macOS (там свои init).
6. **Темп изменений и «поглощение» проектов**: systemd-resolved/networkd перетягивают функции у NetworkManager, dhcpcd и т. д., что вызывает конфликты и недовольство.
7. **Политика и вкус**: фигура Линуса/Леннарта Поттеринга, спорные решения (например, `systemd-homed`, интеграция с загрузчиком), «systemd поглощает дистрибутив».

Плюсы, которые признают даже критики: быстрый параллельный старт, реальные зависимости, cgroups, перезапуск, socket activation, единые инструменты.

---

### 22:10 — Как раскололся Debian

- В **2014 году** Technical Committee Debian принял решение о переходе на systemd по умолчанию (после долгих споров; несогласные мейнтейнеры, включая Яна Джексона, покинули проект).
- Часть сообщества восприняла это как навязанное решение и основала **Devuan** — форк Debian без systemd (init по умолчанию — sysvinit/OpenRC), первый стабильный релиз — **2017** (Ascii).
- Другие дистрибутивы: **Arch** и **Fedora** перешли на systemd раньше (2011–2012), **Ubuntu** — с 15.04, **openSUSE** — с 12.1, **Slackware** остался на SysV/OpenRC, **Gentoo** даёт выбор, **Alpine** использует OpenRC/BusyBox.
- Раскол затронул и сообщество: часть проектов (например, GNOME) стала жёстко зависеть от systemd-компонентов (logind), что усложнило жизнь дистрибутивам без systemd.

---

### 22:48 — Почему systemd победил

1. **Простота описания сервисов**: unit-файл на 10 строк вместо shell-скрипта с `start/stop/status` и pid-файлами.
2. **Скорость загрузки**: параллельный запуск и сокет-активация сократили время старта в разы.
3. **Настоящие зависимости**: `After/Wants/Requires` вместо условных заголовков LSB.
4. **cgroups «из коробки»**: учёт ресурсов, лимиты (`MemoryMax`, `CPUQuota`), изоляция и убийство OOM только внутри сервиса.
5. **Встроенный перезапуск** и watchdog — не нужны сторонние супервизоры.
6. **Единый журнал**: `journalctl` собирает логи ядра, сервисов, контейнеров, с фильтрами по юниту/приоритету/времени.
7. **Таймеры** как замена cron с календарным синтаксисом, `Persistent`, логированием в journal.
8. **Стандартизация и экосистема**: документация, `systemd-analyze`, `systemd-run`, интеграция с контейнерами (systemd-nspawn), поддержка почти всех крупных дистрибутивов.
9. **Эффект колеи**: когда systemd есть везде, писать и поддерживать «без systemd» дороже.

---

### 23:48 — Итоги

- **systemd — PID 1** и менеджер сервисов, пришедший на смену SysV init и Upstart.
- **`start` ≠ `enable`**: `start` запускает сейчас, `enable` включает автозапуск через `.wants`-симлинк; `enable --now` делает оба.
- **Зависимости:** `Wants` — мягкая, `Requires` — жёсткая, `After` — только порядок; `network.target` не гарантирует сеть — нужен `network-online.target` + `Wants=`/`After=`.
- **Перезапуск:** `Restart=` + `RestartSec=`; при частых падениях срабатывает `StartLimitBurst` → `start-limit-hit`; лечится поиском причины, `reset-failed`, при необходимости — изменением лимитов.
- **`active (running)` ≠ приложение работает**: `Type=simple` даёт зелёный статус сразу после запуска процесса; проверяйте порт и HTTP, используйте `Type=notify`/`WatchdogSec`/`ExecStartPost`.
- **Журнал:** `journalctl -u`, `-f`, `-p`, `-b`, `-k`, `-x`; постоянное хранение — `/var/log/journal` или `Storage=persistent`; SIGKILL от ядра — смотрите OOM в `journalctl -k`.
- **Память:** `systemd-cgtop`, `systemd-cgls`, `MemoryMax`/`MemoryHigh`, `MemoryCurrent`; OOM убивает процесс внутри cgroup с превышенным лимитом.
- **Таймеры:** `.timer` + `.service`, `OnCalendar=`, `Persistent=true`, `systemctl list-timers`.
- **Критика:** монолитность, Linux-only, бинарный журнал, поглощение функций; **победа:** скорость, зависимости, cgroups, единый журнал, таймеры, стандартизация.

---

### Шпаргалка команд

```bash
# Управление
systemctl start|stop|restart|reload UNIT
systemctl enable --now UNIT
systemctl disable UNIT
systemctl mask|unmask UNIT
systemctl daemon-reload
systemctl reset-failed UNIT

# Состояние
systemctl status UNIT
systemctl is-active UNIT
systemctl is-enabled UNIT
systemctl --failed
systemctl list-unit-files --type=service
systemctl list-dependencies UNIT
systemctl show UNIT -p MemoryCurrent -p MemoryMax -p Restart
systemd-analyze blame
systemd-analyze critical-chain UNIT

# Журнал
journalctl -u UNIT -n 100 --no-pager
journalctl -u UNIT -f
journalctl -u UNIT -p err -b
journalctl -k -b | grep -iE "out of memory|killed process"
journalctl --disk-usage
journalctl --vacuum-size=500M

# Память и cgroups
systemd-cgtop -m
systemd-cgls
cat /sys/fs/cgroup/system.slice/UNIT.service/memory.current

# Таймеры
systemctl list-timers --all
systemd-analyze calendar "*-*-* 03:30:00"
```

### Чек-лист диагностики «сервис не работает»

1. `systemctl status UNIT` — статус, код выхода, последние строки лога.
2. `systemctl is-enabled UNIT` — включён ли автозапуск?
3. `journalctl -u UNIT -n 100 --no-pager` — в чём ошибка?
4. `systemctl cat UNIT` — правильный ли `Type=`, `ExecStart=`, зависимости?
5. `ss -tulpn | grep PORT` и `curl` — реально ли приложение слушает и отвечает?
6. `systemctl --failed` — не упало ли что-то ещё?
7. `journalctl -k -b | grep -i oom` — не убил ли процесс OOM-killer?
8. `systemctl reset-failed UNIT` + `systemctl start UNIT` — после устранения причины.
9. `systemd-analyze critical-chain UNIT` — если проблема в порядке запуска/зависимостях.