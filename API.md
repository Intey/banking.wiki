
- [Events](#events)
Действия: get, post, delete

- [Event detail](#eventdetail)
Действия: get, patch, delete

- [Participants](#participants)
Действия: get, post, delete

- [Users](#users)
Действия: get, post, delete

- [Transactions](#transactions)
Действия: get, post, delete

###Events
Действия над событиями
> `/api/events/`

####GET

получение списка событий
```js
 [
    {
        "id": 1,
        "name": "Cookies",
        "date": "2016-04-03",
        "price": 0.0,
        "author": "intey",
        "private": false
    },
    {
        "id": 2,
        "name": "Tea",
        "date": "2016-04-03",
        "price": 3000.0,
        "author": "intey",
        "private": false
    }
  ]
```
#### POST

Добавление события со списком участников. 
```js
  { 
    "name": "Donats", 
    "price": 1000,
    "author": 2,       // pk
    "private": true,   // default = false
    "participants": [  // default - empty array
      { 
        "account": 2, // pk
        "parts": 1
      }, 
      {"account": 1, "parts": 2}
    ]
  }
``` { 
    "name": "Donats", 
    "price": 1000,
    "author": 2,       // pk
    "private": true,   // default = false
  }


### Event detail

> `/api/events/:eid/`

####GET

####DELETE 

###Participants

> events/:eid/participants

Действия над списком участников в событии с id == eid

#### GET

Получение списка участников для события
```js
[
    {
        "id": 2,
        "parts": 2,
        "username": "Bobby",
        "rate": 1,
        "is_superuser": false,
        "first_name": "",
        "last_name": "",
        "url": "http://localhost:8000/users/2/"
    },
    {
        "id": 4,
        "parts": 1,
        "username": "Bann",
        "rate": 1,
        "is_superuser": false,
        "first_name": "Bunny",
        "last_name": "Furte",
        "url": "http://localhost:8000/users/4/"
    }
]
```

#### POST

Добавление участников. Принимается список, аналогичный списку участников в POST `/api/events/`
```js
[
  {"account": 1, "parts": 1}, 
  {"account": 2, "parts": 2}
]
```

### Participant detail

> `/api/events/:eid/participants/:pid`

Работа над участником с id == pid, в событии eid. Изменение его отношения к событию(сейчас это доля участия).

> pid - id user'а, а не индекс в массиве. Возможно в будущем будет исправлено.
> Если в событии 2 участника с id [2,4], то pid in [2,4], а не [0,1].

#### GET
```js
{
    "id": 2,
    "parts": 2,
    "username": "Bobby",
    "rate": 1,
    "is_superuser": false,
    "first_name": "",
    "last_name": "",{
    "id": 2,
    "parts": 2,
    "username": "Bobby",
    "rate": 1,
    "is_superuser": false,
    "first_name": "",
    "last_name": "",
    "url": "http://localhost:8000/users/2/"
}
    "url": "http://localhost:8000/users/2/"
}
```

#### DELETE

Удаление участника. Просто посылаем этот запрос на нужный ID и готово.

###Users

> path: /api/users

####GET

####POST

###Transactions

####GET

####POST