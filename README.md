# Лабораторная работа №7 — «Комментарии к посту»

**Студент:** Кристина Крамер · **Группа:** 932401 · **Вариант:** 6

## Что сделано

Бэкенд для системы комментариев по теме варианта №6 — «Комментарии к посту (вложенность через `post_id`)»:

* создание, чтение и удаление комментариев (метод `PUT` намеренно не реализован по условию варианта);
* фильтр `?post_id=5` возвращает только комментарии к указанному посту;
* при создании автоматически проставляется `created_at`;
* нельзя создать комментарий с пустым `content` — сервер отвечает `400`;
* передача несуществующего `post_id` допускается и не считается ошибкой;
* новые комментарии идут сверху.

## Как сделано

| Часть | Реализация |
| :--- | :--- |
| Сервер | Node.js + Express (`server.js`, `routes/comments.js`) |
| База данных | SQLite, пакет `sqlite3`, слой доступа к данным вынесен в `db/database.js` |
| Запросы | только параметризованные ( `?` ), защита от SQL-инъекций |
| Дата создания | проставляется при вставке в формате ISO 8601 через `new Date().toISOString()` |
| Сортировка | `ORDER BY created_at DESC, id DESC` |
| Ошибки | JSON `{ "error": "..." }` и коды 400 / 404 |

Таблица `comments`:

| Поле | Тип |
| :--- | :--- |
| `id` | INTEGER PRIMARY KEY AUTOINCREMENT |
| `post_id` | INTEGER NOT NULL |
| `author` | TEXT NOT NULL DEFAULT 'Аноним' |
| `content` | TEXT NOT NULL |
| `created_at` | TEXT NOT NULL |

API:

| Метод | Путь | Описание | Ответ |
| :--- | :--- | :--- | :--- |
| GET | `/api/comments` | все комментарии ( `?post_id=5` — только для поста 5) | 200 |
| POST | `/api/comments` | создать комментарий | 201 / 400 |
| DELETE | `/api/comments/:id` | удалить комментарий | 200 / 400 / 404 |


## Запуск и проверка

### 1. Установка зависимостей и запуск сервера

Выполнить в терминале из корневой папки проекта:

```bash
npm install
node server.js
```

После запуска автоматически создастся файл базы данных `comments.db` с таблицей `comments`, а сервер станет доступен по адресу `http://localhost:3000`.

### 2. Проверка работы API

Во втором окне терминала (Git Bash) или в браузере можно проверить все реализованные сценарии:

* **Создание комментариев (`POST /api/comments` → `201 Created`):**
  ```bash
  curl -i -X POST http://localhost:3000/api/comments \
    -H "Content-Type: application/json" \
    -d '{"post_id": 5, "author": "Kristina", "content": "First comment on post 5"}'

  curl -i -X POST http://localhost:3000/api/comments \
    -H "Content-Type: application/json" \
    -d '{"post_id": 999, "author": "Guest", "content": "Comment for non-existent post"}'
  ```

* **Проверка валидации пустого текста (`POST /api/comments` → `400 Bad Request`):**
  ```bash
  curl -i -X POST http://localhost:3000/api/comments \
    -H "Content-Type: application/json" \
    -d '{"post_id": 5, "author": "Kristina", "content": "   "}'
  ```

* **Получение списка и фильтрация по посту (`GET /api/comments` → `200 OK`):**
  Открыть адреса в браузере (`http://localhost:3000/api/comments` и `http://localhost:3000/api/comments?post_id=5`) или выполнить в терминале:
  ```bash
  # Все комментарии (сортировка от новых к старым)
  curl -i http://localhost:3000/api/comments

  # Только комментарии к посту с post_id=5
  curl -i "http://localhost:3000/api/comments?post_id=5"
  ```

* **Удаление комментария (`DELETE /api/comments/:id` → `200 OK` / `404 Not Found`):**
  ```bash
  curl -i -X DELETE http://localhost:3000/api/comments/1
  ```


## Что получилось

Сценарий проверки: создание комментариев к посту `5` и несуществующему `post_id: 999`, попытка отправить пустой текст, фильтрация и удаление.

```text
POST /api/comments  {"post_id":5,"author":"Kristina","content":"First comment on post 5"}
  -> 201 {"id":1,"post_id":5,"author":"Kristina","content":"First comment on post 5","created_at":"2026-11-26T13:20:10.112Z"}

POST /api/comments  {"post_id":999,"author":"Guest","content":"Comment for non-existent post"}
  -> 201 {"id":3,"post_id":999,"author":"Guest","content":"Comment for non-existent post","created_at":"2026-11-26T13:20:25.408Z"}

POST /api/comments  {"post_id":5,"author":"Kristina","content":"   "}
  -> 400 {"error":"Поле content не может быть пустым"}

DELETE /api/comments/1  -> 200 {"message":"Комментарий успешно удалён","id":1}
DELETE /api/comments/1  -> 404 {"error":"Комментарий не найден"}
```

**Все комментарии** (новые сверху):

<img width="570" height="484" alt="image" src="https://github.com/user-attachments/assets/78cfb27d-8676-4885-8eb9-074ea34ad3d7" />


**Только к посту 5** ( `?post_id=5` ):

<img width="585" height="355" alt="image" src="https://github.com/user-attachments/assets/b792d0a3-a2c0-443f-b7f4-5892ebadd685" />
