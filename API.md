# Note

Все пути указываю относительно "hostname:port/api/". 

# Events

## Post
Добавление события со списком участников. 
```js
  { 
    "name": "Donats", 
    "price": 1000,
    "author": "intey",
    "private": true,   // default = false
    "participants": [  // default - empty array
      {"account": "intey", "parts": 1}, 
      {"account": "andrey", "parts": 2}
    ]
  }
```
Поле `author` не обязательно. Если оно не указано в запросе - используется текущий пользователь, который аутентифицирован.