# Деплой на Ubuntu 24.04

Один VPS: Caddy отдаёт собранный React и проксирует /api в Go. Только Caddy
публикует порты. API запускает гибридный поиск из кэша без обращений к OpenAI.
До включения live нужно проверить прямой доступ к OpenAI с VPS и ограничить
частоту запросов к публичному поиску. Текущая конфигурация live не включает.

## Данные и запуск

1. На исходном стенде сделай логический дамп той БД, которой соответствует
   словарь и корпус. В PowerShell бинарный дамп выгружай через файл:

   ```powershell
   docker compose exec -T postgres pg_dump -U smart_search -d smart_search -Fc -f /tmp/smart-search.dump
   docker compose cp postgres:/tmp/smart-search.dump ./data/smart-search.dump
   ```

   Дамп сохраняет кэш и учёт расходов. Он может содержать поисковые запросы.
   Передавай по SSH и храни с ограниченным доступом.

2. На VPS в корне репозитория скопируй `deploy/.env.example` в
   `deploy/.env`, выставь права 600 и задай случайный hex-пароль.
   Загрузи исходный feed как `data/catalog.xml`, дамп как
   `data/smart-search.dump`, словарь и manifest как
   `artifacts/name-catalog.json` и `artifacts/vector-corpus.json`.
   Feed, словарь и корпус должны соответствовать активному снимку из дампа.
   Процесс API с UID 10001 должен иметь доступ на чтение feed и артефактов.

3. Восстанови дамп в **новую пустую** БД. Для первого запуска индекс
   воспроизводится из того же feed командой catalog-index. Это требует времени
   и свободного диска под временные файлы и Elasticsearch.

   ```bash
   dc() { docker compose --env-file deploy/.env -f compose.deploy.yaml "$@"; }
   dc config --quiet
   dc build api caddy
   dc up -d --wait postgres elasticsearch
   dc exec -T postgres pg_restore --exit-on-error --single-transaction -U smart_search -d smart_search < data/smart-search.dump
   dc run --rm --no-deps --entrypoint catalog-import api -migrate-only
   dc run --rm --no-deps --entrypoint catalog-index api -local-feed /catalog/catalog.xml
   dc up -d --wait
   dc ps
   ```

   При повторном запуске используй `dc up -d --wait`. Дамп в заполненную БД
   повторно не загружай. Обычный перезапуск сохраняет тома.

4. Направь A-запись на IPv4 VPS, открой TCP 80 и 443.
   Caddy выпускает TLS-сертификат при доступном DNS и сохраняет его в томе.
   Для проверки до настройки DNS временно задай в `deploy/.env`
   `SITE_ADDRESS=http://localhost` и запускай запросы на самом VPS:

   ```bash
   curl -fsS http://localhost/api/v1/health/ready
   ```

   После возврата адреса `softstore-hack.ru` выполни `dc up -d --wait` и
   проверь `https://softstore-hack.ru/api/v1/health/ready` и веб-интерфейс.
   В интерфейсе проверь «фотошор» и запрос об удалённой помощи сотруднику.
