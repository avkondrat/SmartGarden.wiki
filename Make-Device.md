![](https://github.com/avkondrat/SmartGarden/blob/master/Device/circuit%26board/device.png)
![](https://github.com/avkondrat/SmartGarden/blob/master/Device/device_3d.png)
![](https://github.com/avkondrat/SmartGarden/blob/master/Device/device_real.jpg)
Используется такой LE1
![](https://github.com/avkondrat/SmartGarden/blob/master/Device/NRF24LE1.jpg)

Прошивка контроллера XXXXXX.bin файлом может быть произведена несколькими способами. Мной использовался такой [вариант](http://homes-smart.ru/index.php/oborudovanie/bez-provodov-2-4-ggts/54-programmirovanie-nrf24le1-cherez-raspberry-pi). 

[Подключение LE1 к малинке.](https://github.com/avkondrat/SmartGarden/blob/master/Device/NRF24LE1_prog_rasp.png)

Для изменения номера датчика необходимо установить [соответствующий байт](https://github.com/avkondrat/SmartGarden/blob/master/Device/device_set_number.png)

Для изменения времени (в секундах) между передачами необходимо установить [соответствующий байт](https://github.com/avkondrat/SmartGarden/blob/master/Device/device_set_pause.png)

Для изменений можно использовать HexFiend (mac)

case print files here https://www.thingiverse.com/thing:3401755