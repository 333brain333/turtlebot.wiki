Инструкции по настройке

После выполнения инструкции получишь микроконтроллер, который способен управлять движением колёс по командам UART

1. Установи [VSCode](https://code.visualstudio.com/download)
2. Установи плагин [PlatformIO](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide) в VSCODE
3. Склонируй/скачай архив с [репозиторием](https://github.com/333brain333/turtlebot#), к прмеру, в C:\Users\ТвойПользователь\Documents\turtlebot\
4. Открой PlatformIO, в нём выбери - **pick a folder**  
![alt](https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/instructions/pic_a_folder.png)
выбрать в окне папку C:\Users\ТвойПользователь\Documents\turtlebot\src\esp32  
5. В Explorer VSCode открой файл turtlebot/src/esp32/src/main.cpp
6\*. Измерь расстояние между центрами колёс, если оно отличается от того, что в репозитории  
<a href="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/instructions/wheel_base.png"><img src="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/instructions/wheel_base.png" width="400" alt="Robot front view" /></a>  
7\*. Измерь диаметр колёс, если он отличается от того, что в репозитории  
<a href="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/instructions/wheel_diameter.png"><img src="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/instructions/wheel_diameter.png" width="400" alt="Robot front view" />  </a>  
Укажи измеренные значения в переменных в main.cpp  
```python
const float WHEEL_DIAMETER = 68.0; // Укажите ваш диаметр колёс
const float WHEEL_BASE = 185.0; // Укажите ваще расстояние между колёсами
const float ENCODER_RESOLUTION = 330.0;
```
8. Включи питание робота (нажми на кнопку питания сзади). Подключи esp32 turtlebot к USB компьютера  
<a href="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/instructions/esp32_to_pc.png"><img src="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/instructions/esp32_to_pc.png" width="400" alt="Robot front view" /></a>
9. Внизу VSCOde выбери COM порт, к которому подключен ESP32 (см. ниже)
10. Нажми кнопку сборки и прошивки микроконтроллера  
<a href="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/instructions/build_esp32_pio.png"><img src="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/instructions/build_esp32_pio.png" width="400" alt="Robot front view" /></a>
11. При успешной прошивке внизу терминала будет надпись **Success**
----------
\* - опциональные пункты