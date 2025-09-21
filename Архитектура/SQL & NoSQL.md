### current_values
| parameter_id                                        | value | updates at |
| --------------------------------------------------- | ----- | ---------- |
| PRIMARY KEY(parameter_id)                           |       |            |
| FOREIGN KEY REFERENCES parametrs_info(parameter_id) |       |            |
### histories
| parameter_id                             | value | timestamp                             |
| ---------------------------------------- | ----- | ------------------------------------- |
| histories(parameter_id) СОСТАВНОЙ ИНДЕКС |       | histories(timestamp) СОСТАВНОЙ ИНДЕКС |

### system_info
| system_id   | system_name |
| ----------- | ----------- |
| PRIMARY KEY |             |
### device_info
| system_id                                     | device_id   | device_name | category | room |
| --------------------------------------------- | ----------- | ----------- | -------- | ---- |
| FOREIGN KEY REFERENCES system_info(system_id) | PRIMARY KEY |             |          |      |
| device_info(system_id) ИНДЕКС                 |             |             |          |      |
### parametrs_info
| device_id                          | parameter_id | parameter_name | status_object | command_object | unit | transforms | panel_visible | param_type | mapping |
| ---------------------------------- | ------------ | -------------- | ------------- | -------------- | ---- | ---------- | ------------- | ---------- | ------- |
| FOREIGN KEY device_info(device_id) | PRIMARY KEY  |                | UNIQUE        | UNIQUE         |      |            |               |            |         |
| parameters_info(device_id) ИНДЕКС  |              |                |               |                |      |            |               |            |         |




Генерация ID
Перенос JSON в DB по старту сервиса, чтобы избежать постоянного поиска нужных атрибутов
Каждый запрос с gRPC это запрос в DB, чтобы предоставить информацию, либо опубликовать ее
Если сменить id параметра то кабзда и ты не определишь его в предыдущих историях - Пока не избавимся от конфига
Какая структура DB будет? MongoDB - это серверное решение? Правильное проектирование индексов. Много INSERT собираем в одну транзакцию. synchronous
Т.е. Каждый топик и gRPC запрос это соответствующий запрос в SQLite
Топик со значением - запрос на запись в current_values