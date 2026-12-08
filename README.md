# filters-yaat-block

Публичная база косметических CSS-фильтров для расширения **Я@ Block**.

Репозиторий содержит декларативные CSS-правила, сгруппированные по категориям. Код расширения, JavaScript-движок, обработчики DOM и пользовательские настройки здесь не публикуются.

## Формат базы

- `filters-manifest.json` — версия базы, дата публикации (`generatedAt`), перечень категорий, пути, размеры и SHA-256 файлов.
- `filters/*.css` — отдельный полный CSS-файл для каждой production-категории.
- Версия фильтров независима от версии расширения. Текущая production-версия базы: **1.0.8** (первая публикация — **1.0.0**).
- Текущая релизная версия движка расширения: **1.1**.

## Источники доставки production-фильтров

Релизное расширение запрашивает манифест и CSS-файлы поочерёдно из следующих источников. При сетевой ошибке, неуспешном HTTP-ответе или несовпадении размера/SHA-256 загрузчик должен перейти к следующему источнику:

1. GitHub Raw: `https://raw.githubusercontent.com/Detsle/filters-yaat-block/main/`
2. jsDelivr Fastly: `https://fastly.jsdelivr.net/gh/Detsle/filters-yaat-block@main/`
3. jsDelivr: `https://cdn.jsdelivr.net/gh/Detsle/filters-yaat-block@main/`

Это базовые префиксы, а не адреса каталогов для открытия в браузере. К ним добавляется путь конкретного файла, например `filters-manifest.json` или `filters/yandex-mail.css`. Проверять доступность источника нужно по полному URL файла, а не по URL корня репозитория.

Порядок выше отражает конфигурацию источников, а не гарантию их текущей доступности из любой сети. Фактический результат зависит от сетевого доступа к соответствующему домену.

Отдельный промежуточный сервер или зеркало не используется.

## Обновление и безопасность

- Минимальная версия движка, поддерживающая текущую схему удалённой production-базы: **1.1**.
- Расширение проверяет обновления автоматически каждые 6 часов, при установке, при запуске браузера (если интервал истёк) и по ручному запросу пользователя.
- Каждый CSS-файл проверяется по SHA-256 и размеру, указанным в манифесте.
- Новая база применяется только после успешной загрузки и проверки всех категорий.
- При ошибке остаётся предыдущая локальная база. При первой установке до успешной загрузки базы фильтры не применяются.
- Загружаемые файлы содержат только CSS. Удалённый JavaScript не загружается и не исполняется.
- URL внешних ресурсов (`url()`), `@import`, `expression()` и JavaScript-выражения в фильтрах не допускаются.

## Production-категории

| Категория | Файл |
|---|---|
| `dzenSuggest` | [`filters/dzen-suggest.css`](filters/dzen-suggest.css) |
| `dzen` | [`filters/dzen.css`](filters/dzen.css) |
| `mail` | [`filters/mailru.css`](filters/mailru.css) |
| `yandexMail` | [`filters/yandex-mail.css`](filters/yandex-mail.css) |
| `yandexSearch` | [`filters/yandex-search.css`](filters/yandex-search.css) |
| `yandexWeather` | [`filters/yandex-weather.css`](filters/yandex-weather.css) |
| `yandexMetro` | [`filters/yandex-metro.css`](filters/yandex-metro.css) |
| `yandexMarket` | [`filters/yandex-market.css`](filters/yandex-market.css) |
| `yandexMaps` | [`filters/yandex-maps.css`](filters/yandex-maps.css) |
| `yandexEda` | [`filters/yandex-eda.css`](filters/yandex-eda.css) |
| `yandexAfisha` | [`filters/yandex-afisha.css`](filters/yandex-afisha.css) |
| `yandexTelemost` | [`filters/yandex-telemost.css`](filters/yandex-telemost.css) |
| `yandexRealty` | [`filters/yandex-realty.css`](filters/yandex-realty.css) |
| `kinopoisk` | [`filters/kinopoisk.css`](filters/kinopoisk.css) |

## DEV-фильтры

Экспериментальные правила находятся в каталоге `dev/` той же ветки `main`. Отдельная Git-ветка `dev` не используется.

- `dev/dev-manifest.json` — отдельный манифест с целочисленной `revision`, датой, путями, размерами и SHA-256 DEV-файлов.
- `dev/*.css` — экспериментальные правила; они не входят в production-манифест и не изменяют `filters/*.css`.
- DEV-пакет загружается отдельно от production-базы и применяется только при включённом переключателе DEV в поддерживающей это сборке расширения.
- Публикация изменений DEV-файлов требует увеличения `revision` и пересчёта SHA-256 и размера каждого изменённого файла в байтах.
- Текущая DEV-ревизия: **16**. Категория `yandexMail` содержит одно универсальное правило для рекламных контейнеров PDF-просмотрщика Яндекс Документов. Подробности и селектор описаны в [`dev/README.md`](dev/README.md).
- DEV-манифест и DEV-CSS доступны из ветки `main` по полным путям, например `https://raw.githubusercontent.com/Detsle/filters-yaat-block/main/dev/dev-manifest.json`.

После утверждения экспериментальные правила можно переносить в соответствующие production-файлы отдельным изменением production-базы. При этом необходимо обновить `filters-manifest.json` и проверить размеры/SHA-256. DEV-правила не следует переносить автоматически без отдельной проверки.

## Происхождение и лицензирование

Часть правил является авторскими селекторами по DOM-снимкам, предоставленным пользователем. Также присутствует адаптированная выборка сторонних правил. Сведения об источниках и атрибуции приведены в `FILTER-SOURCES.txt` и `THIRD-PARTY-NOTICES.txt`. Для правил Яндекс.Маркета, адаптированных из AdGuardFilters (GPL-3.0-only), в репозитории сохранён `LICENSE-GPL-3.0.txt`.

База является курируемой выборкой для Я@ Block, а не полной копией RU AdList, EasyList или AdGuardFilters.
