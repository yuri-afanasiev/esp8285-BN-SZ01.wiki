## Запрос
`/reset`
### Например
### (Уровень устройства)
` Topic /home/room1/led1/BN-SZ01/reset   `                  

#### (Уровень комнаты)
`Topic /home/room1/BN-SZ01/reset`

#### (Уровень дома)
- Перезагружаются устройства только sonoff-touch

`Topic /home/BN-SZ01/reset`

#### Ответ 
` Topic /home/room1/led1/BN-SZ01/reset/status`

` Message {"status":"1"}`