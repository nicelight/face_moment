---
description: План контейнерного развёртывания Face Moment на nskserver, переноса данных и последующих обновлений.
status: active
last_updated: 2026-11-30
source_of_truth:
  - .memory-bank/runbooks/nskserver-deployment.md
---
# Развёртывание Face Moment на nskserver

Это план для согласованного окна работ. Действующий маршрут и состояние
production сначала подтвердить на месте. Процедура и проверенная история
`face-pc:/opt/face-moment` находятся в [runbook face-pc](server-deployment.md).
Основной публичный адрес после смены домена — `https://face.moment-studio.ru`.
TLS завершается на VPS, приложение доступно VPS через FRP и внутренний Caddy
на loopback. Сохраните `https://face-moment.ru` как полноценный адрес
приложения для уже выданных QR. [VPS Caddy и FRP](vps-caddy.md).

## Параметры установки на nskserver

Для действующей установки WSS-клиент `face-moment-frpc.service` включён
в автозагрузку. Его конфиг — `/etc/face-moment/frpc.toml`, бинарник —
`/usr/local/libexec/face-moment/frpc`. В конфиге задайте `face-moment.ru`
как `serverAddr` и `transport.tls.serverName` (WSS, порт 443;
Caddy передаёт `/~!frp` на frps). Старый WSS-хост
`face-time.moment-studio.ru` не разрешается в DNS. Для действующей
установки в командах ниже используйте имя и пути этой службы; примеры
подготовки отдельного клиента относятся к переносу.

Проверка после обновления включает `systemctl is-active face-moment-frpc`
на nskserver и HTTP 200 снаружи на `/site`, `/backend/healthz` и
`/realtime/healthz` на обоих публичных доменах. Если локальный
`127.0.0.1:8443` отвечает, а домен возвращает 502, проверьте журнал
FRP-клиента и слушатель `127.0.0.1:18443` на VPS.

- Исходники: `igorprod:/srv/projects/facemoment`; на nskserver — архивы
  коммитов в `/srv/face-moment/releases/<SHA>`. Единственный Compose-проект:
  `face-moment`.
- Host работает с SELinux Enforcing и Docker SELinux. Добавляйте
  `-f "$root/shared/selinux.yaml"` после основного Compose-файла в
  команды `dc` ниже. На nskserver этот override оставляет bind mounts
  read-only и добавляет общий SELinux label (`:ro,z`) для models в
  `initialize-venue`, `backend`, `background-worker`, `realtime` и
  выделенный label (`:ro,Z`) для `./deploy/Caddyfile` в edge. Не
  отключайте SELinux и не relabel общие каталоги вне Face Moment.
- На VPS используется существующий upstream `127.0.0.1:18443`, на
  nskserver — отдельная служба `face-moment-frpc.service`. Её единственный
  proxy связывает этот порт VPS с `127.0.0.1:8443` на nskserver; SSH proxy
  не создаётся. FRP 0.70.1, конфиг `/etc/face-moment/frpc.toml`, токен
  передаётся через systemd LoadCredential. Конфигурацию Caddy и frps на VPS
  для подключения к свободному слоту менять не нужно.
- Если нужен замер FRP peer перед подключением, откройте TCP-сокет с
  nskserver на `127.0.0.1:8443` и в сетевом namespace edge проверьте peer
  через `ss`; frpc использует тот же локальный адрес подключения. Не
  доверяйте всей подсети. Пересоздайте только edge после правки
  `FACE_MOMENT_FRP_PROXY_IP`; при смене Docker-сети повторите замер.

## Preflight

Наблюдения оператора перед подготовкой плана: batch-mode SSH с igorprod
работал, `sudo -n docker compose version` показал v5.8.0, на loopback
`:3000` наблюдался ReelMe, на общем для `/srv` и Docker корневом разделе
было около 48 GiB свободно, `/srv/face-moment` отсутствовал. Перед работами
повторить проверку с igorprod:

```bash
ssh -o BatchMode=yes nskserver '
  set -eu
  id
  sudo -n docker compose version
  sudo -n docker buildx version
  sudo -n docker info --format "{{.DockerRootDir}} {{.OSType}}/{{.Architecture}}"
  df -h /srv "$(sudo -n docker info --format "{{.DockerRootDir}}")"
  free -h
  sudo -n ss -ltnp
  ip route
  sudo -n docker network ls
  sudo -n docker network ls -q | xargs -r sudo -n docker network inspect \
    --format "{{.Name}} {{range .IPAM.Config}}{{.Subnet}} {{end}}"
  sudo -n docker compose ls --all
  sudo -n docker ps -a --format "{{.Names}} {{.Ports}}"
  sudo -n docker volume ls --filter label=com.docker.compose.project=face-moment
  if test -e /srv/face-moment; then ls -ld /srv/face-moment; fi
'
```

При первом запуске подтвердите свободный `127.0.0.1:8443` и отсутствие пересечений между
[подсетью Compose](../../compose.yaml), LAN/VPN и Docker-сетями. Сверить место
для образов, моделей, двух наборов данных при репетиции и временных копий с
резервом для ReelMe. Найденный проект `face-moment`, его volumes или каталог
сначала сопоставить с владельцем и данными. Все операции Compose ограничить
именем проекта. Избегать общих prune, перезапуска Docker и изменений ReelMe,
его порта, сети или volumes.

До выбора сценария зафиксировать фактический upstream VPS, владельца
`127.0.0.1:18443`, доступность действующего сайта и отдельный доступ для
восстановления FRP. На подтверждённом VPS выполните `sudo ss -ltnp`, проверьте
`systemctl is-active caddy frps` и TCP/HTTPS до действующего upstream,
сверьте загруженную конфигурацию и DNS по [runbook VPS](vps-caddy.md).
На текущем хосте Face Moment зафиксируйте ревизию, IDs работающих образов,
Compose-проект, имена и фактические монтирования обоих хранилищ, активные
таймеры и другие писатели. Через штатный интерфейс и read-only инвентаризацию
определите площадки, аккаунты, дисплеи, фото, заказы и данные в MinIO.
При наличии данных перенос обоих хранилищ обязателен по умолчанию.
Пустой запуск допустим после подтверждения владельцем, что переносить нечего.
Права на systemd/FRP и на VPS подтвердите отдельно от sudo для Docker.

## Подготовка релиза и runtime

На igorprod в `/srv/projects/facemoment` выберите полный SHA проверенного
коммита из `https://github.com/nicelight/face_moment.git`. Запустите
`bash scripts/smoke-runtime.sh` из чистого дерева **этого SHA** с отдельными
тестовыми моделями по [packaged smoke](local-test-deployment.md#packaged-smoke).
Smoke использует временные volumes и fixture secrets. Следующие команды
передают только tracked snapshot, поэтому nskserver не нужны учётные данные
GitHub. Заранее проверьте доступ BuildKit к registry и репозиториям зависимостей.

```bash
set -euo pipefail
git remote get-url origin
read -r -p 'Reviewed commit SHA: ' release
test "$(git rev-parse --verify "${release}^{commit}")" = "$release"

# Один раз, после проверки владельца пути.
ssh -o BatchMode=yes nskserver '
  set -eu
  sudo -n install -d -m 0750 -o "$(id -u)" -g "$(id -g)" \
    /srv/face-moment /srv/face-moment/releases
  install -d -m 0700 /srv/face-moment/shared
'

git archive --format=tar "$release" |
  ssh -o BatchMode=yes nskserver "set -eu
    cd /srv/face-moment/releases
    test ! -e '$release'
    staging=\$(mktemp -d .incoming.XXXXXXXX)
    trap 'rm -rf -- \"\$staging\"' EXIT
    tar -xf - -C \"\$staging\"
    mv -T -- \"\$staging\" '$release'"
```

В `/srv/face-moment/shared/production.env` (режим `0600`, владелец
SSH-оператор) храните настройки и секреты вне дерева релиза. Модели разместите
в `/srv/face-moment/models` и задайте этот абсолютный путь в
`FACE_MOMENT_MODEL_DIR`. Проверьте чтение файлов UID 10001 через
read-only mount и доступ Docker к каталогу. Сверьте metadata, хеши и все модели
committed serving revisions восстанавливаемых площадок. В пустой базе
initializer использует SFace. Сохраните существующие DB/S3 credentials,
имя базы и bucket, секреты QR и архивных ссылок, публичные URL и операционные
тайминги. Для первого переключения оставьте fail-closed
`FACE_MOMENT_FRP_PROXY_IP=192.0.2.1` до замера на nskserver. Проверяйте права и наличие значений без вывода секретов. Настройки,
модели и staff bootstrap описаны в [runbook face-pc](server-deployment.md#required-inputs-before-changing-either-host),
[Staff Access](../domains/staff-access.md) и [Photo Processing](../domains/photo-processing.md#model-asset-admission).

На nskserver в bash задайте контекст и соберите единый образ приложения
до переключения. Используйте один операторский сеанс на релиз.

```bash
set -euo pipefail
root=/srv/face-moment
read -r -p 'Reviewed commit SHA: ' release
[[ "$release" =~ ^[0-9a-f]{40}$ ]]
test -f "$root/releases/$release/compose.yaml"
project=face-moment
env_file="$root/shared/production.env"
image="face-moment:$release"

d() { sudo -n docker "$@"; }
dc() {
  sudo -n env FACE_MOMENT_IMAGE="$image" docker compose -p "$project" \
    --env-file "$env_file" -f "$root/releases/$release/compose.yaml" -f "$root/shared/selinux.yaml" "$@"
}

dc config --quiet
dc config --services
dc config --images
# Собирать один раз для SHA. Уже построенный тег сверить с журналом релиза.
if ! d image inspect "$image" >/dev/null 2>&1; then
  dc build backend
fi
d image inspect --format '{{.Id}}' "$image"
dc pull --policy missing postgres edge
d image inspect minio/minio:RELEASE.2025-04-22T22-12-26Z >/dev/null
```

Закреплённый MinIO не выдавался публичными registry Docker Hub и Quay
при первом развёртывании. На nskserver контейнер собран локально из
[официального бинарника и SHA-256 этого же выпуска](https://github.com/minio/minio/releases/tag/RELEASE.2025-04-22T22-12-26Z)
без смены версии. Для повторной установки: скачать
`minio.linux-amd64.RELEASE.2025-04-22T22-12-26Z` и одноимённый
`.sha256sum` в отдельный временный каталог, сверить SHA-256, сохранить
бинарник как `minio` с режимом `0755`. Создать Dockerfile из трёх строк:
`FROM scratch`, `COPY minio /minio`, `ENTRYPOINT ["/minio"]`. Выполнить
`sudo -n docker build -t minio/minio:RELEASE.2025-04-22T22-12-26Z .` в том
каталоге. Не перетягивать этот тег при обычном обновлении приложения.

У production проекта `face-moment` постоянные volumes
`face-moment_postgres-data` и `face-moment_minio-data`. Запишите SHA,
ID приложения и зависимостей, идентичность моделей и ссылку на защищённую
копию применённых настроек. Храните прежний релиз и его образы. При переносе
первым кандидатом выбирайте уже работающий релиз с совместимыми версиями
PostgreSQL/pgvector и MinIO, по возможности с теми же версиями и образами.
Смену движка хранения проводите отдельно. Сверяйте IDs запущенных контейнеров
перед переключением, включая контейнеры хранилищ.

## Перенос или резервная копия перед обновлением

Сделайте согласованную холодную пару копий для окна работ. Согласуйте место
хранения, доступ, срок удаления и поведение при restore с учётом retention и
удалений. Копии могут содержать персональные данные. Это разовая операция
переноса/обновления в рамках окна. [Границы восстановления пилота](../architecture/system-architecture.md#deployment-and-recovery).

1. Отведите публичный и прямой ingress в согласованный режим обслуживания.
   Остановите приём новых загрузок, поиск, создание заказов и уведомления
   provider. Дождитесь завершения активной обработки и согласуйте доставку
   или сверку платежных событий, если интеграция включена. Остановите timer
   очистки и дождитесь завершения его service и прочих one-off/ручных jobs.
   [Управление retention](diagnostic-retention.md).
2. На источнике используйте Compose действующего релиза. Для face-pc
   функции `d() { docker "$@"; }` и
   `dc() { (cd /opt/face-moment && docker compose "$@"); }` соответствуют
   исторической установке. Сверьте mounts с фактическими volumes и убедитесь,
   что внешних писателей нет. Перед остановкой сохраните image IDs обоих
   storage-контейнеров. Для обновления используйте прежний SHA в `dc` до
   получения копии. Остановите edge и пишущие роли, затем PostgreSQL и MinIO.
   По `dc ps -a` и журналам подтвердите штатную остановку обоих хранилищ.
3. Из одного периода остановки выгрузите обе файловые копии. Пример для
   штатных локальных volumes в проекте `face-moment`. Если монтирования
   отличаются, сначала подготовьте и проверьте эквивалентную процедуру.
   Используйте сохранённый локальный PostgreSQL image ID как изолированный
   инструмент архивации после проверки `tar --version` (GNU tar).

```bash
set -euo pipefail
umask 077
backup=$(mktemp -d "${HOME}/face-moment-transfer.XXXXXXXX")
tool_image=$(d inspect --format '{{.Image}}' "$(dc ps -aq postgres)")
d run --rm --pull=never --network none --entrypoint tar "$tool_image" --version

dc stop -t 60 edge backend background-worker realtime
dc stop -t 60 postgres minio
dc ps -a
for service in postgres minio; do
  state=$(d inspect --format '{{.State.OOMKilled}} {{.State.ExitCode}}' "$(dc ps -aq "$service")")
  test "$state" = 'false 0'
done
for store in postgres-data minio-data; do
  volume="face-moment_$store"
  d volume inspect "$volume" >/dev/null
  running=$(d ps -q --filter "volume=$volume")
  test -z "$running"
  d run --rm --pull=never --network none --user 0 --entrypoint tar \
    --mount "type=volume,src=$volume,dst=/data,readonly" \
    "$tool_image" --numeric-owner -C /data -cpf - . > "$backup/$store.tar"
done
(cd "$backup" && sha256sum postgres-data.tar minio-data.tar > SHA256SUMS)
```

Запишите отдельно source SHA, версии хранилищ, время остановки и
контрольные результаты инвентаризации. Передайте оба файла и манифест по SSH
(например `scp -r "$backup" nskserver:/srv/face-moment/shared/`, если доступ
с источника подтверждён, иначе через защищённый каталог на igorprod).
На получателе проверьте `(cd "$backup" && sha256sum -c SHA256SUMS)`,
где `backup` теперь указывает на путь полученной пары.

### Репетиция и восстановление пары

До cutover восстановите предварительную пару в изолированный
`face-moment-rehearsal` на nskserver. Для подготовки этой пары действующий
источник верните в работу после снятия копии. На прежнем релизе используйте
`dc start --wait postgres minio`, затем
`dc start --wait backend background-worker realtime edge`. Повторите проверки
и возобновите прежний timer и ingress. Перед переносом потребуется
новая финальная пара после остановки источника. Для репетиции задайте в
контексте выше `project=face-moment-rehearsal` и отдельный закрытый `env_file`.
В нём выберите свободный loopback-порт и непересекающиеся
`FACE_MOMENT_PRIVATE_SUBNET`, `FACE_MOMENT_PRIVATE_DYNAMIC_RANGE` и
`FACE_MOMENT_TRUSTED_PROXY_IP` по схеме [Compose](../../compose.yaml).
Оставьте provider/SMTP выключенными, не привязывайте FRP и не включайте
cleanup timer. Для репетиции обновления примените к копии планируемые
миграции, проверьте совместимость rollback и измерьте время.

Восстанавливайте только в подтверждённые пустые volumes выбранного проекта.
Следующий блок применим и к финальной паре при первом переносе. Он не
накатывает данные поверх существующих файлов. После частичного сбоя
остановитесь и выделите чистые целевые volumes по согласованной процедуре.

```bash
set -euo pipefail
(cd "$backup" && sha256sum -c SHA256SUMS)
dc create --no-build postgres minio
tool_image=$(d inspect --format '{{.Image}}' "$(dc ps -aq postgres)")
for store in postgres-data minio-data; do
  volume="${project}_$store"
  d volume inspect "$volume" >/dev/null
  running=$(d ps -q --filter "volume=$volume")
  test -z "$running"
  d run --rm --pull=never --network none --user 0 --entrypoint sh \
    --mount "type=volume,src=$volume,dst=/data" "$tool_image" \
    -ec 'test -z "$(find /data -mindepth 1 -maxdepth 1 -print -quit)"'
  d run --rm -i --pull=never --network none --user 0 --entrypoint tar \
    --mount "type=volume,src=$volume,dst=/data" \
    "$tool_image" --numeric-owner -C /data -xpf - < "$backup/$store.tar"
done
```

Запустите кандидат по следующему разделу. Сверьте площадки, права,
дисплеи, состояние очереди и заказов, откройте через авторизованный интерфейс
несколько перенесённых фото и ZIP, если они есть. Проверьте доступность
объектов для выбранных записей PostgreSQL. Сохраните результат и время
репетиции. До решения о cutover источник остаётся рабочим; удаление
временных копий и репетиционных volumes ограничить проверенными путями
и проектом репетиции.

## Локальный запуск и готовность

Репетицию выполните до переключения. Для первого переноса после её успешного
прохождения повторите холодное копирование и восстановление финальной пары
в production project. Исходные роли и timer остаются остановленными.
Для подтверждённого пустого запуска выполняйте этот блок сразу в
production project. Для обновления используйте существующие volumes
после снятия согласованной копии. Первый запуск ролей на цели может менять
данные через recovery и фоновые jobs, даже при закрытом ingress.

```bash
dc up -d --no-build --pull never --wait --wait-timeout 120 postgres minio
dc run --rm --no-deps --pull never migrate
dc run --rm --no-deps --pull never initialize-venue
dc up -d --no-deps --no-build --pull never --wait --wait-timeout 180 \
  backend background-worker realtime edge
dc ps
dc exec -T edge caddy validate --config /etc/caddy/Caddyfile

expected=$(d image inspect --format '{{.Id}}' "$image")
for role in backend background-worker realtime; do
  test "$(d inspect --format '{{.Image}}' "$(dc ps -q "$role")")" = "$expected"
done

dc exec -T backend python - <<'PY'
import json
from urllib.request import urlopen

for host, port in [('backend', 8000), ('background-worker', 8001), ('realtime', 8002)]:
    with urlopen(f'http://{host}:{port}/healthz', timeout=5) as response:
        health = json.load(response)
    assert health.get('ready') is True, host
    if host != 'backend':
        assert health.get('production_model_loaded') is True, host
        assert health.get('recovery_completed') is True, host
    print(f'{host}: ready')
PY

edge_port=8443 # Для репетиции подставьте порт из её env.
for path in / /staff/login /client1 /backend/healthz /realtime/healthz; do
  curl -kfSs --max-time 10 -H 'Host: face-moment.ru' \
    "https://localhost:$edge_port$path" -o /dev/null
done
dc port edge 8443
d network inspect "${project}_private" --format '{{.Internal}}'
```

`/healthz` на Caddy проверяет лишь edge. По `dc ps`/Docker mounts проверьте
публикацию только на loopback и отсутствие опубликованных портов у хранилищ
и app-ролей. Сверьте проверяемые маршруты и отказы с
[allowlist Caddy](../../deploy/Caddyfile) и
[packaged smoke](local-test-deployment.md#packaged-smoke). У действующего
стека проверяйте закрытые endpoints анонимным запросом, а storage и модель
через штатные пользовательские сценарии. При ошибке остановите rollout и
посмотрите `dc logs --tail=100 backend background-worker realtime edge`,
сохраняя только очищенные от чувствительных данных сведения.

### Готовность платёжной и почтовой интеграций

`backend` и `realtime` подключены только к сети Compose с `internal: true`.
Даже при успешном DNS и готовности ролей исходящий HTTPS/SMTP может быть
недоступен. Из нужного контейнера проверьте DNS и TCP/TLS до разрешённых
адресов. Пример проверки HTTPS для включённой ЮKassa из backend без
запроса к платёжному API и без ключей:

```bash
dc exec -T backend python - <<'PYTHON'
import socket
import ssl

host = "api.yookassa.ru"
with socket.create_connection((host, 443), timeout=5) as connection:
    with ssl.create_default_context().wrap_socket(connection, server_hostname=host) as tls:
        print(host, tls.version())
PYTHON
```

Для SMTP проверьте DNS, TCP, согласованный TLS/STARTTLS и тестовую доставку. Если нужна egress-конфигурация,
отдельно проверьте и согласуйте ограниченный путь для соответствующей роли,
сохранив изоляцию PostgreSQL/MinIO и доступ к приложению через Caddy.

Для платежей проверьте настройки магазина, тариф, чек,
`YOOKASSA_RETURN_URL`, уведомления на
`https://face-moment.ru/api/public/payments/yookassa`, подтверждение платежа
сервером и выдачу ZIP через согласованный тестовый сценарий. GET на webhook
проверяет регистрацию маршрута, а доставку подтверждает сценарий провайдера.
В этом Compose ключи `ARCHIVE_MAIL_*` из host env не пробрасываются в
backend; для включённой почты требуется проверенная конфигурация контейнера
и тест отправки. Сбой любой включённой интеграции останавливает открытие
трафика. [Исторический аудит настроек](server-deployment.md#payment-readiness-audit--2026-10-31)
и [контракт покупок](../contracts/photo-purchase-api.md).

## Согласованный cutover и public acceptance

1. Согласуйте с владельцем VPS окно, действующий upstream, режим обслуживания
   с доступом операторов к проверочным запросам и быстрый возврат до смены
   авторитетного стека. Сохраните фактическую VPS-конфигурацию. При действующем
   FRP на `:18443` подготовьте для nskserver отдельный **app-only** frpc
   с проверенной версией и токеном, в защищённых файлах. Возьмите
   [шаблон клиента](../../deploy/frp/central/frpc.toml) и
   [unit](../../deploy/frp/central/frpc.service) за основу. Для приложения
   используйте отдельные identity/имена и unit `frpc-face-moment-app`,
   одну запись TCP с `localIP=127.0.0.1`, `localPort=8443`,
   `remotePort=18443`, и прежний WSS-хост. Оставьте proxy SSH `:10022`
   за действующим клиентом. Сверьте совместимость версии с действующим frps.
   Установите unit с отдельными путями конфигурации и токена, выполните
   `sudo -n systemctl daemon-reload` и
   `sudo -n -u frpc env FACE_MOMENT_PUBLIC_HOST=face-moment.ru /usr/local/bin/frpc verify -c /etc/frp/frpc-face-moment-app.toml`.
   Проверьте тот же путь в `ExecStart` и WSS-хост в `EnvironmentFile` unit.
   Переменная с таким именем в шаблоне frpc задаёт адрес WSS-клиента.
   Держите unit остановленным до освобождения `:18443`.
2. После локальной готовности финальной цели проверьте освобождение
   `:18443` на VPS. Остановка прежнего edge может снять listener по FRP
   health check. Если он остаётся занят, в утверждённом окне отключите
   только прежнюю запись приложения с независимым доступом к её хосту,
   сохранив запись SSH. Убедитесь, что старый клиент не возобновит прокси
   приложения при перезапуске. При иной подтверждённой топологии сначала
   согласуйте фактический механизм перевода upstream.
3. При закрытом публичном ingress запустите на nskserver
   `sudo -n systemctl start frpc-face-moment-app`. На VPS проверьте
   `ss -ltn 'sport = :18443'` и
   `curl -kfSs --max-time 5 -H 'Host: face-moment.ru' https://localhost:18443/backend/healthz`.
   Публичный upstream может остаться на том же loopback-порту. Сохраните
   WSS, ACME, HTTP Host, внутренний TLS SNI `localhost`, перезапись XFF
   на VPS и allowlist. Если применялся временный режим обслуживания,
   проверьте VPS-конфигурацию перед reload по [runbook VPS](vps-caddy.md#apply-a-caddy-configuration-change).
4. Через новый реальный FRP-путь измерьте `request.remote_ip` на inner Caddy
   по [процедуре trusted visitor IP](vps-caddy.md#trusted-visitor-ip).
   Сохраните исходный `deploy/Caddyfile` из snapshot. Добавьте только
   временный блок `log` в site block, сохранив маршруты. Используйте
   `dc exec -T edge caddy reload --config /etc/caddy/Caddyfile` и
   `dc logs --tail=30 edge`. Задайте один измеренный `FACE_MOMENT_FRP_PROXY_IP`
   в production env и пересоздайте edge:

   ```bash
   dc up -d --no-deps --no-build --pull never --force-recreate edge
   ```

   Сверьте `FACE_MOMENT_TRUSTED_PROXY_IP` с фиксированным адресом Caddy
   во внутренней сети. С известного внешнего IP отправьте анонимный запрос
   `curl -fsS -H 'X-Forwarded-For: 198.51.100.99' https://face-moment.ru/ -o /dev/null`.
   В inner Caddy сверьте public Host, `request.remote_ip` и
   `request.client_ip` с измеренным peer и известным visitor IP. Затем
   верните исходный Caddyfile, провалидируйте и ещё раз пересоздайте edge.
   При смене Docker-сети или FRP-пути повторите измерение.
5. С разрешения владельца снимите временное ограничение ingress только
   после локальных проверок, сверки данных и проверки нового пути. Извне
   проверьте сертификат без `-k`, HTML и assets, например:

   ```bash
   for host in face.moment-studio.ru face-moment.ru; do
     for path in / /site /client1 /staff/login /backend/healthz /realtime/healthz; do
       curl -fsS --max-time 10 "https://$host$path" -o /dev/null
     done
     curl -sS --max-time 10 -o /dev/null -w '%{http_code}\n' \
       "https://$host/api/phone/session"
   done
   ```

   Ожидайте `401` для анонимной phone session. По текущему
   `PHONE_PURCHASE_URL` проверьте QR redirect и полный QR/phone flow.
   Проверьте staff login, фото/worker, kiosk/Promo и разрешённые сценарии
   публичного поиска/покупки, независимые rate-limit бюджеты двух visitor IP,
   действующий SSH и контрольное состояние ReelMe.
   [Проверки VPS](vps-caddy.md#acceptance-checks).
6. Запишите принятый SHA, время открытия трафика, актуальный источник
   данных и IDs образов. Если app-only unit принят как постоянный,
   `sudo -n systemctl enable frpc-face-moment-app`. При необходимости
   отдельно включите retention на новом хосте после проверок. Для
   [штатного timer](diagnostic-retention.md) нужен стабильный Compose
   context с тем же project, prod env и тегом, что и `dc` выше.
   Адаптируйте и проверьте host unit до активации, оставив старый timer
   выключенным. Штатный unit использует `--project-directory` и сам
   по себе не подхватит эту раскладку releases/shared.

## Обычное обновление на nskserver

1. Повторите preflight, проверку SHA, smoke, перенос snapshot и сборку.
   Зафиксируйте прежний и кандидатный SHA, IDs образов и настройки.
   Сверьте изменения Compose, схемы, model metadata и совместимость прежнего
   образа с новой схемой. Повторите репетицию восстановления и миграции
   на копии, если меняются схема или storage. Подтвердите запас места.
2. В окне работ ограничьте ingress, снимите согласованную пару копий с
   действующего проекта, затем выполните [локальный запуск](#локальный-запуск-и-готовность)
   с новым SHA и тем же именем проекта и volumes. Для штатного code release
   сверяйте storage image IDs после pull с IDs действующих хранилищ до окна.
   При отличии образов или настроек хранилищ отложите их обновление до
   отдельного окна. `--wait` при сбое
   останавливает процедуру, `--wait` сам откат не выполняет.
3. Проверьте локальную готовность, туннель, allowlist и применимые
   интеграции, откройте ingress и повторите public acceptance.
   Обычное обновление сохраняет действующую конфигурацию VPS/FRP.
   Обновите ссылку на принятый SHA в журнале и конфигурацию timer до его
   возобновления. Сохраните прежний комплект для app rollback.

## Смена публичного домена

1. В `/srv/face-moment/shared/production.env` задайте
   `FACE_MOMENT_PUBLIC_HOST=face.moment-studio.ru`. Поставьте Compose и
   внутренний Caddyfile из одного релиза и пересоздайте `edge`. Внутренний
   Caddy принимает `localhost`, `face.moment-studio.ru` и `face-moment.ru`.
2. На VPS проверьте DNS и действительный TLS для обоих публичных доменов.
   Направьте оба домена в тот же upstream `127.0.0.1:18443`, сохраняя
   исходный HTTP Host, SNI `localhost` и перезапись X-Forwarded-For.
   Оставьте на `face-moment.ru` маршрут `/~!frp` к frps на
   `127.0.0.1:7000` и сохраните настройки WSS `face-moment-frpc.service`.
   Публичное имя приложения и имя, используемое FRP-клиентом, настраиваются
   независимо. Сверьте действующую конфигурацию VPS с [шаблоном](../../deploy/frp/vps/Caddyfile)
   перед применением.
3. Если `PHONE_PURCHASE_URL` указывает на прежнюю главную страницу Face
   Moment, обновите его на `https://face.moment-studio.ru/`. Если значение
   отсутствует, до проверки QR согласуйте и задайте целевой HTTPS-адрес для
   QR/CTA. Сохраните согласованную стороннюю витрину, если она настроена.
   При включённых платежах отдельно сверьте
   `YOOKASSA_RETURN_URL` и зарегистрированный у провайдера webhook.
4. Проверьте [public acceptance](#согласованный-cutover-и-public-acceptance)
   на обоих доменах. С действующим QR старого домена проверьте `/q`,
   `/phone` и phone session на том же домене. На киоске проверьте, что
   новый QR результата строится от origin, где открыт киоск. QR в редакторе
   дизайна всегда показывает `https://face.moment-studio.ru`.
5. На каждом киоске проверьте «Текст Promo» в редакторе дизайна. Сохранённый
   макет хранится в localStorage (`face-moment.promo-layout.v1`) отдельно
   для каждого браузерного профиля и origin. Если свой текст содержит
   `face-momet.ru` или `face-moment.ru`, замените только адрес и сохраните
   дизайн. Если меняется origin самого киоска, проверьте раскладку и текст
   на новом origin и перенесите нужные настройки.

## Возврат приложения и восстановление данных

- **Возврат образа на nskserver.** Закройте ingress и остановите writer-роли
  и timer. Сверьте фактическую Alembic-ревизию, совместимость прежнего
  приложения и Caddyfile, текущую модель и volumes. Задайте в `dc` прежний
  `release`, его `image` и совместимые защищённые настройки, сохранив
  актуальные секреты хранилищ и доверенный peer. Если совместимость доказана,
  выполните `dc config --quiet` и
  `dc up -d --no-deps --no-build --pull never --wait --wait-timeout 180 backend background-worker realtime edge`.
  Повторите readiness/public acceptance. Сохраните текущие данные.
- **Сбой миграции или несовместимость схемы.** Оставьте ingress закрытым,
  остановите писателей и сохраните текущее состояние и журналы. Оцените
  исправление вперёд. Restore выполняйте только после решения владельца о
  допустимой потере данных, сверке событий/заказов и последствиях retention.
  Восстановите PostgreSQL и MinIO из одной проверенной пары в чистый
  изолированный комплект, проверьте его перед переводом трафика. Автоматический
  Alembic downgrade, удаление production volumes и восстановление одного
  хранилища независимо от другого исключены.
- **Возврат маршрута при переносе.** Пока подтверждено отсутствие новых
  авторитетных записей после общей точки копии, остановите целевые роли и
  app-only FRP, подтвердите освобождение порта, верните прежний app upstream
  и запустите исходные роли. Восстановите доступ после проверок. После новых
  пользовательских, provider или фоновых записей старый хост устарел.
  Оставьте трафик закрытым или восстановите приложение над актуальными
  данными nskserver. Для обратного переноса нужна новая согласованная пара с
  nskserver и перевод писателя с той же процедурой.
