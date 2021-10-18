# Составляющие 

* NanoPi NEO
Схема NanoPi NEO
![NanoPi-NEO - Интерфейс ввода-вывода общего назначения (GPIO)](https://sun9-14.userapi.com/impg/8HKVMryNLncOTy3Q-3PUNlXj4OULci-zIH8fkw/t5cnwTEcoso.jpg?size=829x320&quality=96&sign=f1c025eb52111b1a67be55fd7786e483&type=album)
![NanoPi-NEO ](https://sun9-19.userapi.com/impg/bMuZlmWKVQUWdISl0m_aVixjygNAaC9Puj9_dw/CKkSBgn76eo.jpg?size=1440x1920&quality=96&sign=98ade2c6a791b98a9178106b18559f4c&type=album)
* Pixhawk 4 Advanced Flight Controller
![Pixhawk 4](https://ae04.alicdn.com/kf/Hb8b9399c3bb842a9b0827faf96f1537bx/Holybro-Pixhawk-4-Neo-M8N-GPS-PM02-Combo.jpg)

* Провод для подключения
![Провод для подключения NanoPi NEO к Pixhawk 4](https://sun9-5.userapi.com/impg/2fHWPYfmRE7oSdYsbb2rZC53JLQ5088D_gr9fw/Qir0YqSj5m8.jpg?size=1440x1920&quality=96&sign=e9c74c119053a78ec6b486271d804766&type=album)

# Схема подключения NanoPi NEO к Pixhawk 4

> Подключаем один конец провода к пинам NanoPi NEO:
* 1 -> Отвечающим за питание - постоянное напряжение 5v
* 2 -> Земля (Gnd)
* 3 -> Uart1 - (TX)
* 4 -> Uart1 - (RX)
* 7 -> Uart1 - (RTS)
* 8 -> Uart1 - (CTS)

> Другой конец провода подключаем к разъему TELEM2  у Pixhawk 4 Advanced Flight Controller.
* 1 -> Отвечающим за питание - постоянное напряжение 5v
* 2 -> Uart1 - (RX)
* 3 -> Uart1 - (TX)
* 4 -> Uart1 - (RTS)
* 5 -> Uart1 - (CTS)
* 6 -> Земля (Gnd)

![Схема подключения](https://sun9-54.userapi.com/impg/TgiISr0HZbeIrH1dfrtAZabDidm73V6hiTwocg/301wKN3JtUc.jpg?size=859x384&quality=96&sign=1431a33e7e9262c01d835c99a39fb20a&type=album)

В нашем проекте NanoPi NEO будет получать питание от другого блока питания (схема приведена ниже)
![Схема подключения](https://sun9-54.userapi.com/impg/TgiISr0HZbeIrH1dfrtAZabDidm73V6hiTwocg/301wKN3JtUc.jpg?size=859x384&quality=96&sign=1431a33e7e9262c01d835c99a39fb20a&type=album)
![Схема подключения](https://sun9-32.userapi.com/impg/r5CWjSFOowPPa3KAvzs8kdXJIu1DesDnqnbqxA/hJVhbZmez8c.jpg?size=1132x413&quality=96&sign=08ac8b440d6ec41b4b1c380799c2a8bc&type=album)