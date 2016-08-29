# WeKast Dongle

## Устройство

MK809II
android 4.4.2. С батарейкой. Есть внутрення память. Нет кнопки питания. USB кабель нужен хороший (донглу нужно много энергии)
Default Access Point settings: ssid=wekast, default pass=12345678

## Tребования

По тех заданию - minSdkVersion 19 (4.4.2). Сейчас minSdkVersion 16, т.к. тестовое устройство с android 4.1.2
WeKast Dongle может работать только с одной презентацией (сохраняет в оперативной памяти)
WeKast Dongle работает только в landscape.

## JSON

Where ssid and pass are randomly generated

Dongle receive json from android application:

'{ "device": "android",
     "task": [{"command":"accessPointConfig",
                  "ssid":"wekastrandom",
                  "pass":"87654321"}]}'


Dongle receive json from ios application:

'{ "device": "ios",
     "task": [{"command":"accessPointConfig",
                  "ssid":"wekastrandom",
                  "pass":"87654321"}]}

## Scenarios

          ANDROID APPLICATION                                                    DONGLE
                                                                1. Start on Dongle default Access Point 
                                                                (with default SSID=wekast, pass=12345678)
2. Connect to default Access Point started on Dongle







