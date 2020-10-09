## Доступные методы для управления пользовательским интерфейсом LUA.

### _void_ Initialize()
Инициализирует новую вкладку с вашим скриптом у загрузившего LUA пользователя.
```lua
UI:Initialize()
```
---
### _Label_ Label(text, size, location_x, location_y, panel)
Тип | Аргумент | Описание
--- | --- | --- 
string | text | Отображаемый текст
float | size | Размер шрифта текста
int | location_x | Позиция по оси X
int | location_y | Позиция по оси Y
Panel | panel | Экземпляр родительского контейнера (***)

Создает внутри существующего родительского контейнера новый текстовый элемент.
```lua
label1 = UI:Label('Пример текста', 14.0, 100, 50, panel1)
```
---
### _BunifuButton_ Button(text, width, height, location_x, location_y, type, text_size, panel)
Тип | Аргумент | Описание
--- | --- | --- 
string | text | Отображаемый текст
int | width | Ширина
int | height | Высота
int | location_x | Позиция по оси X
int | location_y | Позиция по оси Y
string | type | Подтип кнопки (*)
float | text_size | Размер шрифта текста
Panel | panel | Экземпляр родительского контейнера (***)

Создает внутри существующего родительского контейнера новую кнопку с указанным подтипом.
```lua
button1 = UI:Button('Пример текста', 50, 150, 100, 50, 'thin_2', 14.0, panel1)
```
---
### _void_ AddOnClick(button, func)
Тип | Аргумент | Описание
--- | --- | --- 
BunifuButton | button | Экземпляр кнопки
function | func | Событие при нажатии

Задает событие OnClick для уже существующей кнопки.
```lua
function onClick()
	someMethod()
end
UI:AddOnClick(button1, onClick)
```
---
### _BunifuDropdown_ ComboBox(text, text_size, width, height, location_x, location_y, rounding, array, panel)
Тип | Аргумент | Описание
--- | --- | --- 
string | text | Отображаемый текст
float | text_size | Размер шрифта текста
int | width | Ширина
int | height | Высота
int | location_x | Позиция по оси X
int | location_y | Позиция по оси Y
int | rounding | Закругление углов
table | array | Массив элементов ComboBox'a
Panel | panel | Экземпляр родительского контейнера (***)

Создает внутри существующего родительского контейнера новый ComboBox с указанным массивом элементов.
```lua
cb_items = {"a1", "b2", "c3"}
combobox1 = UI:ComboBox('Пример текста', 14.0, 50, 150, 100, 50, 35, cb_items, panel1)
```
---
### _int_ GetComboBoxSelectedIndex(combobox)
Тип | Аргумент | Описание
--- | --- | --- 
BunifuDropdown | combobox | Экземпляр ComboBox'а

Возвращает номер по порядку текущего выбранного элемента в уже существующем ComboBox'е (начиная с 0).
```lua
selectedIndex = UI:GetComboBoxSelectedIndex(combobox1)
```
---
### _BunifuTextBox_ TextBox(text, text_size, width, height, location_x, location_y, rounding, panel)
Тип | Аргумент | Описание
--- | --- | --- 
string | text | Отображаемый стандартный текст
float | text_size | Размер шрифта текста
int | width | Ширина
int | height | Высота
int | location_x | Позиция по оси X
int | location_y | Позиция по оси Y
int | rounding | Закругление углов
Panel | panel | Экземпляр родительского контейнера (***)

Создает внутри существующего родительского контейнера новый TextBox с указанным стандартным текстом.
```lua
textbox1 = UI:TextBox('Пример текста', 14.0, 50, 150, 100, 50, 35, panel1)
```
---
### _string_ GetTextBoxValue(textbox)
Тип | Аргумент | Описание
--- | --- | --- 
BunifuTextBox | textbox | Экземпляр TextBox'а

Возвращает текущий текст, введенный в уже существующий TextBox.
```lua
textboxText = UI:GetTextBoxValue(textbox1)
```
---
### _BunifuCheckBox_ CheckBox(text, size, location_x, location_y, panel)
Тип | Аргумент | Описание
--- | --- | --- 
string | text | Отображаемый текст
int | size | Размер элемента
int | location_x | Позиция по оси X
int | location_y | Позиция по оси Y
Panel | panel | Экземпляр родительского контейнера (***)

Создает внутри существующего родительского контейнера новый CheckBox.
```lua
checkbox1 = UI:CheckBox('Пример текста', 10, 100, 50, panel1)
```
---
### _bool_ GetCheckBoxChecked(checkBox)
Тип | Аргумент | Описание
--- | --- | --- 
BunifuCheckBox | checkBox | Экземпляр CheckBox'а

Возвращает текущее состояние уже существующего CheckBox'а.
```lua
checkboxChecked = UI:GetCheckBoxChecked(checkbox1)
```
---
### _BunifuPictureBox_ PictureBox(width, height, isCircle, rounding, location_x, location_y, imageLocation, panel)
Тип | Аргумент | Описание
--- | --- | --- 
int | width | Ширина
int | height | Высота
bool | isCircle | Является кругом
int | rounding | Закругление углов
int | location_x | Позиция по оси X
int | location_y | Позиция по оси Y
string | imageLocation | Расположение изображение
Panel | panel | Экземпляр родительского контейнера (***)

Создает внутри существующего родительского контейнера новый PictureBox с заданным изображением.
```lua
picturebox1 = UI:PictureBox(50, 50, true, 45, 100, 50, 'https://mysite.com/images/sample.jpg', panel1)
```
---
### _ListBox_ ListBox(items, text_size, width, height, location_x, location_y, panel)
Тип | Аргумент | Описание
--- | --- | --- 
table | items | Массив элементов ListBox'а
float | text_size | Размер шрифта текста
int | width | Ширина
int | height | Высота
int | location_x | Позиция по оси X
int | location_y | Позиция по оси Y
Panel | panel | Экземпляр родительского контейнера (***)

Создает внутри существующего родительского контейнера новый ListBox с заданным массивом элементов.
```lua
items = {"a1", "a2", "a3"}
listbox1 = UI:ListBox(items, 9.0, 175, 100, 100, 50, panel1)
```
---
### _bool_ GetListBoxSelectedIndex(listBox)
Тип | Аргумент | Описание
--- | --- | --- 
ListBox | listBox | Экземпляр ListBox'а

Возвращает номер по порядку текущего выбранного элемента в уже существующем ListBox'е (начиная с 0).
```lua
selectedIndex = UI:GetListBoxSelectedIndex(checkbox1)
```
---
### _RichTextBox_ RichTextBox(text, text_size, width, height, location_x, location_y, panel)
Тип | Аргумент | Описание
--- | --- | --- 
string | text | Текст
float | text_size | Размер шрифта текста
int | width | Ширина
int | height | Высота
int | location_x | Позиция по оси X
int | location_y | Позиция по оси Y
Panel | panel | Экземпляр родительского контейнера (***)

Создает внутри существующего родительского контейнера новый RichTextBox с заданным текстом.
```lua
richtextbox1 = UI:RichTextBox('Пример текста', 14.0, 175, 100, 100, 50, panel1)
```
---
### _string_ GetRichTextBoxValue(richTextBox)
Тип | Аргумент | Описание
--- | --- | --- 
BunifuRichTextBox | richTextBox | Экземпляр RichTextBox'а

Возвращает текущий текст, введенный в уже существующий RichTextBox.
```lua
richtextboxText = UI:GetRichTextBoxValue(richtextbox1)
```
---
### _Panel_ Panel(width, height, location_x, location_y, rounding)
Тип | Аргумент | Описание
--- | --- | --- 
int | width | Ширина
int | height | Высота
int | location_x | Позиция по оси X
int | location_y | Позиция по оси Y
int | rounding | Закругление углов

Создает внутри существующего родительского контейнера новую Panel.
```lua
picturebox1 = UI:Panel(150, 300, 100, 50, 20)
```
---
### _void_ Alert(object msg, string type)
Тип | Аргумент | Описание
--- | --- | --- 
object | msg | Текст оповещения
string | type | Подтип оповещения (**)

Выводит на экран оповещение с заданным текстом и подтипом.
```lua
UI:Alert('Успешно', 'Success')
```
---
### _void_ Message(object msg, string title)
Тип | Аргумент | Описание
--- | --- | --- 
object | msg | Текст сообщения
string | title | Заголовок окна

Выводит на экран сообщение с заданным текстом и заголовком.
```lua
UI:Message('Тестовое сообщение', 'Заголовок окна')
```
---
(*) - Button требует при вызове аргумент `type`, обозначающий подтип элемента. `type` может принимать одно из следующих значений:
* 'filled_(1-3)'
* 'thin_(1-2)'

(**) - Alert требует при вызове аргумент `type`, обозначающий подтип оповещения. `type` может принимать одно из следующих значений (не учитывая регистр):
* 'Success'
* 'Error'
* 'Info'
* 'Warning'

(***) - В случае передачи аргументу nil value, в качестве родительского контейнера используется уже инициализированная вкладка скрипта.