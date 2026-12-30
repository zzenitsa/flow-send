<p align="right"><a href="README.md">English</a> &nbsp; / &nbsp; <strong>Русский</strong></p>

![Flow Send для Dot. В личном чате Telegram ролик и проект After Effects, в канале FlowFrames подборка с Астой из Black Clover.](docs/flowframes-channel.ru.webp)

<p align="center">
  Попросите <strong>Dot</strong> прислать файл с ПК в личный чат Telegram или собрать из роликов SVFI и FlowFrames альбомы для канала.
</p>

<p align="center">
  <a href="https://github.com/zzenitsa/flow-send/releases/latest/download/Install-FlowSend.exe"><img src="docs/download.ru.svg" alt="Скачать Flow Send для Windows x64" width="216" height="44"></a>&nbsp;
  <a href="https://github.com/zzenitsa/flow-send/releases/latest/download/Flow-Send-Windows-x64.zip"><img src="docs/zip.svg" alt="Скачать ZIP с инструкциями и исходниками FFmpeg" width="84" height="44"></a>
</p>

<p align="center">
  <a href="docs/setup.md">Настройка</a> &nbsp; · &nbsp; <a href="docs/large-files.md">Файлы до 2 ГБ</a> &nbsp; · &nbsp; <a href="https://github.com/zzenitsa/flow-send/releases/latest">Что нового</a>
</p>

## Начните с личного чата

1. **Запустите установщик** на Windows 10 или 11 x64 и подключите своего бота. Нажмите на ник, чтобы открыть профиль в Telegram. Перед привязкой сверьте числовой ID.
2. **Выберите папки.** При первой установке доступны все локальные диски. Исключите личные папки или отключите общий доступ и добавьте нужные каталоги.
3. **Укажите получателей.** Выберите «Только ЛС» или добавьте свои каналы. Проверьте настройки и сохраните их.

В новом чате Dot напишите **«Проверь Flow Send без отправки»**. Команды принимает Dot на вашем ПК. Бот в Telegram только доставляет файлы.

<p align="center">
  <a href="docs/ui/account-ru.png"><img alt="Проверка имени и ID перед привязкой" src="docs/ui/account-ru.png" width="46%"></a>&nbsp;
  <a href="docs/ui/channels-ru.png"><img alt="Настройка каналов и выбор личного чата" src="docs/ui/channels-ru.png" width="46%"></a>
</p>

## Что сказать Dot

| Запрос | Что произойдёт |
| --- | --- |
| Скинь Final.mp4 и проект After Effects в ЛС | В чате появятся видео с плеером и оригинал проекта. |
| Пришли фото файлом | Фото придёт документом без сжатия. |
| Покажи последние четыре папки SVFI и предложи теги | Dot покажет подборки и теги без публикации. |
| Сначала пришли эти ролики в ЛС | В личном чате появятся альбомы. Теги добавятся только по просьбе. |

**50 МБ на файл** в ЛС и каналы без API ID и hash. FFmpeg уже в комплекте. [Подключить до 2 ГБ](docs/large-files.md).

## Как выглядит публикация FlowFrames

Две папки по 20 разных клипов с Астой дают **четыре альбома по десять роликов**. Хештеги идут одним сообщением после последнего альбома.

> #BlackClover #Asta

Dot проверяет готовность роликов от 60 FPS и пропускает повторы по журналу канала. Для обычных файлов порога FPS нет. Персонажей он определяет по выборочным кадрам, поэтому может пропустить посторонний клип. Общие сцены с героем остаются в подборке.

Для публикации без повторного подтверждения скажите **«Залей сразу последние две папки SVFI в канал „Мои эдиты“ без подтверждения»**. Разрешение действует один раз. При сомнениях в выборе роликов, героя или канала Dot уточнит детали.

## Обновления

Начиная с 3.4 Dot может сообщить о новой версии после работы. Скажите **«Проверь обновления Flow Send»** или **«Да, обнови»** после предложения. [Как работает проверка](docs/setup.md#обновления-через-dot).

[Последний релиз](https://github.com/zzenitsa/flow-send/releases/latest) · [FFmpeg](docs/ffmpeg.md) · [Условия использования](NOTICE.txt)
