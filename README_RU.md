# Подключение регистрации к Supabase

Комплект содержит:
- `index-v3-supabase.html` — форма регистрации;
- `admin-v2-supabase.html` — админ-панель с ручной синхронизацией;
- `schema.sql` — SQL-структура базы;
- `supabase/functions/registrations-api/index.ts` — backend;
- `supabase/config.toml` — конфигурация функции.

## 1. Создайте проект Supabase
1. Создайте проект: https://supabase.com/dashboard
2. В SQL Editor создайте запрос, вставьте `schema.sql` и нажмите Run.
3. Сохраните Project ID из URL панели проекта.

## 2. Разверните backend
Установите Supabase CLI по инструкции https://supabase.com/docs/guides/cli.
Из корня распакованного комплекта выполните:

```bash
supabase login
supabase link --project-ref ВАШ_PROJECT_ID
supabase secrets set ADMIN_PASSWORD='ПРИДУМАЙТЕ_ДЛИННЫЙ_УНИКАЛЬНЫЙ_ПАРОЛЬ'
supabase functions deploy registrations-api --no-verify-jwt
```

Supabase предоставляет Edge Functions переменные `SUPABASE_URL` и `SUPABASE_SERVICE_ROLE_KEY`. Если они отсутствуют в вашем проекте/окружении, добавьте их в secrets из Project Settings → API:

```bash
supabase secrets set SUPABASE_URL='https://ВАШ_PROJECT_ID.supabase.co' SUPABASE_SERVICE_ROLE_KEY='ВАШ_SERVICE_ROLE_KEY'
```

**Service role key нельзя помещать в HTML или публиковать.** Он используется только backend-функцией.

## 3. Вставьте URL функции в оба HTML
После deploy URL выглядит так:

`https://ВАШ_PROJECT_ID.supabase.co/functions/v1/registrations-api`

В обоих HTML найдите:
```js
const API_URL = "ВСТАВЬТЕ_URL_SUPABASE_EDGE_FUNCTION";
```
и замените строку на URL своей функции. URL должен быть одинаковым в двух файлах.

Опубликуйте оба файла на HTTPS-хостинге. Не проверяйте через `file://`; используйте адрес опубликованного сайта.

## 4. Как работает
- Регистрация с любого телефона отправляется в общую таблицу Supabase.
- Повторный ИИН блокируется уникальным ограничением базы.
- Администратор входит по паролю `ADMIN_PASSWORD`.
- Список обновляется только при нажатии «Обновить» (автоматического обновления нет).
- «Очистить» удаляет все записи после подтверждения и проверки пароля.

## Безопасность и персональные данные
Таблица закрыта RLS и не имеет публичных политик. Браузер не получает service role key. ИИН — персональные данные: ограничьте круг администраторов, включите 2FA для Supabase, не публикуйте CSV-выгрузки и проверьте требования законодательства РК и наличие согласия на сбор/обработку ИИН. Публичная форма пока не имеет CAPTCHA/rate limiting — для открытого массового доступа их желательно добавить.
