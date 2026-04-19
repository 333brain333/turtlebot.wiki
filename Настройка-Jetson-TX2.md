### Установка аудиокарты
У меня внешняя USB-аудиокарта (поз. 4 на схеме подключения) не заработала сходу, я проделал следующие шаги для настройки:
1. принудительно установить драйвер аудиокарты `sudo modprobe snd-usb-audio`
2. открыть файл `sudo nano /etc/modprobe.d/alsa-base.conf`, закоментировать строку `options snd-usb-audio index=-2`. И после неё сразу добавить строку `options snd-usb-audio index=1,2 vid=0x046d,0x1b3f pid=0x082d,0x2008`.  vid и pid можно найти в выводе команды lsusb. В команде моей указано два индекса, т.к. я сразу настраиваю индексы и для usb камере (поз. 3 на камере). Её vid и pid также узнал через lsusb.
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