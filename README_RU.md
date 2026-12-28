# Focus Blanket

[English](README.md) · **Русский**

Когда видишь склейку на таймлайне, поневоле её ждёшь. Focus Blanket прячет волны в REAPER на время прослушивания. Можно оставить однотонный фон или смотреть, как медленно падают капли, катятся волны или загораются светлячки.

| Rain | Sea | Fireflies | Static |
| :---: | :---: | :---: | :---: |
| ![Rain](assets/rain.png) | ![Sea](assets/sea.png) | ![Fireflies](assets/fireflies.png) | ![Focus Blanket](assets/ui.png) |
| [Скачать Lua](https://github.com/patch-34/focus-blanket/raw/refs/heads/main/Focus_Blanket_Rain.lua) | [Скачать Lua](https://github.com/patch-34/focus-blanket/raw/refs/heads/main/Focus_Blanket_Sea.lua) | [Скачать Lua](https://github.com/patch-34/focus-blanket/raw/refs/heads/main/Focus_Blanket_Fireflies.lua) | [Скачать Lua](https://github.com/patch-34/focus-blanket/raw/refs/heads/main/Focus_Blanket.lua) |

[Видео из REAPER · 30 секунд](https://github.com/patch-34/focus-blanket/raw/refs/heads/main/assets/Focus_Blanket_REAPER.mp4) · 0:00 Дождь · 0:10 Море · 0:20 Светлячки

## Как пользоваться

Запусти скрипт, чтобы скрыть монтаж. Запусти его ещё раз, чтобы вернуться к проекту. У каждого варианта своё действие в REAPER. Можно установить только тот, который нравится, и назначить ему горячую клавишу.

**Rain, Sea и Fireflies (0.2.0)** двигают пустые айтемы на одной временной дорожке. Движение не зависит от звука. Чтобы сменить сцену, запусти другой анимированный вариант. На время работы скрипты приглушают фон и курсоры, скрывают сетку, а при выходе возвращают прежние настройки. Если воспроизведение продвинулось, ты вернёшься к месту прослушивания с прежним масштабом.

**Static (1.0.0)** — исходный скрипт. Он закрывает проект одним однотонным айтемом длиной не меньше 30 секунд. При переходе со статичного варианта на анимацию или обратно сначала выключи текущий скрипт.

> Перед монтажом, сохранением или рендером выключи Focus Blanket. Пока скрипт работает, временная дорожка остаётся частью проекта.

## Установка

1. Скачай нужный Lua-файл из таблицы. В REAPER открой **Options → Show REAPER resource path in explorer/finder** и положи файл в папку `Scripts`.
2. Открой **Actions → Show action list → New action → Load ReaScript** и выбери файл.
3. Найди **Focus Blanket** в списке действий, выбери установленный вариант и нажми **Run**.

Анимированные версии рассчитаны на REAPER 7. Проверены в REAPER 7.86 под Linux. Дополнительные расширения не нужны.

### ReaPack · Только статичный вариант

Добавь [каталог patch34](https://raw.githubusercontent.com/patch-34/patch34-reapack/main/index.xml) через **Extensions → ReaPack → Import repositories…** и установи **Focus Blanket** в **Browse packages**. Три анимированных варианта можно скачать отдельно из таблицы выше.

## Лицензия

[MIT](LICENSE) · [Aleksei Vorobev / patch34](https://github.com/patch-34)
