## Содержание

## Спецификация
На данный момент мы полностью поддерживаем `GET`, `HEAD` `POST`, `PUT`, `DELETE` и `PATCH`.  
**Важно отметить отличие** `POST` от `PUT`**.** Первый создает сущность, второй изменяет ее. Если вам необходимо отредактировать существующий ресурс вам **необходимо** использовать `PUT` иначе сервер вернет ошибку `400 Bad Request`.

## Авторизация

## Список методов
* [**GET /anime/**](GET-anime) - получение первых 20 записей, отсортированных по дате последнего изменения.
* [**PATCH /anime/{{id}}/**](PATCH-anime) - редактирование страницы аниме по id.
* [**GET /profile/**](GET-profile)
* [**GET /settings/**](GET-settings)
* [**PATCH /settings/**](PATCH-settings)
* [**GET /library/**](GET-library)
* [**GET /library/collections/**](GET-library-collections)
* [**POST /library/collections/**](POST-library-collections)
* [**DELETE /library/collections/**](DELETE-library-collections)
* [**GET /library/collection/{{name|id}}/**](GET-library-collection)
* [**PATCH /library/collection/{{name|id}}/**](PATCH-library-collection)
* [**DELETE /library/collection/{{id}}/**](DELETE-library-collection)
### Необходимы привилегии администратора
* [**POST /anime/**](POST-anime) - Создание страницы аниме.
* [**DELETE /anime/{{id}}**](DELETE-anime)

## FAQ