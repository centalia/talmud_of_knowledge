3.12.2026

1. `import json`
2. `with open("имя_файла.json", encoding="utf-8") as f:`, 
		Внутрь пихаем ==🟡`json.load(f)`== и сохраняем результат в переменную `data`
3. `type(data)` ==dict==
4. `data.keys()` ==result== <-- единственный ключ
5. `stations = data["result"]["stations"]`, потом `len(stations)` Вывод ==🔴117== должен быть
6. `stations[0]["title"]` и `stations[0]["stream_320"]`.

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