# GUI

С патча [3afa9f](https://github.com/neko-neko-nyan/pygyverhubd/tree/3afa9f81b7e0541bd810c177c2b2a26b1ad037e0) остался только один способ создания интерфейса приложения. В данный момент работают почти все компоненты, включая вкладки и режим виджетов.

```python
from gyverhubd import Device, Layout

class MyDevice(Device):
    @Layout
    def ui(self, ui: Layout):
        ...  # Код интерфейса
```

## Примеры создания компонентов

Кнопка
```python
btn = ui.Button("Click me")
@btn.clicked
def _(lay):
    btn.label = "Button clicked"
```


Поле для ввода
```python
btn = ui.Input("value", value=self.my_value)
@btn.changed
def _(lay, value):
    self.my_value = value
```



Вкладки
```python
tabs = ui.Tabs(items=())
with tabs.tab("Tab 1"):
   ...
with tabs.tab("Tab 2"):
   ...
```



Виджеты
```python
with ui.rows():
    ...  # Все в одну строку
with ui.rows(cols=2):
    ...  # В 2 столбца
with ui.rows(width=60):
    ...  # Ширина - 60%
```

