## Запрос
`/save_state`  
### Параметры
- save_state - запоминать % состояние 
- on_off - on/off при включении 
- soft_start - плавное включение

## Например

#### Запрос 
`Topic /home/room1/led1/BN-SZ01/save_state `  
      
#### Ответ
`Topic /home/room1/led1/BN-SZ01/save_state/status `  
`Message {"status":"1"} ` 