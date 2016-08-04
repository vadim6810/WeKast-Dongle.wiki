# WeKast Dongle

## Устройство

android 4.4.2. С батарейкой. Есть внутрення память. Нет кнопки питания.

default ssid=wekast, default pass=12345678

## Tребования

По тех заданию - minSdkVersion 19 (4.4.2). Сейчас minSdkVersion 16, т.к. тестовое устройство с android 4.1.2

WeKast Dongle может работать только с одной презентацией.

WeKast Dongle работает только в landscape.

## Описание

При загрузке android устройства загружается приложение

1. Подключение к Access Point

Проверяет состояние Wifi модуля, если выключен то включает его.



Check Wifi status, if WiFi switched off -> turn on.
Application starts searching WiFi Access Point (started on Client phone/tablet device).
1. Connect to Access Point
If WiFi Access Point “wekast” is working connect to it.
 (Service searching WiFi Access Point with SSID = “wekast”) Service run after wifi enabling.
2. Connect to “GATEWAY”:8888
3. Service (open sockets in service)
- Ping -> presentation id
- Upload
- Show(number of slide) 
- Config



