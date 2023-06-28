# Установка

Относительно стабильная версия доступна для установки из pypi:

```sh
# Linux
pip3 install -U pygyverhubd

# Windows
py -3 -m pip install -U pygyverhubd
```

Последняя (git) версия доступна в тестовом репозитории pypi:

```sh
# Linux
pip3 install -i https://test.pypi.org/simple/ -U pygyverhubd

# Windows
py -3 -m pip install -i https://test.pypi.org/simple/ -U pygyverhubd
```

# Минимальный пример

Создайте класс своего устройства, наследующийся от `gyverhubd.Device`. Обязательно определите поля name и id. Все остальные поля опциональны.

```python
from gyverhubd import Device

class MyDevice:
    name = "My device"  # Название, обязательно
    id = "123456"  # ID устройства, обязательно

    # Префикс, в клиенте нужно указать такой же
    prefix = "MyDevices"

    # Значок устройства. Можно не указывать или выбрать из font-awesome
    icon = ""

    # Версия вашей программы. Отображается на вкладке info и используется
    # при автообновлении
    version = "0.0.1"

    # Автор и версия на github для автообновления, формат "GH_USER/REPO@VERSION"
    update_info = ""

    # Вы. Пока не используется.
    author = ""

    # Формат (расширение) файла обновления.
    # Если update_format != "bin", то должно использоваться двойное расширение
    # (например, если update_format == "gz", то файл может называться
    # "update.bin.gz", но не "update.gz").
    update_format = "bin"

    # Включить автообновление. Пока не используется.
    enable_auto_update = False

    # Пин-код для доступа к устройству. Пока не работает.
    pin = 0

    # info, ui и fs расписаны в отдельных гайдах.
```

Запустите сервер для своего устройства. В данный момент доступен только http/websocket сервер (через `WSProtocol`), планируются также MQTT и bluetooth.

```python
from gyverhubd import run_server
from gyverhubd.proto.ws import WSProtocol

# ...

if __name__ == '__main__':
    run_server(MyDevice, protocols=[WSProtocol()])
```

Проверьте работу устройства. Встроенного клиента пока нет, для подключения можно использовать [сайт](http://hub.gyver.ru/), приложение или локальную страницу. Не забудьте указать свой префикс, включить websocket, указать свои ip-адрес и маску сети и нажать Поиск.
