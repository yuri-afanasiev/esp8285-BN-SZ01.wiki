### brightness - значение яркости от 0 до 1000
### smooth_change - плавная регулировка (1-on 0-off)
***
## Например 
Включить на 100% с плавно нарастающей яркостью `http://192.168.1.233/leds?brightness=1000&smooth_change=1`
### Ответ
 `{"status":"1000","activated":"1"}`
##
### status - текущее значение яркости от 0 до 1000
### activated - из какого источника произведено управление 2-mqtt 1-web 
***
#### Включить на 50% с плавно нарастающей яркостью `http://192.168.1.233/leds?brightness=500&smooth_change=1`
### Ответ
 `{"status":"500","activated":"1"}`
***
#### Включить на 0% с регулировкой яркости `http://192.168.1.233/leds?brightness=0&smooth_change=1`
#### Ответ
 `{"status":"0","activated":"1"}`
***
## Без плавной регулировки
## Например  
#### Включить на 100%  `http://192.168.1.233/leds?brightness=1000&smooth_change=0`
### Ответ
 `{"status":"1000","activated":"1"}`
***
#### Включить на 50%  `http://192.168.1.233/leds?brightness=500&smooth_change=0`

### Ответ
 `{"status":"500","activated":"1"}`
***
#### Включить на 0%  `http://192.168.1.233/leds?brightness=0&smooth_change=01`
#### Ответ
 `{"status":"0","activated":"1"}`
***