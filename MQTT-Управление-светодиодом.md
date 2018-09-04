## Запрос
`/led`

## Параметры 
- status 0 - OFF 1 - ON

## Например
## (Уровень устройства)
- Состояние светодиода не сохраняется при перезагрузке
#### Включение
`Topic /home/room1/led1/BN-SZ01/led `
`Message  {"status":"1"}`

#### Ответ
`Topic /home/room1/led1/BN-SZ01/led/status `
`Message  {"status":"1","activated":"2"}`
- status 0-off 1-on
- activated - из какого источника произведено управление 2-mqtt 1-web
#### Выключение 
`Topic /home/room1/led1/BN-SZ01/led `
`Message  {"status":"0"}`

#### Ответ
`Topic /home/room1/led1/BN-SZ01/led/status `
`Message  {"status":"0","activated":"2"}`

## (Уровень комнаты)
- На команды реагируют все BN-SZ01 которые находятся в комнате
#### Включение
`Topic /home/room1/BN-SZ01/led `
 
`Message  {"status":"1"}`

#### Ответ 
`Topic /home/room1/led1/BN-SZ01/led/status`

`Message  {"status":"1","activated":"2"} `

#### Выключение 
`Topic /home/room1/BN-SZ01/led`    
 
`Message  {"status":"0"}`
#### Ответ
`Topic /home/room1/led1/BN-SZ01/led/status`
	
`Message  {"status":"0","activated":"2"} `

## (Уровень дома)
- На команды реагируют все BN-SZ01 которые находятся в доме
#### Включение
` Topic /home/BN-SZ01/led `

` Message  {"status":"1"} `

#### Ответ
` Topic /home/room1/led1/BN-SZ01/led/status `

` Message  {"status":"1","activated":"2"} `

#### Выключение
`Topic /home/BN-SZ01/led `
         
`Message  {"status":"0"} `

#### Ответ
`Topic /home/room1/led1/BN-SZ01/led/status `

`Message  {"status":"0","activated":"2"} `

 