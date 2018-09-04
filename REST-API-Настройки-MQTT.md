#### Запрос для записи данных
 ```/api19  ```
#### Параметры
- on_off  0-off 1-on
- server_mqtt
- port
- username_mqtt     
- password_mqtt
- name
- group

#### Например 
 ``` /api19?on_off=1&server_mqtt=&port=&username_mqtt=&password_mqtt=&name=led1&group=room1  ```

#### Ответ
 ```  {"status":"1"}  ```

#### Запрос для чтения данных
```/json19``` 

#### Ответ

```{"on_off":"1","server_mqtt":"","port":"","username_mqtt":"","password_mqtt":"","name":"led1","group":"room1","device_level":"/home/room1/led1/BN-SZ01","room_level":"/home/room1/BN-SZ01","house_level":"/home/BN-SZ01"} ```
