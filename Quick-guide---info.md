# Информация об устройстве

Можно указать любую информацию о вашем устройстве, которая будет отображаться на вкладке info. Вся информация разделена на 4 группы: версии, сеть, память и система.


Чтобы включить поддержку информации о вашем устройстве нужно в классе вашего устройства переопределить поле info объектом DeviceInfo.
Пример:

```python
from gyverhubd import Device, DeviceInfo

# ...

class MyDevice(Device):
    # ...

    info = DeviceInfo()

```

## Методы DeviceInfo

### Установка значений

1. `set(group: str, name: str, value: str)` - Устанавливает значение в группе по названию.
2. `version(name: str, value: str)` - Устанавливает значение в группе Версии
3. `system(name: str, value: str)` - Устанавливает значение в группе Система
4. `network(name: str, value: str)` - Устанавливает значение в группе Сеть
5. `memory(name: str, value: str)` - Устанавливает значение в группе Память
6. `memory(name: str, value: int, total: int = 0)` - Устанавливает значение (в байтах) в группе Память. Если указать общее количество памяти (total), то также будет отображаться значение в процентах.
7. `uptime(value: datetime.timedelta)` - Устанавливает время работы устройства.

### Установка обработчиков

Обработчики позволяют генерировать значения динамически. На каждую группу можно установить несколько обработчиков, все они будут вызываться при каждом запросе информации. Обработчик должен возвращать словарь с полями, которые будут добавлены в соответствующую группу.

1. `set_handler(group: str, fn: callable)` - Устанавливает функцию fn в качестве обработчика для группы.
2. Декоратор `@handler(group: str)` - аналог set_handler в виде декоратора.

## Примеры использования

Чтобы указать статическую информацию (версии компонентов, сведения об аппаратном обеспечении и т.д.) у объекта DeviceInfo можно вызвать соответствующие методы прямо в классе:

```python
class MyDevice(Device):
    info = DeviceInfo()\
        .version("My component", "1.0")  # либо на объекте
    info.system("CPU", "AMD EPYC 9654")  # либо на поле
```

Полустатическую информацию (ip адрес, режим работы сети и т.д.) можно указать аналогично и затем обновлять из любого обработчика события:


```python
class MyDevice(Device):
    info = DeviceInfo()
    info.network("IP", "-")

    async def on_cli(self, command: str):
        if command == "connect":
            # connect
            self.info.network("IP", "192.168.0.123")
        if command == "disconnect":
            # disconnect
            self.info.network("IP", "-")
```


Для передачи динамической информации (время работы, состояние памяти) используются обработчики:

```python
class MyDevice(Device):
    info = DeviceInfo()

    @info.handler('memory')
    def _(self):
        total_ram = 1024 * 1024 * 1024 * 64
        used_ram = random.randrange(total_ram * 1 // 8, total_ram * 7 // 8)
        print(self)
        return {
            'RAM': [used_ram, total_ram]
        }
```