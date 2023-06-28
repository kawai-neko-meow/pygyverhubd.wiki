# GUI

В pygyverhubd есть 4 способа создать графический интерфейс для вашего устройства.

1. ui_builder - билдер, как в esp.
2. Компоненты + Layout - классический gui на компонентах, как в tkinter.
3. Компоненты + LayoutBuilder - то же самое, но "сборка" компонентов происходит автоматически в классе.
4. Полностью кастомный ui.

У каждого способа есть свои достоинства и недостатки, подробнее - ниже.

## ui_builder

+ \+ Один-в-один как в ESP
+ \+ Простой и гибкий
+ \+ Низкое потребление памяти
- \- Обработка событий прямо в лейауте
- \- Получить значение можно только в обработчике его изменения
- \- Динамическое изменение интерфейса сложно реализуемо
- \- Нет обработки отпускания кнопки

В классе вашего устройства нужно добавить метод `ui` с декоратором `gyverhubd.ui_builder`. В этом методе будет происходить сборка интерфейса.

```python
from gyverhubd import Device, ui_builder

class MyDevice(Device):
    @ui_builder
    async def ui(self, ui):
        if ui.button("Click me"):
            print("Button clicked")

        value = ui.input("My value", self._value)
        if value is not None:
            self._value = value
```

## Компоненты + Layout

+ \+ Классика GUI-библиотек
+ \+ Обработку событий можно отделить от размещения
+ \+ Значение каждого компонента можно получить в любой момент
- \- Не очень удобное создание лейаута
- \- Потребление памяти напрямую зависит от количества компонентов

Класс gyverhubd.Layout оборачивает список компонентов и выполняет всю обработку событий.

```python
from gyverhubd import Device, Layout
from gyverhubd.ui.components import Button, Input


btn = Button("Click me", name="btn")
inp = Input("My input", name="inp")
my_layout = Layout([btn, inp])

@btn.clicked
def _(layout):
    print("Button clicked, value is", inp.value)

@inp.changed
def _(layout, value):
    print("Changed to", value)


class MyDevice(Device):
    ui = my_layout
```

Кроме того, можно создать несколько лейаутов и переключать их, например, по нажатию кнопки.

## Компоненты + LayoutBuilder

+ \+ То же самое, что и предыдущее, но удобнее.

LayoutBuilder упрощает создание лейаута. При этом указывать name не обязательно. Также создать лейаут можно прямо внутри класса устройства, тогда он должен называться `ui`.

```python
from gyverhubd import Device, LayoutBuilder
from gyverhubd.ui.components import Button, Input


class MyDevice(Device):
    class ui(LayoutBuilder):
        btn = Button("Click me")
        inp = Input("My input")

        @btn.clicked
        def _(layout):
            print("Button clicked, value is", inp.value)

        @inp.changed
        def _(layout, value):
            print("Changed to", value)
```

## Полностью кастомный ui.

- \- Сложно
- \- Очень сложно

Чтобы установить свои обработчики GUI-команд необходимо создать класс, наследующийся от gyverhubd.DeviceUi, переопределить методы `on_update()` и `(name, value)` и установить экземпляр этого класса в поле `ui` устройства.
