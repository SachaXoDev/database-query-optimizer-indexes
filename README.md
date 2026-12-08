# Индексы в БД — дополнительное задание (+4 балла)

Материалы к показу по курсу «Разработка интернет-приложений» (МГТУ им. Н.Э. Баумана, ИУ-5).
Тема: оптимизатор запросов к базам данных — каталог конфигураций индексов PostgreSQL.

## Что показывает задание

1. **Пагинация с фильтрацией по индексу** в React-приложении: точный фильтр «Поиск по cardinality»
   + пагинация по 24 карточки. Демонстрационная БД: 120 019 опубликованных карточек,
   из них 750 с `cardinality = 420042` → 32 страницы.
2. **Включить и отключить индекс** — разница во времени запроса (`scripts/demo_optimizer_benchmark.sql`):
   составной B-tree `idx_database_indexes_status_cardinality_id` (`status, cardinality, id`)
   против `Seq Scan` после `DROP INDEX` внутри транзакции.

   | Прогон | План | Страница, мс | COUNT, мс |
   |---|---|---|---|
   | 1 | Index Scan | 0,019 | 0,044 |
   | 1 | Seq Scan | 0,500 | 11,368 |
   | 2 | Index Scan | 0,022 | 0,065 |
   | 2 | Seq Scan | 0,455 | 11,229 |
   | 3 | Index Scan | 0,027 | 0,063 |
   | 3 | Seq Scan | 0,440 | 10,627 |

3. **Набор 100 карточек в Redis**: первый запрос ленты создаёт партию из 100 уникальных ID
   (`feed:guest:<sessionId>`, поля `ids`, `cursor`, `revision`, TTL ~7 суток).
   Логика — `backend/feed-state.service.ts`, ключ индекса — `backend/database-index.entity.ts`.

## Как воспроизвести

```sh
# 1. схема создаётся бэкендом (DB_SYNCHRONIZE=true), затем данные:
psql "$DATABASE_URL" -v demo_seed_confirm=1 -f scripts/demo_optimizer_seed.sql

# 2. замер с индексом и без него (в конце DROP INDEX откатывается):
psql "$DATABASE_URL" -v demo_benchmark_confirm=1 -f scripts/demo_optimizer_benchmark.sql

# 3. партия ленты в Redis:
curl -s "$API/api/indexes/feed" > /dev/null
redis-cli --scan --pattern 'feed:guest:*'
redis-cli get <ключ>      # ids: 100, cursor, revision
```

Бэкенд и фронтенд — в репозиториях:
`Khodina_IU5-51B_Web_Labs_2026_Database_query_optimizer` и `database-query-optimizer-frontend`.
