Инструкции по настройке

После выполнения инструкции получишь микроконтроллер, который способен управлять движением колёс по командам UART

1. Установить [VSCode](https://code.visualstudio.com/download)
2. Установить плагин [PlatformIO](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide) в VSCODE
3. Склонировать/скачать архив с [репозиторием](https://github.com/333brain333/turtlebot#), к прмеру, в C:\Users\ВашПользователь\Documents\turtlebot\
4. Открыть PlatformIO, в нём выбрать - **pick a folder**  
![alt](https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/instructions/pic_a_folder.png)
выбрать в окне папку C:\Users\ВашПользователь\Documents\turtlebot\src\esp32  
5. В Explorer VSCode откройте файл turtlebot/src/esp32/src/main.cpp
6. Подключите esp32 turtlebot к USB вашего компьютера  
<a href="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/instructions/esp32_to_pc.png"><img src="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/instructions/esp32_to_pc.png" width="400" alt="Robot front view" /></a>
7. Внизу VSCOde выберите COM порт, к которому подключен ESP32 (см. ниже)
8. Нажмите кнопку сборки и прошивки микроконтроллера  
<a href="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/instructions/build_esp32_pio.png"><img src="https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/instructions/build_esp32_pio.png" width="400" alt="Robot front view" /></a>
9. При успешной прошивке внизу терминала будет надпись **Success**