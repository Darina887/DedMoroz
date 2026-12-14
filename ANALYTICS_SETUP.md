# Аналитика Mini App «Новогодний шопинг»

Эта функция фиксирует открытия Mini App и источник перехода через параметр `startapp`.

## Подготовка Supabase

1. Создайте бесплатный проект Supabase.
2. В SQL Editor выполните:

```sql
create table if not exists public.miniapp_visits (
  id bigint generated always as identity primary key,
  telegram_user_id text,
  source text not null default 'direct',
  started_at timestamptz not null default now()
);

alter table public.miniapp_visits enable row level security;

create policy "Allow anonymous visit inserts"
on public.miniapp_visits
for insert to anon
with check (source in ('direct', 'channel1', 'channel2', 'channel3'));

create index if not exists miniapp_visits_started_at_idx
on public.miniapp_visits (started_at);

create index if not exists miniapp_visits_user_id_idx
on public.miniapp_visits (telegram_user_id);
```

3. В настройках проекта скопируйте Project URL и anon/public key.
4. Добавьте их в index.html вместо плейсхолдеров. Не вставляйте service_role key в браузер.

## Рекламные ссылки

- https://t.me/Christmasmallbot/shopping?startapp=channel1
- https://t.me/Christmasmallbot/shopping?startapp=channel2
- https://t.me/Christmasmallbot/shopping?startapp=channel3

## Что записывается

- Каждое открытие Mini App — одна строка.
- `source` — метка из `startapp`; если её нет, записывается `direct`.
- `telegram_user_id` — ID пользователя, если приложение открыто внутри Telegram и Telegram передал его. При открытии в обычном браузере поле будет пустым.

Событие фиксирует запуск приложения, а не простой клик, который не привёл к запуску.

## Пример отчёта

```sql
select source, count(*) as launches,
       count(distinct telegram_user_id) as unique_users
from public.miniapp_visits
group by source
order by launches desc;
```

Для строгой защиты от подделки событий рекомендуется перенести запись на сервер и проверять подписанные Telegram initData. Не храните лишние персональные данные.
