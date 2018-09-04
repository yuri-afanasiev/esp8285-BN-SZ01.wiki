## Запрос
`/leds`

## Параметры 
- status - значение яркости от 0 до 1000 
- smooth_change - плавная регулировка (1-on 0-off)

## Например
### (Уровень устройства) 
#### Включить на 100% с плавно нарастающей яркостью
`Topic /home/room1/led1/BN-SZ01/leds`

`Message  {"status":"1000","smooth_change":"1"}`
#### Ответ 
`Topic /home/room1/led1/BN-SZ01/leds/status`	
`Message {"status":"1000","activated":"2"}`
- status - текущее значение яркости от 0 до 1000
- activated - из какого источника произведено управление 2-mqtt 1-web

### (Уровень комнаты)
- На команды реагируют все BN-SZ01 которые находятся в комнате
#### Включить на 50% с плавно нарастающей яркостью 
` Topic /home/room1/BN-SZ01/leds`
` Message  {"status":"500","smooth_change":"1"}`
#### Ответ
`Topic /home/room1/led1/BN-SZ01/leds/status`	
`Message {"status":"500","activated":"2"}`
### (Уровень дома)
- На команды реагируют все BN-SZ01 которые находятся в доме
#### Включить на 0% с регулировкой яркости 
` Topic /home/BN-SZ01/leds`
` Message  {"status":"0","smooth_change":"1"}`
#### Ответ 
`Topic /home/room1/led1/BN-SZ01/leds/status`	
`Message {"status":"0","activated":"2"}`
***
## Без плавной регулировки
### (Уровень устройства) 
#### Включить на 100% 
`Topic /home/room1/led1/BN-SZ01/leds`
`Message  {"status":"1000","smooth_change":"0"}`
#### Ответ 
`Topic /home/room1/led1/BN-SZ01/leds/status`	
`Message {"status":"1000","activated":"2"}`
### (Уровень комнаты)
#### Включить на 50%
` Topic /home/room1/BN-SZ01/leds`
` Message  {"status":"500","smooth_change":"0"}`
#### Ответ
`Topic /home/room1/led1/BN-SZ01/leds/status`	
`Message {"status":"500","activated":"2"}`
### (Уровень дома)
#### Включить на 0% 
` Topic /home/BN-SZ01/leds`
` Message  {"status":"0","smooth_change":"0"}`
#### Ответ 
`Topic /home/room1/led1/BN-SZ01/leds/status`	
`Message {"status":"0","activated":"2"}`
