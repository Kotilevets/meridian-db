# База «Меридиан»

Сквозная учебная база книги «PostgreSQL. Дерево навыков»: на ней выполняются
все примеры, задачи и разборы книги — от первого `SELECT` до периметра доступа
и секционирования. Сервер — PostgreSQL 18.

Сама книга — главы, разборы задач, итоги «Коротко», учебные стенды и эта же
база — открытый репозиторий
[Kotilevets/postgresql-skill-tree](https://github.com/Kotilevets/postgresql-skill-tree).
Здесь — только база: её можно поднять и без книги.

«Меридиан» — вымышленная корпорация: умная доставка дронами, каталог
нейромодулей, биометрический доступ. Данных настоящих людей в базе нет. Имена,
телефоны и города клиентов придуманы, почты — в домене `meridian.example`
(домены `.example` зарезервированы для примеров и никому не принадлежат),
адреса в журнале доступа — из частной сети `10.0.0.0/8`, а биометрические
«шаблоны» — хеши строк вида `meridian-template-N`. Когда книга называет
таблицы `clients` и `biometric_scans` персональными данными и их особой
категорией, это роль данных в учебных задачах, а не настоящие записи.

## Что в репозитории

```text
docker-compose.yml       сервер PostgreSQL 18: контейнер meridian-pg, порт 55438
initdb/10-meridian.sh    первый запуск: база meridian и шаблон meridian_tpl
schema/001_schema.sql    схема: типы, таблицы, ключи, ограничения, комментарии
schema/002_seed.sql      справочники
schema/003_streams.sql   потоки: заказы, платежи, доставки, события, телеметрия
schema/feeds/            файл для загрузки \copy (узел 6.5)
schema/fixtures/         состояния для задач узлов 9.7 и 9.8
dump/meridian.sql        те же данные одним файлом pg_dump
docs/                    ER-схемы
LICENSE                  лицензия MIT
```

Файлы `schema/` — те же, что в книге, байт в байт: `.sql` — с концами строк
CRLF, данные `feeds/` — с LF; `.gitattributes` сохраняет их такими при любых
настройках git.

## Быстрый старт с Docker

Нужен Docker: Docker Desktop в Windows и macOS, Docker Engine в Linux (шаг 1
предисловия). Docker Desktop перед работой должен быть запущен. Из папки
репозитория — все команды `docker compose` выполняются из неё:

```bash
docker compose up -d
```

Это шаги 3 и 4 раздела «Первый час» предисловия одной командой. Первый запуск
скачивает образ `postgres:18` (на диске он займёт несколько сотен мегабайт),
создаёт контейнер `meridian-pg` с сервером на порту 55438 (пароль
пользователя `postgres` — `meridian`) и загружает базу: три файла `schema/`
по порядку в базу `meridian`, затем шаблон `meridian_tpl`, снятый сразу после
загрузки. Когда образ уже скачан, загрузка занимает меньше минуты. Она
закончена, когда в журнале контейнера

```bash
docker logs meridian-pg
```

после строки `PostgreSQL init process complete; ready for start up.` стоит
`database system is ready to accept connections`. Строки с таблицами `setval`
в журнале — это выставляются счётчики идентификаторов, так и должно быть.
Проверка:

```bash
docker exec meridian-pg psql -U postgres -d meridian -c "SELECT count(*) FROM clients"
```

Ответ 300 — база загружена. Дальше — шаг 5 предисловия, подключение:

```bash
docker exec -it meridian-pg psql -U postgres -d meridian --pset border=2 --pset footer=off -v VERBOSITY=verbose
```

и шаг 6, первые два запроса. В Git Bash (окно mintty) перед этой командой
ставят слово `winpty`. Графический клиент — pgAdmin или DBeaver —
подключается так: хост `localhost`, порт 55438, база `meridian`, пользователь
`postgres`, пароль `meridian`.

Сервер слушает порт 55438 на всех сетевых адресах компьютера, как и контейнер
шага 3, — к нему подключаются не только с этой машины, но и из той же сети.
Пользователь `postgres` — суперпользователь, а его пароль `meridian` напечатан
в книге: войти и прочитать или изменить что угодно может любой сосед по сети
в кафе, общежитии, учебной аудитории. Держите в этой базе только учебные
данные, а в сети, которой не доверяете, останавливайте контейнер, как только
закончили работу: `docker stop meridian-pg`.

Команды книги работают как есть: контейнер называется `meridian-pg`,
а каталог `schema` виден в нём как `/tmp/schema`. Поэтому и команда
`docker exec meridian-pg psql -U postgres -d meridian -q -f /tmp/schema/fixtures/<имя>.sql`
из решений узлов 9.7 и 9.8 находит свой файл, и `\copy` узла 6.5 читает
`/tmp/schema/feeds/supplier_feed.csv`. Каталог смонтирован только на чтение,
поэтому первая команда шага 4, `docker cp schema meridian-pg:/tmp/`, здесь
не нужна и не пройдёт: Docker ответит `read-only file system`. В Git Bash
перед командами с путём `/tmp/…` — здесь и в разделе о дампе — выполните
`export MSYS_NO_PATHCONV=1`, как велит шаг 4: иначе Git Bash превратит этот
путь в путь Windows.

После перезагрузки компьютера контейнер сам не запустится: запускает его
`docker start meridian-pg` или та же `docker compose up -d`. База
сохраняется в томе `meridian-db_meridian-data` и второй раз не загружается.

Каталог `schema` контейнер берёт прямо из папки репозитория, поэтому папку
не удаляйте. Перенесли или переименовали её — выполните `docker compose up -d`
уже из нового места: контейнер пересоздастся с новыми путями, а база
сохранится. Без этого `docker start` пройдёт как обычно, но `/tmp/schema`
в контейнере окажется пуст, и команды с файлами из него — фикстуры узлов 9.7
и 9.8, `\copy` узла 6.5, сборка базы заново — ответят
`No such file or directory`.

### Если имя или порт заняты

Контейнер `meridian-pg`, заведённый раньше по шагу 3 командой `docker run`,
займёт то же имя, и `docker compose up -d` ответит `Conflict. The container
name "/meridian-pg" is already in use`. Тогда либо удалите старый контейнер
вместе с его базой — `docker rm -fv meridian-pg`, — либо дайте новому и другое
имя, и другой порт: 55438 остаётся за старым.

Имя и порт задают переменные `MERIDIAN_CONTAINER` и `MERIDIAN_PORT`. Проще
всего записать их в файл `.env` рядом с `docker-compose.yml` (git его
не хранит):

```text
MERIDIAN_CONTAINER=meridian-pg2
MERIDIAN_PORT=55439
```

Если старого контейнера нет и мешает только порт, хватит второй строки.
В PowerShell, встроенном в Windows, не создавайте файл командой
`echo … > .env`: она пишет его в кодировке UTF-16, и compose ответит
`unexpected character … in variable name`. Годится такая команда:

```powershell
Set-Content .env -Encoding ascii -Value "MERIDIAN_CONTAINER=meridian-pg2", "MERIDIAN_PORT=55439"
```

Если `docker compose up -d` уже ответил `port is already allocated`, новый
контейнер создан, но не запущен: поправьте `.env` и повторите
`docker compose up -d` — он пересоздаст контейнер с новым портом.

Windows держит за собой целые блоки портов; свободный номер подскажет
`netsh interface ipv4 show excludedportrange protocol=tcp`. Команды
`docker exec` порта не касаются: они работают внутри контейнера. А там, где
книга пишет 55438, называйте свой порт — своему `psql` (`-p 55439`),
графическому клиенту и константе `DSN` в программах узлов 7.6 и 7.7.
Другое имя контейнера придётся подставлять во все команды книги вместо
`meridian-pg`.

## Как вернуть базу к исходной

Это раздел «Как вернуть базу к исходной» из «Примечаний для продолжающих»
предисловия. Пересоздание из шаблона `meridian_tpl` приводит базу к тому
состоянию, в котором напечатана книга; перед узлами 8.1 и 8.5 с пометкой
«Свежая база» его делают всегда:

```bash
docker exec meridian-pg psql -U postgres -c "DROP DATABASE IF EXISTS meridian WITH (FORCE)"
docker exec meridian-pg psql -U postgres -c "CREATE DATABASE meridian TEMPLATE meridian_tpl"
```

`WITH (FORCE)` обрывает подключения к базе, в том числе ваше окно `psql`:
после пересоздания подключитесь заново. Копировать базу сервер соглашается,
только пока к шаблону никто не подключён, иначе отвечает ошибкой `55006`.

Если шаблона нет или он заведён позже, книга советует собрать базу заново.
С Docker короче всего начать с чистого тома — первый запуск загрузит всё
снова:

```bash
docker compose down -v
docker compose up -d
```

Вместе с томом уходят и роли, которые заводят главы части «Безопасность»:
роли живут во всём сервере, а не в базе. Можно и как в книге — удалить обе
базы и выполнить шаг 4 без первой команды (каталог уже смонтирован):

```bash
docker exec meridian-pg psql -U postgres -c "DROP DATABASE IF EXISTS meridian_tpl"
docker exec meridian-pg psql -U postgres -c "DROP DATABASE IF EXISTS meridian WITH (FORCE)"
docker exec meridian-pg psql -U postgres -c "CREATE DATABASE meridian"
docker exec meridian-pg psql -U postgres -d meridian -q -f /tmp/schema/001_schema.sql
docker exec meridian-pg psql -U postgres -d meridian -q -f /tmp/schema/002_seed.sql
docker exec meridian-pg psql -U postgres -d meridian -q -f /tmp/schema/003_streams.sql
docker exec meridian-pg psql -U postgres -c "CREATE DATABASE meridian_tpl TEMPLATE meridian"
```

## Без Docker

Сервер ставят прямо в систему — так, как описано в приложении «Рабочее место»
книги, раздел «Без Docker». Нужен PostgreSQL 18:

* Windows — установщиком EDB со страницы
  <https://www.postgresql.org/download/windows/> (он ставит и `psql`,
  и pgAdmin). Установщик попросит придумать пароль пользователя `postgres` —
  запомните его.
* macOS — Postgres.app (<https://postgresapp.com/>). Чтобы терминал находил
  `psql`, выполните и шаг его инструкции о `$PATH`, а потом откройте новое
  окно терминала.
* Linux — пакетами со страницы <https://www.postgresql.org/download/linux/>.

Порт такого сервера обычно 5432. В русской Windows сначала задайте в этом окне
`$env:PGCLIENTENCODING = "UTF8"` (в «Командной строке» —
`set PGCLIENTENCODING=UTF8`). Затем, из папки репозитория:

```bash
psql -U postgres -c "ALTER ROLE postgres SET timezone TO 'Etc/UTC'"
psql -U postgres -c "ALTER ROLE postgres SET lc_messages TO 'C'"
psql -U postgres -c "ALTER ROLE postgres SET lc_numeric TO 'C'"
psql -U postgres -c "CREATE DATABASE meridian TEMPLATE template0 ENCODING 'UTF8' LOCALE_PROVIDER icu ICU_LOCALE 'en-US-u-ka-shifted'"
psql -U postgres -d meridian -f schema/001_schema.sql
psql -U postgres -d meridian -f schema/002_seed.sql
psql -U postgres -d meridian -f schema/003_streams.sql
psql -U postgres -c "CREATE DATABASE meridian_tpl TEMPLATE meridian"
```

Первые три команды настраивают пользователя `postgres` для всех будущих
подключений: часовой пояс UTC, в котором напечатаны все метки времени книги,
английские сообщения сервера и числа с разделителями, как в книге (`to_char`
печатает сумму как `339,200.00`, а в русской локали напечатал бы
`339 200,00`). Четвёртая создаёт базу с явными правилами сортировки
и регистра — ICU, английские, знаки препинания при сортировке пропускаются
(`ka-shifted`), как в базе из контейнера. Без неё база получила бы локаль
вашей системы: в локали `C` не работают `upper` и `ILIKE` для русских букв,
а в другой локали порядок строк может отличаться от напечатанного. Три
следующие загружают данные, последняя заводит шаблон `meridian_tpl`.

Ловушки Windows с русским языком (кроме загрузки файлов и языка сообщений
сервера, они ждут и ваш `psql`, подключённый к серверу в Docker):

* **`psql` не найден.** Откройте новое окно терминала: окно, открытое до
  установки, нового `PATH` не видит. Не помогло — добавьте каталог
  `C:\Program Files\PostgreSQL\18\bin` в `PATH` или вызывайте `psql`
  по полному пути; в PowerShell это выглядит так:
  `& "C:\Program Files\PostgreSQL\18\bin\psql.exe" -U postgres`.
* **Загрузка файлов падает с ошибкой** кодировки:

  ```text
  ERROR:  22P05: character with byte sequence 0x98 in encoding "WIN1251" has no equivalent in encoding "UTF8"
  ```

  `psql`, запущенный в окне терминала, сам выбирает кодировку клиента
  по настройкам системы (в русской Windows — WIN1251), а файлы базы записаны
  в UTF-8; `PGCLIENTENCODING` говорит `psql`, что файлы в UTF-8. Без неё
  одни таблицы не загрузятся вовсе, а другие лягут искажёнными без единой
  ошибки, и повтор команд `-f` этого не исправит: удалите обе базы (команды —
  ниже, в абзаце о проверке `upper`) и выполните команды раздела заново.
  Для работы в `psql` откройте потом новое окно: там этой настройки уже нет,
  и русские буквы на экране будут читаемы.
* **`psql` предупреждает о кодовой странице консоли** («Кодовая страница
  консоли (866) отличается от основной страницы Windows (1251)»). Перед
  запуском `psql` выполните в том же окне `chcp 1251`.
* **Сообщения сервера по-русски** («ОШИБКА: столбец … не существует»). Их язык
  задаёт настройка `lc_messages`; вторая команда выше переключает её
  на английский. Код ошибки от языка не зависит.
* **Подписи самого `psql` по-русски** — «Список таблиц» вместо
  `List of tables`, `СТРОКА 1:` вместо `LINE 1:`. Их пишет сам `psql`
  по настройкам системы. Переключите язык до запуска `psql`, в том же окне:
  в PowerShell — `$env:LC_MESSAGES = "C"`, в «Командной строке» —
  `set LC_MESSAGES=C`, в Linux и macOS — `export LC_MESSAGES=C`.

В Debian и Ubuntu пакетный сервер пускает пользователя `postgres` только
от одноимённого системного пользователя, а пароля у него нет. Задайте пароль
(`sudo -u postgres psql -c "ALTER ROLE postgres PASSWORD 'meridian'"`)
и добавляйте ко всем командам `-h localhost`.

Подключение — шаг 5 предисловия, но вашим `psql`, с теми же ключами вывода:

```bash
psql -U postgres -d meridian --pset border=2 --pset footer=off -v VERBOSITY=verbose
```

Если в проверке шага 6 `upper('эхо')` вернул `эхо` строчными, база создана
в локали `C`: выйдите из `psql` (`\q`), удалите базу и её шаблон —
`psql -U postgres -c "DROP DATABASE meridian"` и
`psql -U postgres -c "DROP DATABASE IF EXISTS meridian_tpl"` — и выполните
команды раздела заново. Сеансы книги напечатаны клиентом `psql` 18-й версии:
более ранний клиент не знает метакоманд узла 9.3.

Вернуть базу к исходной без Docker — те же две команды своим `psql`
из терминала, а не в открытом окне `psql`: `psql -U postgres -c "…"` с теми же
`-h` и `-p`, если вы их добавляете, но без `-d meridian`: базу, к которой
подключена сама команда, сервер не удалит. Файл состояния для задач узлов 9.7
и 9.8 загружают из папки репозитория (в русской Windows — с той же
`PGCLIENTENCODING`):
`psql -U postgres -d meridian -q -f schema/fixtures/<имя>.sql`.

## Дамп одним файлом

`dump/meridian.sql` — база сразу после загрузки (то есть шаблон
`meridian_tpl`) одним файлом. Его записал `pg_dump` 18.6 с ключом `--no-owner`:
объекты в загруженной базе принадлежат тому, кто её загрузил. Права дамп
сохраняет — в базе книги это одна правка: у схемы `public` нет права `USAGE`
для `PUBLIC`, и на этом стоят отказы части «Безопасность» (узел 9.1).

Дамп загружают одной командой `psql -f` в пустую базу сервера PostgreSQL 18.
В контейнере (в Git Bash — после `export MSYS_NO_PATHCONV=1`, иначе `psql`
станет искать файл в папке Windows и ответит `No such file or directory`):

```bash
docker exec meridian-pg psql -U postgres -c "CREATE DATABASE meridian_copy"
docker cp dump/meridian.sql meridian-pg:/tmp/meridian.sql
docker exec meridian-pg psql -U postgres -d meridian_copy -v ON_ERROR_STOP=1 -q -f /tmp/meridian.sql
docker exec meridian-pg psql -U postgres -d meridian_copy -c "ANALYZE"
```

Без Docker — в базу с теми же правилами сортировки, что выше, и с шаблоном:

```bash
psql -U postgres -c "CREATE DATABASE meridian TEMPLATE template0 ENCODING 'UTF8' LOCALE_PROVIDER icu ICU_LOCALE 'en-US-u-ka-shifted'"
psql -U postgres -d meridian -v ON_ERROR_STOP=1 -q -f dump/meridian.sql
psql -U postgres -d meridian -c "ANALYZE"
psql -U postgres -c "CREATE DATABASE meridian_tpl TEMPLATE meridian"
```

`ANALYZE` собирает статистику планировщика. В дампе её нет, а таблицы меньше
полусотни строк автоочистка сама не проанализирует; база из `schema/` получает
статистику командой `ANALYZE` в конце `003_streams.sql`.

Нужен `psql`, который знает метакоманду `\restrict`, — проще всего тот, что
в контейнере. Она стоит в начале дампа, в конце — `\unrestrict`: между ними
`psql` не выполняет других метакоманд, и строка данных не может выдать себя
за команду. Их знают `psql` 18 и выпуски прежних версий начиная с августа
2025 года (17.6, 16.10, 15.14, 14.19, 13.22); более старый `psql` ответит
`invalid command \restrict`, а с `ON_ERROR_STOP=1` на этом и остановится.

Дамп — логическая копия: в базе из него те же строки, ключи, ограничения,
комментарии и счётчики, что в базе из `schema/`, но таблицы и индексы лежат
на диске иначе. Индексы строятся заново по готовым данным, у `orders` нет
следов правки, которой `003_streams.sql` досчитывает суммы заказов,
а `drone_telemetry` занимает 360 страниц вместо 300. Поэтому размеры таблиц,
оценки стоимости в планах `EXPLAIN` (узлы 4.3, 5.5, 6.7 и 8.1) и номера `ctid`
у базы из дампа разойдутся с напечатанными. Для работы по книге берите базу
из `schema/` — `docker compose up -d` или команды раздела «Без Docker»: она
совпадает с той, на которой сняты результаты книги, и на диске. Дамп —
чтобы быстро получить те же данные на другом сервере.

И ещё одно отличие видно только в `\dn+`: схема `public` в базе из дампа
принадлежит роли `pg_database_owner` (владельцу базы), а не `postgres` — дамп
не пересоздаёт схему, а берёт её из пустой базы. На права это не влияет.

## Опорная дата и размеры

Опорный момент данных — **25 августа 2026 года**: в примерах с возрастом
записей книга считает от него, а не от сегодняшней даты, и все моменты в базе
раньше него.

* Заказы, платежи и доставки — с 9 января по 21 августа 2026 года.
* Клиенты, их подписки и поток событий начинаются раньше, 14 января 2025 года:
  иначе у первых заказов не было бы предыстории, а воронке продукта не на чем
  было бы сужаться. Из 2216 событий 159 относятся к 2025 году.
* Журнал доступа — с 1 по 15 августа 2026 года, биометрические сканы —
  май–июнь 2026-го.
* Телеметрия — 12 000 замеров за 30 суток, с 20 июля по 18 августа 2026 года:
  по 25 на каждый из 16 дронов в сутки, каждые сутки с 03:18 до 10:21 UTC.
  Номера 1–400 — сутки 18 августа, более ранние сутки дописаны после них,
  поэтому порядок номеров с порядком времени не совпадает: сортируют
  по `recorded_at`.
* Справочники — хабы, сотрудники, дроны, нейромодули — уходят в 2022–2026
  годы.

Размеры: 15 таблиц, 16 710 строк; клиентов 300, заказов 439 (позиций 755,
платежей 439, доставок 401), событий 2216 — по каждой таблице ниже. База
выросла в два приёма. Исходная выборка — клиенты 1–36, заказы 1–60
и события 1–363. Второй раздел файла `schema/003_streams.sql`, «Рост 2026
года», только дописывает строки после них и не меняет ни одной прежней:
клиенты 37–300 зарегистрированы с 1 декабря 2025 года по 15 августа 2026 года.

Наполнение детерминировано: ни `now()`, ни `random()`, только явные значения
и арифметика. Поэтому один и тот же запрос даёт один и тот же результат в любой
день и на любой машине — при настройках книги: часовой пояс UTC, правила
сортировки и формат чисел, как в разделе «Первый час» (сервер в контейнере
так настроен сам, без Docker это делают команды выше).

## Таблицы

Назначение каждой таблицы записано и в самой базе — комментарием, который
показывает `\d+ имя`. «Впервые» — первый узел книги, где таблицу читает
запрос главы или решения задачи.

### Каталог

| таблица | что в ней | строк | впервые |
|---|---|---|---|
| `module_categories` | Категории каталога нейромодулей, деревом: у корневой категории нет родителя (`parent_category_id` пуст), у вложенной — ссылка на категорию уровнем выше. | 13 | узел 1.0, в решениях задач |
| `neuromodules` | Каталог нейромодулей — то, что продаёт «Меридиан»: артикул, название, поколение, цена, потребление, остаток на складе, сертификат, дата выпуска модели. | 24 | узел 1.0 |

### Клиенты и продажи

| таблица | что в ней | строк | впервые |
|---|---|---|---|
| `clients` | Клиенты: имя, почта, телефон, город, уровень обслуживания, момент регистрации. Здесь персональные данные. | 300 | узел 1.3 |
| `orders` | Заказы клиентов: кто заказал, какой хаб собирает заказ, статус, сумма, промокод, момент оформления и последнего изменения. | 439 | узел 1.4 |
| `order_items` | Позиции заказа: какой модуль, сколько штук и по какой цене. Цена покупки может отличаться от нынешней цены в каталоге. | 755 | узел 1.6 |
| `payments` | Платежи по заказам: способ оплаты, статус, сумма, моменты создания и списания. | 439 | узел 5.5 |
| `subscriptions` | Платные подписки клиентов: план, ежемесячная плата, начало и конец; у действующей подписки конца нет. | 20 | узел 2.1 |
| `events` | Журнал поведения клиентов на сайте и в приложении: регистрация, просмотр каталога и карточки модуля, корзина, оформление, покупка, обращение в поддержку. Подробности события — в `payload` (jsonb). | 2216 | узел 1.3 |

### Логистика

| таблица | что в ней | строк | впервые |
|---|---|---|---|
| `hubs` | Логистические хабы: где собирают заказы и откуда вылетают дроны. Иерархия: федеральный хаб, под ним региональные, под ними районные — ссылкой на хаб уровнем выше. | 9 | узел 1.0 |
| `employees` | Сотрудники: роль, хаб, оклад, дата найма, руководитель. Руководитель — ссылка на ту же таблицу; у вершины иерархии её нет. | 22 | узел 2.1 |
| `drones` | Флот дронов: серийный номер, модель, домашний хаб, состояние, заряд батареи, грузоподъёмность, дата ввода в строй. | 16 | узел 1.0 |
| `deliveries` | Доставки: не больше одной на заказ. Везёт дрон или курьер; у доставки, которая ещё стоит в очереди, может не быть ни того ни другого. | 401 | узел 1.1, в решениях задач |
| `drone_telemetry` | Телеметрия дронов: замеры заряда, высоты и прочих показателей (`metrics`, jsonb) с меткой времени. | 12 000 | узел 4.3 |

### Безопасность

| таблица | что в ней | строк | впервые |
|---|---|---|---|
| `biometric_scans` | Биометрические шаблоны клиентов — сетчатка, отпечаток, голос, походка — с оценкой достоверности. Особая категория персональных данных. | 24 | узел 9.4, в решениях задач |
| `access_log` | Журнал обращений к чувствительным объектам: кто, что сделал, с каким объектом, с какого адреса и удачно ли. Ссылок на другие таблицы нет: `actor` — имя, а не ключ. | 32 | узел 3.1 |

### Связи

Восемнадцать ссылок, в виде «колонка → колонка, на которую она ссылается»:

* `module_categories.parent_category_id` → `module_categories.category_id`
  (может быть пустой; `ON DELETE RESTRICT`)
* `neuromodules.category_id` → `module_categories.category_id`
  (`ON DELETE RESTRICT`)
* `orders.client_id` → `clients.client_id` (`ON DELETE RESTRICT`)
* `orders.hub_id` → `hubs.hub_id` (`ON DELETE RESTRICT`)
* `order_items.order_id` → `orders.order_id` (`ON DELETE CASCADE`)
* `order_items.module_id` → `neuromodules.module_id` (`ON DELETE RESTRICT`)
* `payments.order_id` → `orders.order_id` (`ON DELETE CASCADE`)
* `subscriptions.client_id` → `clients.client_id` (`ON DELETE CASCADE`)
* `events.client_id` → `clients.client_id` (может быть пустой;
  `ON DELETE CASCADE`)
* `hubs.parent_hub_id` → `hubs.hub_id` (может быть пустой; `ON DELETE RESTRICT`)
* `employees.manager_id` → `employees.employee_id` (может быть пустой;
  `ON DELETE RESTRICT`)
* `employees.hub_id` → `hubs.hub_id` (может быть пустой; `ON DELETE RESTRICT`)
* `drones.hub_id` → `hubs.hub_id` (`ON DELETE RESTRICT`)
* `deliveries.order_id` → `orders.order_id` (1:1; `ON DELETE CASCADE`)
* `deliveries.drone_id` → `drones.drone_id` (может быть пустой;
  `ON DELETE SET NULL`)
* `deliveries.courier_id` → `employees.employee_id` (может быть пустой;
  `ON DELETE SET NULL`)
* `drone_telemetry.drone_id` → `drones.drone_id` (`ON DELETE CASCADE`)
* `biometric_scans.client_id` → `clients.client_id` (`ON DELETE CASCADE`)

`ON DELETE` говорит, что случится со ссылающимися строками, когда удаляют
строку, на которую они ссылаются: `RESTRICT` не даст её удалить, `CASCADE`
удалит и их, `SET NULL` оставит их с пустой ссылкой.

### Перечисления

Перечисление — тип с закрытым списком значений. Порядок значений в списке —
это и порядок сортировки: `ORDER BY status` ставит `created` раньше `paid`,
а не по алфавиту.

| тип | значения по порядку | где |
|---|---|---|
| `client_tier` | basic, plus, premium | `clients.tier` |
| `delivery_status` | queued, dispatched, in_flight, handed_over, failed, returned_to_hub | `deliveries.status` |
| `drone_status` | idle, in_flight, charging, maintenance, decommissioned | `drones.status` |
| `employee_role` | director, hub_manager, dispatcher, engineer, courier, analyst | `employees.role` |
| `order_status` | created, paid, assembling, in_transit, delivered, cancelled, returned | `orders.status` |
| `payment_method` | card, sbp, corporate, bonus | `payments.method` |
| `payment_status` | pending, authorized, captured, failed, refunded | `payments.status` |
| `scan_kind` | retina, fingerprint, voice, gait | `biometric_scans.kind` |

## ER-схема

![Карта связей «Меридиана»: таблицы по областям, ключи и ссылки](docs/meridian-overview.svg)

На карте — только ключи. Линия соединяет ссылку с таблицей, на которую она
указывает: черта у таблицы — «ровно одна строка», кружок — «может не быть»,
«вилка» — «сколько угодно строк»; подпись линии — колонка-ссылка.

![ER-диаграмма «Меридиана»: все таблицы и колонки](docs/meridian-er.svg)

Все колонки всех таблиц с типами. Точка перед именем — колонка не бывает
пустой, `PK` — первичный ключ, `FK` — ссылка на другую таблицу, `UQ` — значение
не повторяется. Подпись линии — колонка-ссылка.

## Убрать всё

```bash
docker compose down -v
```

Команда удаляет контейнер `meridian-pg`, его сеть и том
`meridian-db_meridian-data` — вместе с базой, шаблоном и ролями, которые
завели главы. Образ `postgres:18` остаётся: он пригодится и для повторного
запуска; не нужен — `docker image rm postgres:18`.

## Лицензия

Схема и данные (`schema/`, `dump/`), скрипт первого запуска `initdb/`
и `docker-compose.yml` — по лицензии MIT, © 2026 Kotilevets; полный текст —
в файле [LICENSE](LICENSE).

ER-схемы `docs/` — те же, что в учебнике; они и этот README распространяются,
как текст учебника, по лицензии CC BY-NC-SA 4.0: условия и как указать
источник — в файле
[LICENSE-CC-BY-NC-SA-4.0.md](https://github.com/Kotilevets/postgresql-skill-tree/blob/main/LICENSE-CC-BY-NC-SA-4.0.md)
репозитория учебника.
