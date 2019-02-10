![](https://github.com/avkondrat/SmartGarden/blob/master/GateWay/circuit%26board/GateWay.png)
![](https://github.com/avkondrat/SmartGarden/blob/master/GateWay/GateWay_3d.png)
![](https://github.com/avkondrat/SmartGarden/blob/master/GateWay/GateWay_real_1.jpg)
Файл прошивки хххх.bin можно загрузить различными способами. Смотрите [первоисточник](https://nodemcu.readthedocs.io/en/dev/flash/#nodemcu-pyflasher). 
После корректной прошивки и рестарта, светодиод загорается на 5 секунд и датчик готов к инициализации в вариантах нажатия на KEY_FLASH:
 - в течении последующих пяти морганий. Светодиод гаснет, происходит сброс настроек WiFi подключения. Датчик стартует в режиме точки доступа AVIOT_XXXXXX для настроек параметров WiFi, MQTT
![](https://github.com/avkondrat/SmartGarden/blob/master/GateWay/GateWay_config_1.png)
![](https://github.com/avkondrat/SmartGarden/blob/master/GateWay/GateWay_config_2.png)
 - если предыдущий сценарий не активирован светодиод включается на две секунды в ожидании запуска OTA режима прошивки. После перехода в режим беспроводной прошивки светодиод гаснет.

Все основные этапы работы микропрограммы сопровождаются сообщениями, которые могут быть считаны терминалом на скорости 115200.

case print files here https://www.thingiverse.com/thing:3401116