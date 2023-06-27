# Обработчики событий устройства

Кроме общих полей в классе устройства можно переопределить обработчики общих событий устройства. Если обработчик не был переопределен, то соответствующий событию элемент интерфейса будет скрыт клиентом.

## Реагирование на команды консоли

В клиенте есть возможность включить консоль устройства. При отправке команды в эту консоль будет вызвана функция `on_cli()`, которой будет передана команда. 

Например, так можно печатать полученные команды в консоль сервера:

```python
class MyDevice(Device):
    async def on_cli(self, command):
        print(f"Got command {command!r}")
```

Для разбора команды с аргументами удобно будет использовать встроенный модуль shlex.

## Обработка подключения и отключения клиента
Когда пользователь открывает ваше устройство в клиенте вызывается метод `on_focus()`, а когда закрывает - `on_unfocus()`. Обратите внимание, что `on_focus()` может быть вызван несколько раз (при нестабильном соединении), а `on_unfocus()` может быть не вызван вовсе.

```python
class MyDevice(Device):
    async def on_focus(self):
        print("Клиент подключен")

    async def on_unfocus(self):
        print("Клиент отключен")
```

## Перезагрузка устройства

При нажатии кнопки Перезагрузить вызывается метод `reboot()`.

```python
class MyDevice(Device):
    async def reboot(self):
        os.system("reboot")  # На самом деле перезагрузить
```

## Обновление в ручном режиме

Для обработки установки обновления вызывается функция `ota_update()`. Если функция поднимает исключение, то процесс обновления прерывается.

### OTA URL

При обновлении по ссылке будет вызвана функция `ota_update(part, url)`, где part - 'flash' или 'fs', url - ссылка.

### OTA из файла

При обновлении из файла функция `ota_update()` вызывается 2 раза: перед началом получения файла как `ota_update(part, check_only=True)`, и после получения файла как `ota_update(part, data)`, где part - 'flash' или 'fs', data - содержимое файла.

```python
class MyDevice(Device):
    async def ota_update(self, part, url = None, data = None, check_only = False):
        if check_only:
            return
        if url is not None:
            print(f"Install update from {url!r}")
        else:
            print(f"Install update from file, size={len(data)}")
```

### Переопределение поведения поиска устройства
Можно переопределить значение, возвращаемое при поиске. Например, это может пригодиться для изменения значка или названия устройства.

```python
class MyDevice(Device):
    async def on_discover(self):
        data = super().on_discover()
        data['name'] = random.choice(['My device', 'Test device', 'Random name'])
        return data
```