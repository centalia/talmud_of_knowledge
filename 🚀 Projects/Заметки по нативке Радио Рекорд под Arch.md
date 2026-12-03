##### 3.12.2026
#### В интерпретаторе
1. `import json`
2. `with open("имя_файла.json", encoding="utf-8") as f:`, 
		Грузим файлик ==🟡`json.load(f)`== и сохраняем результат в переменную ==🟠`data`==

3. `type(data)`
``` 
>>> type(data)
<class 'dict'>
```
3. `data.keys()` ==result== <-- единственный ключ
4. `stations = data["result"]["stations"]`, потом `len(stations)` Вывод ==🔴117== должен быть
5. `stations[0]["title"]` и `stations[0]["stream_320"]`.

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