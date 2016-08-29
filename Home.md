# WeKast Dongle

## Устройство

MK809II
android 4.4.2. С батарейкой. Есть внутрення память. Нет кнопки питания. USB кабель нужен хороший (донглу нужно много энергии)
Default Access Point settings: ssid=wekast, default pass=12345678

## Tребования

По тех заданию - minSdkVersion 19 (4.4.2). Сейчас minSdkVersion 16, т.к. тестовое устройство с android 4.1.2
WeKast Dongle может работать только с одной презентацией (сохраняет в оперативной памяти)
WeKast Dongle работает только в landscape.

## Описание

При загрузке android устройства загружается приложение

1. Подключение к Access Point
Проверяет состояние Wifi модуля, если выключен то включает его.
Приложение ищет Access Point wekast запущенный поблизости.
Если находит, то подключается к нему.

2. Connect to “GATEWAY”:8888

3. Service (open sockets in service)

Ping -> presentation id

Upload

Show(number of slide) 

Сonfig

## JSON

Where ssid and pass are randomly generated

Dongle receive json from android application:

{	

"device":	"android",

	"task":		[{"command":"accessPointConfig",

				"ssid":"wekastrandom",

				"pass":"87654321"}]

}

Dongle receive json from ios application:

{	

"device":	"ios",

	"task":		[{"command":"accessPointConfig",

				"ssid":"wekastrandom",

				"pass":"87654321"}]

}


(`)

(`{	

"device":	"ios",

	"task":		[{"command":"accessPointConfig",

				"ssid":"wekastrandom",

				"pass":"87654321"}]

})

(`)

(`)

asd
