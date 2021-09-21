## Тип UserObject

```js
{
    "id": "<id>",
    "display_name": "<display_name>",
    "current_photo_url": "<current_photo_url>" or null
}
```

## Общее описание API

Запросы либо GET, либо POST. В теле POST запроса - json.

Успешные ответы имеют вид:

```js
{
    "success": true,
    "data": /* данные, специфичные для конкретной ручки */
}
```

Неуспешные ответы имеют вид:

```js
{
    "success": false,
    "error": {
        "description": "описание ошибки"
        /* могут быть другие поля */
    }
}
```

## Ручки API

<table>
<thead>
<tr>
<th>Ручка</th>
<th>Описание</th>
<th>Запрос</th>
<th>Ответ</th>
</tr>
</thead>
<tbody>
<tr>
<td>`POST /api/authenticate`</td>
<td>Войти в систему</td>
<td>
```js
{
    "username": /* логин */
    "password": /* пароль */
}
```
</td>
<td>
```js
{
    "token": /* токен */
}
```
</td>
</tr>
</tbody>
</table>