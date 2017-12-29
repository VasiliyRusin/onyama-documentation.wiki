## Содержание

## Спецификация
На данный момент мы полностью поддерживаем `GET`, `HEAD` `POST`, `PUT`, `DELETE` и `PATCH`.  
**Важно отметить отличие** `POST`, `PUT` и `PATCH`**.** Первый создает сущность, второй заменяет ее, а третий редактирует. Если вам необходимо отредактировать существующий ресурс, вам **необходимо** использовать `PATCH` иначе сервер вернет ошибку `400 Bad Request`.

## Авторизация

## Список методов
**Все следующие методы имеют префикс `/api`.  
Например для `GET /anime/`, HTTP запрос будет иметь вид: `GET /api/anime/ HTTP/1.1`**
* [**GET /anime/**](GET-anime) - получение первых 20 записей, отсортированных по дате последнего изменения.
* [**PATCH /anime/{{ id }}/**](PATCH-anime) - редактирование страницы аниме по id.
* [**GET /profile/**](GET-profile)
* [**GET /settings/**](GET-settings)
* [**PATCH /settings/**](PATCH-settings)
* [**GET /library/**](GET-library)
* [**GET /library/collections/**](GET-library-collections)
* [**POST /library/collections/**](POST-library-collections)
* [**DELETE /library/collections/**](DELETE-library-collections)
* [**GET /library/collection/{{ name | id }}/**](GET-library-collection)
* [**PATCH /library/collection/{{ name | id }}/**](PATCH-library-collection)
* [**DELETE /library/collection/{{ id }}/**](DELETE-library-collection)
### Необходимы привилегии администратора
* [**POST /anime/**](POST-anime) - Создание страницы аниме.
* [**DELETE /anime/{{ id }}**](DELETE-anime)

## FAQ