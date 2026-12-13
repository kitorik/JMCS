# Repeat actions
> Source: official JustMc assets (documentation/ru_RU) — updated 2026-12. Icon column references the original repo icons — ignore the links.

| Icon | ID | Name | Description | Category/Subcategory | Arguments | Returns | Works with | Additional info | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ![repeat_adjacently](../../../icons/actions/repeat_adjacently.png) | repeat_adjacently | Проход по смежным блокам | Поочерёдно присваивает переменной местоположения соседних блоков относительно указанного центрального блока. | repeat | variable: variable<br/>origin: location<br/>change_rotation: enum<br/>&nbsp;&nbsp;- TRUE<br/>&nbsp;&nbsp;- FALSE<br/>include_self: enum<br/>&nbsp;&nbsp;- TRUE<br/>&nbsp;&nbsp;- FALSE<br/>pattern: enum<br/>&nbsp;&nbsp;- CARDINAL<br/>&nbsp;&nbsp;- SQUARE<br/>&nbsp;&nbsp;- ADJACENT<br/>&nbsp;&nbsp;- CUBE | variable: location |  |  |  |
| ![repeat_for_each_in_list](../../../icons/actions/repeat_for_each_in_list.png) | repeat_for_each_in_list | Проход по списку | Поочерёдно проходит по каждому элементу указанного списка и присваивает его индекс и значение указанным переменным. Индексы начинаются с 0. | repeat | index_variable: variable<br/>value_variable: variable<br/>list: array | index_variable: number<br/>value_variable: any |  |  |  |
| ![repeat_for_each_map_entry](../../../icons/actions/repeat_for_each_map_entry.png) | repeat_for_each_map_entry | Проход по словарю | Поочерёдно проходит по каждому элементу указанного словаря и присваивает его ключ и значение указанным переменным. | repeat | key_variable: variable<br/>value_variable: variable<br/>map: map | key_variable: any<br/>value_variable: any |  |  |  |
| ![repeat_forever](../../../icons/actions/repeat_forever.png) | repeat_forever | Повторять вечно | Постоянно повторяет код внутри поршней. | repeat |  |  |  |  |  |
| ![repeat_multi_times](../../../icons/actions/repeat_multi_times.png) | repeat_multi_times | Цикл со счётчиком | Выполняет код внутри поршней указанное количество раз. В переменную записывается номер текущего повторения, начиная с 1. | repeat | variable: variable<br/>amount: number | variable: number |  |  |  |
| ![repeat_on_circle](../../../icons/actions/repeat_on_circle.png) | repeat_on_circle | Проход по окружности | Поочерёдно присваивает переменной местоположения точек окружности с указанными параметрами. | repeat | variable: variable<br/>center: location<br/>radius: number<br/>circle_points: number<br/>perpendicular_to_plane: vector<br/>start_angle: number<br/>angle_unit: enum<br/>&nbsp;&nbsp;- DEGREES<br/>&nbsp;&nbsp;- RADIANS | variable: location |  |  |  |
| ![repeat_on_grid](../../../icons/actions/repeat_on_grid.png) | repeat_on_grid | Проход по региону | Поочерёдно присваивает переменной местоположение каждого блока в регионе между двумя указанными углами. | repeat | variable: variable<br/>start: location<br/>end: location | variable: location |  |  |  |
| ![repeat_on_path](../../../icons/actions/repeat_on_path.png) | repeat_on_path | Проход по пути | Проходит по отрезкам между указанными местоположениями с заданным шагом, поочерёдно присваивая переменной текущее местоположение. | repeat | variable: variable<br/>locations: location[]<br/>step: number<br/>rotation: enum<br/>&nbsp;&nbsp;- TRUE<br/>&nbsp;&nbsp;- FALSE | variable: location |  |  |  |
| ![repeat_on_range](../../../icons/actions/repeat_on_range.png) | repeat_on_range | Цикл в диапазоне | Поочерёдно присваивает переменной числа от начального до конечного значения включительно с указанным шагом. При отрицательном шаге счёт идёт в обратную сторону. | repeat | variable: variable<br/>start: number<br/>end: number<br/>interval: number | variable: number |  |  |  |
| ![repeat_on_sphere](../../../icons/actions/repeat_on_sphere.png) | repeat_on_sphere | Проход по сфере | Поочерёдно присваивает переменной местоположения точек, равномерно распределённых по сфере. Если количество точек равно -1, оно подбирается автоматически по радиусу. | repeat | variable: variable<br/>center: location<br/>radius: number<br/>points: number<br/>rotate_location: enum<br/>&nbsp;&nbsp;- NO_CHANGES<br/>&nbsp;&nbsp;- INWARDS<br/>&nbsp;&nbsp;- OUTWARDS | variable: location |  |  |  |
| ![repeat_while](../../../icons/actions/repeat_while.png) | repeat_while | Цикл с условием | Выполняет код внутри поршней, пока выбранное условие истинно. | repeat |  |  |  |  |  |

## Quick ref
> Argument **names and types only**, one line per action/condition — scan this first. Exact enum values: see the full table row above. ⚠ deprecated = do not use.

- `repeat_adjacently` — variable: variable, origin: location, change_rotation: enum, include_self: enum, pattern: enum
- `repeat_for_each_in_list` — index_variable: variable, value_variable: variable, list: array
- `repeat_for_each_map_entry` — key_variable: variable, value_variable: variable, map: map
- `repeat_forever` — (no arguments)
- `repeat_multi_times` — variable: variable, amount: number
- `repeat_on_circle` — variable: variable, center: location, radius: number, circle_points: number, perpendicular_to_plane: vector, start_angle: number, angle_unit: enum
- `repeat_on_grid` — variable: variable, start: location, end: location
- `repeat_on_path` — variable: variable, locations: location[], step: number, rotation: enum
- `repeat_on_range` — variable: variable, start: number, end: number, interval: number
- `repeat_on_sphere` — variable: variable, center: location, radius: number, points: number, rotate_location: enum
- `repeat_while` — (no arguments)
