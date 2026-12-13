# Хранение статистики посещений Foto

Статистика посещений хранится 30 суток по `public.site_visits.created_at`. Панель показывает сегодня, 7 и 30 календарных дней по Новосибирску. Задача `foto-site-visits-retention` запускается ежедневно в 03:25 по Новосибирску (20:25 UTC предыдущего дня при настройке pg_cron в UTC).

## Проверка перед применением

Сверьте проект с `SUPABASE_URL` сайта и проверьте размеры в рабочей БД. Для первой очистки зафиксируйте единый порог UTC, рассчитанный как время проверки минус 720 часов.

```sql
select current_database(), pg_database_size(current_database());
select schemaname, relname,
       pg_table_size(relid) as table_bytes,
       pg_indexes_size(relid) as indexes_bytes,
       pg_total_relation_size(relid) as total_bytes
from pg_stat_user_tables
where schemaname = 'public'
order by total_bytes desc;

select indexrelname, pg_relation_size(indexrelid) as bytes
from pg_stat_user_indexes
where schemaname = 'public' and relname = 'site_visits'
order by bytes desc;

select statement_timestamp() - interval '720 hours' as cutoff,
       count(*) filter (
         where created_at < statement_timestamp() - interval '720 hours'
       ) as eligible_rows
from public.site_visits;
```

Проверьте восстановление `public.site_visits` из актуальной копии в изолированной БД. При отсутствии пригодной копии сохраните защищённый логический дамп таблицы и проверьте его восстановление. Сверьте схему и убедитесь, что восстановлены строки, попадающие под зафиксированный порог. Храните копию вне Git и Actions Storage.

## Первая очистка и расписание

1. В транзакции удалите только строки `public.site_visits` с `created_at` строго раньше зафиксированного порога. Сверьте число удалённых строк с числом строк, покрытых проверенной копией, прежде чем зафиксировать транзакцию.
2. Отдельно, вне транзакции, выполните `VACUUM (ANALYZE) public.site_visits;`. Повторите запросы размеров. Обычный VACUUM делает освободившиеся страницы пригодными для повторного использования. Размер файлов на диске может остаться прежним.
3. Примените `supabase/migrations/20261213000000_site_visits_retention.sql` после `unique_visitors_v22.sql`. Миграция заменяет определения RPC и регистрирует ежедневную задачу, которая удаляет только строки старше 720 часов. Повторное применение обновляет задачу с тем же именем.
4. Проверьте расписание и статус первого запуска в Supabase Cron. В админке проверьте интервалы «Сегодня», «7 дней», «30 дней» и действующий раздел журнала безопасности.

При необходимости остановите дальнейшую очистку штатной функцией `cron.unschedule('foto-site-visits-retention')`. Уже удалённые строки восстанавливаются из проверенной копии.
