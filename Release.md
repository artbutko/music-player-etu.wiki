### Инструкция по сборке
Проект состоит из двух под-проектов, основная часть использует результат сборки (исполняемый файл) дополнительной части. Поэтому для сборки приложения, необходимо:
1. Открыть в QtCreator файл проекта MP3Player (https://github.com/artbutko/music-player-etu/blob/main/Mp3Player.pro)
2. Собрать проект MP3Player - основной проект
3. Открыть в QtCreator файл проекта Spectrum (https://github.com/artbutko/music-player-etu/blob/main/spectrum/spectrum.pro)
4. Собрать проект Spectrum - вспомогательный проект
5. Добавить исполняемый файл собранного проекта Spectrum в папку с исполняемым файлом собранного проекта MP3Player

### Исполняемые файлы
В папке bin/ находятся готовые к запуску версии приложения для Windows и OS X (соответственно, в папках Release и Release_OS_X)  
Исполняемый файл для Windows : https://github.com/artbutko/music-player-etu/blob/main/bin/Release/Mp3Player.exe  
OS X будет отображать папку Release_OS_X как исполняемое приложение (но сам по себе исполняемый файл - https://github.com/artbutko/music-player-etu/blob/main/bin/Release_OS_X/Mp3Player.app/Contents/MacOS/Mp3Player)

### Демонстрация
https://github.com/artbutko/music-player-etu/blob/main/videos/Iteration%20%233.wmv  
https://github.com/artbutko/music-player-etu/blob/main/videos/Mac%20OS%20release.mov  
Это два видео-демо запуска приложения на разных платформах.  
Все основные требования (воспроизведение, перемотка, плейлисты, визуализация) были выполнены