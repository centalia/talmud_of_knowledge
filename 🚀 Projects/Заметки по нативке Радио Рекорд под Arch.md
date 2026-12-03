##### 3.12.2026
#### В интерпретаторе

- `import json`
- `with open("имя_файла.json", encoding="utf-8") as f:`, 
		Грузим файлик ==🟡`json.load(f)`== и сохраняем результат в переменную ==🟠`data`==

- `type(data)`
``` python
>>> type(data)
<class 'dict'>
```

- `data.keys()` 

```python
>>> data.keys()
dict_keys(['result']) # <== Единственный ключ
```

- `stations = data["result"]["stations"]`, потом `len(stations)` 


- `stations[0]["title"]` и `stations[0]["stream_320"]`.

#### Из Клауда
``` python
def load_stations(path):
    with open(path, encoding="utf-8") as f:
        data = ???
    result = []
    for st in ???:
        ...
    return result
```

#### Проверка на наличие ссылок
~~~ python
for st in stations:
     if not stations[0].get("stream_320"):
         print(st["title"], "без ссылки")
~~~