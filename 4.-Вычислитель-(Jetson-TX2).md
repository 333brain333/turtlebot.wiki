### Первоначальная настройка
#### Сеть
Для первоначальной настройки проще всего подключить монитор и клавиатуру к Jetson для настройки сети. После настройки сети, монитор и кавиатура больше не понадобятся.  

Подключите Jetson к wifi сети командой `sudo nmcli d wifi connect "wifi_name" password "12345678"`.  Если подключение не удаётся, просканируйте список доступных wifi сетей `sudo nmcli d wifi list`, после этого повторно выполните подключение, если сеть есть в перечне доступных сетей.  
Затем настройте у подклчючённой сети автоподключение `sudo nmcli c modify wifi_name connection.autoconnect yes`

#### Имя устройства
|Имя устройства|turtlebot|
|-|-|
|Пользователь|на ваше усмотрение|  

Для настройки имени устройства:
1. установите новое имя `sudo hostnamectl set-hostname <новое_имя_хоста>`  
2. обновите файл /etc/hosts: Откройте файл редактором (например, nano) `sudo nano /etc/hosts`, замените старое имя хоста на новое в строке, начинающейся с 127.0.1.1.



### Удобный способ узнать IP адрес wifi сети turtlebot
C Ubuntu выполните команду `ping turtlebot.local`, при работающем avahi-daemon на turtlebot и на вашем компьютере, будет выведен ip адрес устройства

### Установка аудиокарты
У меня внешняя USB-аудиокарта (поз. 4 на схеме подключения) не заработала сходу, я проделал следующие шаги для настройки:
1. принудительно установить драйвер аудиокарты `sudo modprobe snd-usb-audio`
2. открыть файл `sudo nano /etc/modprobe.d/alsa-base.conf`, закоментировать строку `options snd-usb-audio index=-2`. И после неё сразу добавить строку `options snd-usb-audio index=1,2 vid=0x046d,0x1b3f pid=0x082d,0x2008`.  vid и pid можно найти в выводе команды lsusb. В команде моей указано два индекса, т.к. я сразу настраиваю индексы и для usb камеры (поз. 3 на [схеме подключения](https://github.com/333brain333/turtlebot/wiki/%D0%A1%D1%85%D0%B5%D0%BC%D0%B0-%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D1%8F)). Её vid и pid также узнал через lsusb.
3. открыть файл `sudo nano /etc/asound.conf`, заменить всё в файле на строки:
```
pcm.!default {
    type plug
    slave.pcm "hw:2,0"
}

ctl.!default {
    type hw
    card 2
}
```
4. перезагрузить `sudo reboot`
5. открыть микшер звука, проверить, чтобы уровни звука были не 0, и не стояли MM внизу столбцов (это mute). Чтобы размьютить - нажать m на клавиатуре. ![](https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/alsamixer.png)
6. после натройки увровни сигналов сохраните настроки `sudo alsactl store`
7. проверка, что всё заработало - `sudo speaker-test -D hw:2,0 -c 2 -twav` - должна быть фраза "Front left".

P.S.
Если вы захотите загрузить музыку на робота и запустить воспроизведение, установите плеер 
```
sudo add-apt-repository universe
sudo apt update
sudo apt install mpv
mpv --no-video music.flac
```


### Проверка работы USB WEB камеры
Чтобы просто проверить, что изображение с камеры доступно:
1. скачайте [go2rtc для arm64](https://github.com/AlexxIT/go2rtc/releases/download/v1.9.14/go2rtc_linux_arm64) на turtlebot
2. сделайте файл исполняемым `sudo chmod +x ./go2rtc_linux_arm`
3. добавьте текущего пользователя в группу  video `sudo usermod -aG video,audio $USER`
4. закройте и откройте терминал заново (обновятся права для текущего пользователя)
5. запустите `./go2rtc_linux_arm`
6. с телефона/ноутбука откройте в браузере `192.168.10.1:1984`, предварительно узнав ip адрес вашего turtlebot в вашей сети
7. перейдите в ![](https://raw.githubusercontent.com/333brain333/turtlebot/refs/heads/main/pics/go2rtc_config.png) config, вставьте строки:
```
streams:
  webcam:
    - exec:ffmpeg -f v4l2 -input_format mjpeg -i /dev/video0 -c:v copy -f mjpeg -
```
8. нажмите save&restart
9. перейдите в go2rtc
10. нажмите stream на появившейся webcam
11. у вас должно показываться изображение с камеры


