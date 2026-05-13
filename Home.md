Этот проект посвящён разработке 2х колёсного робота по типу turtlebot с док-станцией в рамках курса [ROS2 — Введение в робототехнику](https://stepik.org/course/221157/promo#toc)  
|**Общий вид**|**Внутри робота**|**Вид снизу**|
|------------------------------------------|-----------------------------|-----------------------------|
|<a href="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/v2_case/front_scheme.png"><img src="https://github.com/333brain333/turtlebot/blob/main/pics/v2_case/front_scheme.png" width="400" alt="Robot front view" /></a>|<a href="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/v2_case/inside_scheme.png"><img src="https://github.com/333brain333/turtlebot/blob/main/pics/v2_case/inside_scheme.png" width="400" alt="Robot front view" /></a>|<a href="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/v2_case/bot_scheme.png"><img src="https://github.com/333brain333/turtlebot/blob/main/pics/v2_case/bot_scheme.png" width="400" alt="Robot front view" /></a>|
  
|Характеристики||
|------------------------------------------|-----------------------------|
|**Массогабаритные**||
| Размеры робота без докстанции, мм, ШхДхВ | 250х250х86.5                |
|Вес, кг|2.5|
| Степень защищённости                     | IP00                        |
|**Питание**||
| Зарядка                                  | от докстанции, 16.8В        |
| Ёмкость аккумулятора, А*ч                | 5000-9000                   |
|Потребление на стоянке с полностью заряженной батареей, Вт|~9|
| Время работы от аккумулятора 6А*ч в режиме ожидания, ч           | ~7                          |
|**Функции**||
| Встроенный динамик                       | есть                        |
| Встроенная подсветка                     | есть                        |
| Встроенная вентиляция                    | есть                        |
| Встроенный микрофон                      | есть                        |
| Сенсоры                                  | лидар LD19, камера Logitech |

На данный момент добавлен WEB интерфейс на turtlebot.local:8000
|Вкладка состояния робота: нагрузка Jetson, память, температура, заряд батареи, напряжение, ток потребления и время работы системы. Также кнопка выключения turtlebot выключает Jetson, подсветку и моторы|<a href="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/web_status.png"><img src="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/web_status.png" width="300" alt="Robot front view" /></a>|
|-|-|
|Вкладка управления PID и колёсами|<a href="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/web_pid.png"><img src="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/web_pid.png" width="300" alt="Robot front view" /></a>|
|Вкладка с изображением с камеры|<a href="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/web_cam.png"><img src="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/web_cam.png" width="300" alt="Robot front view" /></a>|
|Вкладка настройки подсветки|<a href="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/web_led.png"><img src="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/web_led.png" width="300" alt="Robot front view" /></a>|


### Краткая инструкция, чтобы начать  
 - для начала, предлагаю ознакомиться с [0. Схемы подключения & компонентов](https://github.com/333brain333/turtlebot/wiki/0.-%D0%A1%D1%85%D0%B5%D0%BC%D1%8B-%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D1%8F-&-%D0%BA%D0%BE%D0%BC%D0%BF%D0%BE%D0%BD%D0%B5%D0%BD%D1%82%D0%BE%D0%B2);
- затем закупить компоненты в соответсвии с [1. Список покупок (BOM)](https://github.com/333brain333/turtlebot/wiki/1.-%D0%A1%D0%BF%D0%B8%D1%81%D0%BE%D0%BA-%D0%BF%D0%BE%D0%BA%D1%83%D0%BF%D0%BE%D0%BA-(BOM));
- сборка по [2. CAD файлы & сборка](https://github.com/333brain333/turtlebot/wiki/2.-CAD-%D1%84%D0%B0%D0%B9%D0%BB%D1%8B-&-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B0)
- прошей ESP32 в соответствии с [3. Микроконтроллер (ESP32)](https://github.com/333brain333/turtlebot/wiki/3.-%D0%9C%D0%B8%D0%BA%D1%80%D0%BE%D0%BA%D0%BE%D0%BD%D1%82%D1%80%D0%BE%D0%BB%D0%BB%D0%B5%D1%80-(ESP32))
- настрой Jetson вот так [4. Вычислитель (Jetson TX2)](https://github.com/333brain333/turtlebot/wiki/4.-%D0%92%D1%8B%D1%87%D0%B8%D1%81%D0%BB%D0%B8%D1%82%D0%B5%D0%BB%D1%8C-(Jetson-TX2))