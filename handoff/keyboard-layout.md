# Handoff: kolesnikof.keyboard-layout

Дата: 2026-12-03. Рабочее дерево чистое, ветка `main` совпадает с `origin/main`. HEAD: `03de293`.

Запрошенная правка отступов закончена и закоммичена. Открытой задачи нет.

## Что это

Клон штатного bar-widget раскладки. Идентификатор `kolesnikof.keyboard-layout`, `omarchy.clonedFrom` = `omarchy.keyboard-layout`. Точка входа: `KeyboardLayout.qml`. Модель без Qt: `KeyboardLayoutModel.js`. Флаги: `flags/rect/` и `flags/circle/`.

Виджет показывает активную раскладку XKB флагом или коротким кодом и по клику переключает её. Раскладки машины: `us`, `ru` в `~/.config/hypr/input.lua`.

## Настройки

Живые поля лежат рядом с `id` в записи правой секции `~/.config/omarchy/shell.json`. Этот файл вне git плагина. Сейчас в записи только:

```json
{ "id": "kolesnikof.keyboard-layout", "layoutDisplay": "flag" }
```

Остальное берётся из значений по умолчанию в `KeyboardLayout.qml`:

| Ключ в shell.json | Свойство | По умолчанию |
|---|---|---|
| `layoutDisplay` | `layoutDisplay` | `"flag"`; `"text"` — код языка, любое другое значение — флаг |
| `flagShape` | `flagShape` | `"circle"`; ещё `"rounded"` и `"rect"` |
| `fontSize` | `fontSize` через `fontTokenSize` | `"title"`. Имена шагов оболочки: caption, body-small, body, subtitle, title, heading, display, display-large. Неизвестное имя даёт title. Не пиксели. |
| `horizontalMargin` | `marginValue` | `[6, 6]`. Одно число — обе стороны. Список `[left, right]` или строка `"left right"`. |

`setting()` читает эти поля. После того как компонент уже их читает, правка `shell.json` подхватывается без перезапуска. Правка QML или JS требует `omarchy restart shell`: живой экземпляр держит старую компиляцию.

## Отступы

Исправление: коммит `9bdf498` (`Keep equal side insets when the layout margin is a list.`). Diff не копировать, он в этом коммите.

Суть, без которой легко вернуть баг:

- Свойство виджета нельзя называть `horizontalMargin`. У `WidgetButton` так называется один `real`, и его привязка к `0` затирает список.
- Список лежит в `marginValue`. Число считается в `marginNumber(value, side)`, и привязки `marginLeft` / `marginRight` передают `marginValue` аргументом. Чтение списка только внутри функции не подписывает привязку, и отступы остаются 0.
- На горизонтальной панели `customSlot` всегда истинен: и флаг, и подпись ставятся явно, `x` равен левому отступу, ширина слота равна контенту плюс оба отступа. У кнопки при этом `horizontalMargin: 0` и своя подпись скрыта. Вертикальная панель оставляет штатную кнопку.
- Проверено на панели внизу, монитор eDP-1, масштаб 1.6: при `[6, 6]` слот был 26 (флаг 14 плюс 6 и 6). Зазор до края экрана вырос с ~8 (собственный отступ панели) до ~14.

Поздние коммиты после `9bdf498` — текст листинга, README, лицензия, превью и игнор кэша. Поведение виджета они не меняют: `186799f`, `843e35f`, `7e68801`, `8f53abd`, `03de293`.

## Границы

- Править только этот клон. Не трогать `/usr/share/omarchy`.
- Не снимать `omarchy.clonedFrom` и не публиковать плагин, пока это не попросят.
- Не коммитить и не пушить без прямой просьбы. Сообщения коммитов на английском.
- Строки и комментарии в коде на английском.
- `omarchy plugin validate` и `/usr/lib/qt6/bin/qmllint -I /usr/share/omarchy/shell` должны завершаться с кодом 0. Предупреждения qmllint про неразрешённые импорты оболочки — среда, не регрессия.

## Suggested skills

- `omarchy-plugin-development` — любая правка QML, манифеста, валидации или публикации.
- `omarchy-plugin-kolesnikof` — идентификатор, пути и имя клона.
- `omarchy` — если меняется `~/.config/omarchy/shell.json`, тема, шрифт оболочки или Hyprland. Это не разработка плагина.
