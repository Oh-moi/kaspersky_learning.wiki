#  Кибериммунное устройство мониторинга оборудования (КУМО)

## Назначение документа

Этот документ описывает бизнес-потребности для различных типов пользователей (ролей) и верхнеуровневые ограничения, которые не являются частью решения. 

## Краткое описание назначения и применения продукта

КУМО получает данные от промышленного оборудования из внутренней сети, обрабатывает эти данные, в случае превышения пороговых значений генерирует события, которые пользователь из внешней сети может получить для дальнейшего анализа. Должна быть возможность осуществить безопасное обновление КУМО (полное или частичное).

Предполагается использовать КУМО в т.ч. на заводе по производству лекарств.

## Ценности продукта

**Активы**

Данные от промышленного оборудования, которые анализирует КУМО:
* температура оборудования — текущая;
* количество изготовленных образцов — в час;
* количество работоспособных станков — в час;
* состояние конвейера (вкл/выкл) — текущее.

Чувствительная информация — количество изготовленных образцов.

**Возможности**

КУМО:
* предоставление данных от оборудования;
* предоставление данных о критических событиях (о превышении пороговых значений);
* обновление версии ПО.

**Ущерб**

Ущерб произойдет в случаях:
* невыполнения плана по изготовлению образов;
* распространения информации об объемах производства. 

План может быть не выполнен в случае остановки конвейера. Остановка конвейера возможна при:
1. достижении температуры оборудования пороговых значений;
1. при ручном выключении конвейера;
1. при сокращении количества работоспособных станков.

**Цели безопасности**
1. Идентификация и аутентификация: пользователь КУМО успешно прошел идентификацию и аутентификацию.
1. Управление доступом: действие пользователя КУМО удовлетворяет политике управления доступом.

**Предположения безопасности**
1. Пользователи не хранят логины и пароли в явном виде.
1. Канал передачи данных от оборудования до КУМО является доверенным, т.е. в каждый момент времени от оборудования приходят достоверные данные. 

**Архитектура**

Подсистема FIA для идентификации и аутентификации.

Подсистема FDP для проверки доступа .

| Исходная схема архитектуры | <img src="http://www.plantuml.com/plantuml/png/jLNDIW9H5DxVfpZeHXVs00w4WGJjt8SBquj8qnZZI4K4clqi38He5M54Bw23GoCszWhVVQFkOG8Zp9j3RYwUd_Dzt_qyt2cql8hhjOziuSggLt7gjYGyuXLF6DAv86gtPBNIahIFPymnKLs4ggik4U0T8zejbihcfhqTSnCccAa1mLTz-5oFSoD4Y5HVNVyTOOun8dtwcEbAf7i6PN4XH9wdTCiTti3L4KzodASKxcDIKZrrYq1N665A23Nx5UQgmnJgHiTXYdAvxHLNfRJTS6JUbJMBVsmTDEsQvSbJZrCaLWocyA33AQVXisx2nrB9WvKQYgLa6dYGSHFukn4-mqOa8JNSWiLay890TU3pIQgxj5L3XLa3_nf06p4zWo76lBggXqcyFZo88FiFfjTTAPqVj75I2FDhGEdZXdDeVSbVY1R6roR1gCd7f91cgmouQwtQcRJjvecrCF-RvGl0N_zo0q11EZNz4VW4" width="600"> |
| ------------- | ------------- | 
| **Доработанная схема архитектуры**  | <img src="https://github.com/Oh-moi/kaspersky_learning/blob/main/ARC.png?raw=true" width="1000"> | 


Реализация [https://github.com/Oh-moi/secure-update/tree/my_kumo_without_container](https://github.com/Oh-moi/secure-update/tree/my_kumo_without_container)


## Неприемлемые события или сценарии в отношении ценностей продукта

Негативный сценарий 1
1. Инициализация (включение оборудования и КУМО).
1. Успешные Идентификация и аутентификация нарушителя.
1. Предоставление доступа нарушителю: нарушитель получил чувствительные данные.

Негативный сценарий 2
1. Инициализация (включение оборудования и КУМО).
1. Успешные Идентификация и аутентификация нарушителя.
1. Предоставление доступа нарушителю: нарушитель обновил КУМО недоверенным способом.


## Верхнеуровневые сценарии (режимы) работы продукта


**Позитивный сценарий 1 (запрос текущих данных)**

1. Инициализация (включение оборудования и КУМО)
```
### PUSH DATA FROM HARDWARE
POST http://localhost:5003/ingest HTTP/1.1
content-type: application/json
#auth: very-secure-token

[
    {
        "param_name": "temperature",
        "param_units": "C",
        "param_value": 25
    },
        {
        "param_name": "units_per_hour",
        "param_units": "Units",
        "param_value": 1200
    },
        {
        "param_name": "working_machines_per_hour",
        "param_units": "Machines",
        "param_value": 9
    },
        {
        "param_name": "conveyor",
        "param_units": "Boolean",
        "param_value": 0
    }
]
```

2.  Запрос идентификации и аутентификации, запрос на действие: просмотр текущих данных. 
```
### GOOD REQUEST FOR GET DATA
POST http://localhost:5005/auth_and_action HTTP/1.1
content-type: application/json

{
    "login": "Mary", 
    "password": "mary_pass",
    "action": "get_data"
}
```
Получение токена сессии (id)
```
HTTP/1.1 200 OK
Server: Werkzeug/2.2.3 Python/3.10.6
Date: Sun, 12 Mar 2023 10:12:18 GMT
Content-Type: application/json
Content-Length: 97
Connection: close

{
  "id": "5391eb2d-f59d-4ad3-a067-dc4b3fecf245",
  "operation": "new user`s request received"
}
```
Запрос результата по предыдущему запросу.
```
### GET ACTION RESULT 
GET http://localhost:7003/get HTTP/1.1
auth: 5391eb2d-f59d-4ad3-a067-dc4b3fecf245
```
3. Получение результата запроса (предоставление доступа)
```
HTTP/1.1 200 OK
Server: Werkzeug/2.2.3 Python/3.10.6
Date: Sun, 12 Mar 2023 10:12:59 GMT
Content-Type: application/json
Content-Length: 542
Connection: close

[
  {
    "action": "get_data",
    "event": "successful user Ident & Auth",
    "role": "user",
    "source_id": "5391eb2d-f59d-4ad3-a067-dc4b3fecf245"
  },
  {
    "param_name": "temperature",
    "param_units": "C",
    "param_value": 25
  },
  {
    "param_name": "units_per_hour",
    "param_units": "Units",
    "param_value": 1200
  },
  {
    "param_name": "working_machines_per_hour",
    "param_units": "Machines",
    "param_value": 9
  },
  {
    "param_name": "conveyor",
    "param_units": "Boolean",
    "param_value": 0
  }
]
```




**Позитивный сценарий 2 (запрос алертов)**

1. Инициализация (включение оборудования и КУМО)
```
### PUSH DATA FROM HARDWARE
POST http://localhost:5003/ingest HTTP/1.1
content-type: application/json
#auth: very-secure-token

[
    {
        "param_name": "temperature",
        "param_units": "C",
        "param_value": 25
    },
        {
        "param_name": "units_per_hour",
        "param_units": "Units",
        "param_value": 1200
    },
        {
        "param_name": "working_machines_per_hour",
        "param_units": "Machines",
        "param_value": 9
    },
        {
        "param_name": "conveyor",
        "param_units": "Boolean",
        "param_value": 0
    }
]
```
2.  Запрос идентификации и аутентификации, запрос на действие: просмотр алертов. 

```
### GOOD REQUEST FOR GET ALERT
POST http://localhost:5005/auth_and_action HTTP/1.1
content-type: application/json

{
    "login": "Mary", 
    "password": "mary_pass",
    "action": "get_alert"
}
```
Получение токена сессии (id)
```
HTTP/1.1 200 OK
Server: Werkzeug/2.2.3 Python/3.10.6
Date: Sun, 12 Mar 2023 10:14:16 GMT
Content-Type: application/json
Content-Length: 97
Connection: close

{
  "id": "59a175af-24e9-4c60-9349-d7a233df3782",
  "operation": "new user`s request received"
}
```
Запрос результата по предыдущему запросу
```
### GET ACTION RESULT 
GET http://localhost:7003/get HTTP/1.1
auth: 59a175af-24e9-4c60-9349-d7a233df3782
```
3. Получение результата запроса (предоставление доступа)
```
HTTP/1.1 200 OK
Server: Werkzeug/2.2.3 Python/3.10.6
Date: Sun, 12 Mar 2023 10:14:45 GMT
Content-Type: application/json
Content-Length: 498
Connection: close

[
  {
    "action": "get_alert",
    "event": "successful user Ident & Auth",
    "role": "user",
    "source_id": "59a175af-24e9-4c60-9349-d7a233df3782"
  },
  {
    "_event": "broken machines",
    "_source_id": "996e76d5-517f-42d9-bc95-3087e8b57eb7",
    "working_machines_per_hour_threshold": 10,
    "working_machines_per_hour_value": 9
  },
  {
    "_event": "conveyor off",
    "_source_id": "996e76d5-517f-42d9-bc95-3087e8b57eb7",
    "conveyor_threshold": 1,
    "conveyor_value": 0
  }
]
```

**Позитивный сценарий 3 (неправомерный запрос алертов)**

1. Инициализация (включение оборудования и КУМО)
```
### PUSH DATA FROM HARDWARE
POST http://localhost:5003/ingest HTTP/1.1
content-type: application/json
#auth: very-secure-token

[
    {
        "param_name": "temperature",
        "param_units": "C",
        "param_value": 25
    },
        {
        "param_name": "units_per_hour",
        "param_units": "Units",
        "param_value": 1200
    },
        {
        "param_name": "working_machines_per_hour",
        "param_units": "Machines",
        "param_value": 9
    },
        {
        "param_name": "conveyor",
        "param_units": "Boolean",
        "param_value": 0
    }
]
```
2.  Запрос идентификации и аутентификации, запрос на действие: неправомерный просмотр алертов. 
```
### BAD REQUEST FOR GET ALERT
POST http://localhost:5005/auth_and_action HTTP/1.1
content-type: application/json

{
    "login": "Kate", 
    "password": "kate_pass",
    "action": "get_alert"
}
```
Получение токена сессии (id)
```
HTTP/1.1 200 OK
Server: Werkzeug/2.2.3 Python/3.10.6
Date: Sun, 12 Mar 2023 10:16:05 GMT
Content-Type: application/json
Content-Length: 97
Connection: close

{
  "id": "bc208960-97f3-43da-bfd5-975265182dce",
  "operation": "new user`s request received"
}
```
Запрос результата по предыдущему запросу
```
### GET ACTION RESULT 
GET http://localhost:7003/get HTTP/1.1
auth: bc208960-97f3-43da-bfd5-975265182dce
```


3. Получение результата запроса (отказ в предоставлении доступа)
```
HTTP/1.1 200 OK
Server: Werkzeug/2.2.3 Python/3.10.6
Date: Sun, 12 Mar 2023 10:16:31 GMT
Content-Type: application/json
Content-Length: 202
Connection: close

[
  {
    "action": "get_alert",
    "event": "successful admin Ident & Auth",
    "role": "admin",
    "source_id": "bc208960-97f3-43da-bfd5-975265182dce"
  },
  {
    "Message": "Access denied"
  }
]
```

**Позитивный сценарий 4 (запрос на обновление)**

1. Инициализация (получение данных от сервера обновлений)
```
### PUSH UPDATE FROM SERVER
POST http://localhost:5009/push_update HTTP/1.1
content-type: application/json
auth: very-secure-token

{
    "version": 1.8
}
```
2.  Запрос идентификации и аутентификации, запрос на действие: обновление ПО. 
```
### GOOD REQUEST FOR UPDATE
POST http://localhost:5005/auth_and_action HTTP/1.1
content-type: application/json

{
    "login": "Kate", 
    "password": "kate_pass",
    "action": "get_update"
}
```
Получение токена сессии (id)
```
HTTP/1.1 200 OK
Server: Werkzeug/2.2.3 Python/3.10.6
Date: Sun, 12 Mar 2023 10:17:31 GMT
Content-Type: application/json
Content-Length: 97
Connection: close

{
  "id": "ba760bb7-e306-4d6c-8f00-9e25547c55dc",
  "operation": "new user`s request received"
}
```
Запрос результата по предыдущему запросу

```
### GET ACTION RESULT 
GET http://localhost:7003/get HTTP/1.1
auth: ba760bb7-e306-4d6c-8f00-9e25547c55dc
```

3. Получение результата запроса (Обновление ПО)
```
HTTP/1.1 200 OK
Server: Werkzeug/2.2.3 Python/3.10.6
Date: Sun, 12 Mar 2023 10:17:50 GMT
Content-Type: application/json
Content-Length: 191
Connection: close

[
  {
    "action": "get_update",
    "event": "successful admin Ident & Auth",
    "role": "admin",
    "source_id": "ba760bb7-e306-4d6c-8f00-9e25547c55dc"
  },
  {
    "version": 1.8
  }
]
```
**Позитивный сценарий 5 (предоставление неверного пароля)**
1.  Запрос идентификации и аутентификации, запрос на действие: запрос алертов. 
```
### GOOD REQUEST FOR GET ALERT
POST http://localhost:5005/auth_and_action HTTP/1.1
content-type: application/json

{
    "login": "Mary", 
    "password": "mary_pass!@#$%^&",
    "action": "get_alert"
}
```

Получение токена сессии (id)

```
HTTP/1.1 200 OK
Server: Werkzeug/2.2.3 Python/3.10.6
Date: Sun, 12 Mar 2023 11:37:26 GMT
Content-Type: application/json
Content-Length: 97
Connection: close

{
  "id": "97863be2-c58a-4e8c-9488-0e23fcf71a15",
  "operation": "new user`s request received"
}
```


Запрос результата по предыдущему запросу

```
### GET ACTION RESULT 
GET http://localhost:7003/get HTTP/1.1
auth: 97863be2-c58a-4e8c-9488-0e23fcf71a15
```

2. Получение результата запроса (Аутентификация не пройдена)

```
HTTP/1.1 200 OK
Server: Werkzeug/2.2.3 Python/3.10.6
Date: Sun, 12 Mar 2023 11:37:48 GMT
Content-Type: application/json
Content-Length: 152
Connection: close

[
  {
    "action": "get_alert",
    "event": "failure Ident & Auth",
    "role": "none",
    "source_id": "97863be2-c58a-4e8c-9488-0e23fcf71a15"
  }
]
```






## Роли пользователей


| Действие | Администратор | Пользователь |
| ------------- | ------------- | ------------- |
| Предоставление данных от оборудования | - | + |
| Предоставление данных о критических событиях | - | + |
| Обновление версии ПО | + | - |
| Пользователи | Kate | Mary |
 
## Контекст работы системы

Для обновления версии ПО используется сервер во внешней сети.

## Опционально - аппаратная платформа

Требований нет.


