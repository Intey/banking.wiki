# Note

Все пути указываю относительно "hostname:port/api/". 

# events

## Post
Добавление события со списком участников. 
```js
  { 
    "name": "Donats", 
    "price": 1000,
    "author": 2,       // pk
    "private": true,   // default = false
    "participants": [  // default - empty array
      {"account": "intey", "parts": 1}, 
      {"account": "andrey", "parts": 2}
    ]
  }
```
Поле `author` не обязательно. Если оно не указано в запросе - используется текущий пользователь, который аутентифицирован.

# events/:eid/participants
## POST
Добавление участников. Принимается список, аналогичный списку участников в `/api/events/`

```js
[
  {"account": 1, "parts": 1}, 
  {"account": 2, "parts": 2}
]
```

# events/:eid/participants/:pid
## DELETE
Удаление участника. Просто посылаем этот запрос на нужный ID и готово.