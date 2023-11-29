## lib/symbiote.js
Шаблонизатор [symbiotejs](https://symbiotejs.org/) используется для отображения компонент

## lib/stringformat.min.js
Библиотека для форматирования строк, дат и чисел [stringformat](https://github.com/dmester/sffjs)

Для поддержки других языков нужно скачать и поключить соответствующий [файл](https://github.com/dmester/sffjs/tree/master/dist/cultures)

## lib/wsBond.js
Модуль для общения Enviriot и компонент через Websockets
Если в компоненте есть атрибут с префиксом "data-", то значение из указанного топика при каждом изменении будет передоваться в соответствующий атрибут.

***

Конверторы:
### .format
Переводит значение в строки используя stringformat.min.js

`<x13-text data-value="/export/Test/T" data-value.format="0.0 °C"></x13-st_text>` 📝 12.23 ☞ 12.2 °C

### .color
Переводит значение в hsla цвет

  `<x13-signal data-value="/export/Test/device" data-value.color="false:#FF7F7F;true:#7FFF7F" label="Device status"></x13-signal>`

Если топик для конвертора не указан, используется значение из data-value

  `<x13-text data-value="/export/Test/Pressure" data-value.format="0.00 mmHg" data-bg_color.color="685:#7FBFFF;710:#7FFF7F;735:#FFBF7F"></x13-st_text>`

***

## lib/dygraph.min.js
[JavaScript charting library](https://dygraphs.com/)

Используется в компонентах graph и wheather

# Компоненты
## components/button.js
Кнопка
Аттрибуты:
* value - Топик, куда публикуется значение. При клике - true, через 100 милисекунд - false
* fg_color - foreground color
* bg_color - background color

`<x13-button data-value="/export/Test/Mute" data-fg_color="/export/Test/Muted" data-fg_color.color="false:#40808080;true:#000000;">&#128277;</x13-button>`





