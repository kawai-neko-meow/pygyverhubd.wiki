# Виртуальная файловая система

Для реализации своей виртуальной файловой системы на устройстве нужно создать класс этой ФС, наследующийся от gyverhubd.Filesystem, переопределить в нем необходимые методы и установить экземпляр этого класса в поле fs вашего устройства:

```python
from gyverhubd import Device, Filesystem

class MyFilesystem(Filesystem):
    # ...

class MyDevice(Device):
    # ...
    fs = MyFilesystem()
```

## Поля и методы класса Filesystem

### Поля

1. `size` - общий размер, байт.
2. `used` - занятое пространство, байт.

### Чтение файлов

1. `get_files_info()` - метод должен вернуть список всех файлов в словаре, где ключ - путь к файлу, а значение - размер этого файла.
2. `get_contents(path)` - возвращает содержимое файла по его пути.

### Изменение файлов

1. `put_contents(path, data)` - заменяет содержимое файла. Если файл не существует - его следует создать.
2. `rename(path, new_path)` - Переименовывает и/или перемещает файл.
3. `delete(path)` - Удаляет файл.
4. `format()` - Очищает файловую систему.

## Пример - простая виртуальная ФС на словаре
```python

class DictFS(Filesystem):
    size = 0x1000000

    def __init__(self):
        self._files = {}
    
    @property
    def size(self):
        return sum((len(data) for data in self._files.values()))

    def get_files_info(self) -> dict[str, int]:
        return {name: len(data) for name, data in self._files.items()}

    def get_contents(self, path: str) -> bytes:
        return self._files[path]

    def put_contents(self, path: str, data: bytes):
        self._files[path] = data

    def rename(self, path: str, new_path: str):
        self._files[new_path] = self._files[path]
        del self._files[path]

    def delete(self, path: str):
        del self._files[path]

    def format(self):
        self._files = {}
```
