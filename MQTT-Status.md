 ## Запрос
`/status`

## Например

#### Запрос 
`Topic /home/room1/led1/BN-SZ01/status `  
      
#### Ответ
` Topic /home/room1/led1/BN-SZ01/status/status `  
`Message {"leds":"0","led":"0"} `
- leds - текущее значение яркости от 0 до 1000
- led - статус светодиода (1-on 0-off)

