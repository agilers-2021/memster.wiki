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
Токен в хедере Authorization.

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
<td><pre>POST /api/authenticate</pre></td>
<td>Войти в систему</td>
<td>
<pre>
{
    "username": /* логин */
    "password": /* пароль */
}
</pre>
</td>
<td>
<pre>
{
    "token": /* токен */
}
</pre>
</td>
</tr>

<tr>
<td><pre>GET /api/user_info</pre></td>
<td>Получить информацию о пользователе</td>
<td>Без параметров &mdash; получить информацию о текущем пользователе, можно передать get-параметр id</td>
<td>
<pre>
/* UserObject */
</pre>
</td>
</tr>

<tr>
<td><pre>POST /api/settings</pre></td>
<td>Обновить информацию о пользователе</td>
<td>
<pre>
// Все поля опциональны
{
    "display_name": "<имя на сервисе>",
    "password": "<пароль>",
    "set_photo": "<id, возвращённый /api/upload>",
    "delete_photo": true,
}
</pre>
</td>
<td>&mdash;</td>
</tr>
</tbody>
</table>