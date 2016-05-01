
- [Events](#events)

Действия: get, post, delete

- [Event detail](#event-detail)

Действия: get, patch, delete

- [Participants](#participants)

Действия: get, post, delete

- [Participant detail](#participant-detail)

Действия: get, patch, delete

- [Users](#users)

Действия: get, post, delete

- [User detail](#user-detail)

Действия: get, patch, delete

- [Transactions](#transactions)

Действия: get

## Events
Действия над событиями
> `/api/events/`

#### GET

Получение списка событий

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
      {
        "account": 1,
        "parts": 2
      }
    ]
  }
``` 

## Event detail

> `/api/events/:eid/`

#### GET
```js
{
    "id": 8,
    "name": "Без названия",
    "date": "2016-05-01",
    "price": 3000.0,
    "author": "intey",
    "private": false
}
```

## Participants

> `/api/events/:eid/participants`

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

## Participant detail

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
    "last_name": "",
    "url": "http://localhost:8000/users/2/"
}
```

## Users

> `/api/users`

#### GET

Получение списка пользователей 
```js
[
    {
        "rate": 1.0,
        "user": {
            "id": 1,
            "username": "intey",
            "first_name": "",
            "last_name": "",
            "is_superuser": true
        }
    },
    {
        "rate": 1.0,
        "user": {
            "id": 2,
            "username": "Bobby",
            "first_name": "",
            "last_name": "",
            "is_superuser": false
        }
    },
    {
        "rate": 1.0,
        "user": {
            "id": 3,
            "username": "Mag",
            "first_name": "Maggy",
            "last_name": "Clarnet",
            "is_superuser": false
        }
    }
]
```

#### POST

Добавление пользователя в систему

```js
{
    "rate": 1.0,
    "username": "Somesa",
    "first_name": "Sally",
    "last_name": "Nintendo",
    "is_superuser": false,
    "password": "123"
}
```

## User detail 

> `/api/users/:uid`

Действия над данными пользователя

#### GET

```js
{
    "rate": 1.0,
    "user": {
        "id": 1,
        "username": "intey",
        "first_name": "",
        "last_name": "",
        "is_superuser": true
    }
}
```

## Transactions

> `/api/transactions/`

Чтение списка транзакций.

#### GET
```js
[
    {
        "summ": "-1500.0",
        "parent": {},
        "parts": 1.0,
        "id": "1",
        "event": {
            "id": "Tea",
            "name": "Tea",
            "link": "/events/2"
        },
        "type": "Оплата",
        "account": {
            "id": "2",
            "name": "Bobby",
            "link": "/users/2"
        },
        "date": "2016-04-03"
    },
    {
        "summ": "-1500.0",
        "parent": {},
        "parts": 1.0,
        "id": "2",
        "event": {
            "id": "Tea",
            "name": "Tea",
            "link": "/events/2"
        },
        "type": "Оплата",
        "account": {
            "id": "3",
            "name": "Mag",
            "link": "/users/3"
        },
        "date": "2016-04-03"
    },
    {
        "summ": "-1500.0",
        "parent": {},
        "parts": 2.0,
        "id": "3",
        "event": {
            "id": "Tea",
            "name": "Tea",
            "link": "/events/2"
        },
        "type": "Оплата",
        "account": {
            "id": "5",
            "name": "Glen",
            "link": "/users/5"
        },
        "date": "2016-04-03"
    }
]
```