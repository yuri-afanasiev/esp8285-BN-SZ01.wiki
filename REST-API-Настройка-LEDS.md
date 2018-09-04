#### Запрос для записи данных
`/api20` 
#### Параметры
- on_off  ON / OFF при включении (0-off 1-on)
- save_state Запоминать % состояние (0-off 1-on)
- soft_start Плавное включение (0-off 1-on)
#### Например 
`http://192.168.1.233/api20?on_off=0&save_state=0&soft_start=0`

#### Ответ 
`{"status":"1"}`

#### Запрос для чтения данных 
 `/json20`

#### Ответ  
{"save_state":"1","on_off":"0","soft_start":"1"}
 