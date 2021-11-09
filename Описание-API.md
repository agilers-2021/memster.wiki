## Тип UserObject

```js
{
    "id": /* id */,
    "username": /* логин */,
    "display_name": /* имя на сервисе */,
    "photo_urls": /* лист с урлами фоток */
}
```

## Тип ChatMessage

```js
{
    "id": /* id */,
    "text": /* текст сообщения */,
    "datetime": /* timestamp отправки сообщения */,
    "sender": /* id отправителя */,
    "receiver": /* id получателя */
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
<td><pre>POST /api/register</pre></td>
<td>Зарегистрироваться</td>
<td>
<pre>
{
    "username": /* логин */
    "password": /* пароль */
    "display_name": /* имя на сервисе */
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
    "display_name": /* имя на сервисе */,
    "password": /* пароль */,
    "set_photo": /* base64-encoded картинка */,
    "delete_photo": /* ссфлка на фотку которуя надо удалить */,
}
</pre>
</td>
<td>&mdash;</td>
</tr>

<tr>
<td><pre>GET /api/match</pre></td>
<td>Получить следующего кандидата</td>
<td>&mdash;</td>
<td>
<pre>
{
    "user": /* UserObject */,
    "sign": /* какой-то токен, который потом надо передать в /api/vote */
}
</pre>
</td>
</tr>

<tr>
<td><pre>POST /api/vote</pre></td>
<td>Проголосовать за рекомендацию (свайпнуть)</td>
<td>
<pre>
{
    "user_id": /* id юзера */,
    "sign": /* ну тот самый токен> */,
    "action": "match" или "ignore"
}
</pre>
</td>
<td>
<pre>
&mdash;
</pre>
</td>
</tr>


<tr>
<td><pre>GET /api/chats</pre></td>
<td>Получить список пользователей, с которыми есть чат</td>
<td>
<pre>
&mdash;
</pre>
</td>
<td>
<pre>
[ /* UserObject */ ]
</pre>
</td>
</tr>

<tr>
<td><pre>GET /api/get_chat</pre></td>
<td>Получить сообщения чата</td>
<td>
get-параметр id, id пользователя, чат с которым нужно получить.
</td>
<td>
<pre>
{
    "messages": [ /* ChatMessage */ ]
}
</pre>
</td>
</tr>

<tr>
<td><pre>POST /api/send_message</pre></td>
<td>Отправить сообщение пользователю</td>
<td>
<pre>
{
    "receiver": /* id получателя */,
    "text": /* сообщение */
}
</pre>
</td>
<td>
<pre>&mdash;</pre>
</td>
</tr>

</tbody>
</table>