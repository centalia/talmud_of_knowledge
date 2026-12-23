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

```python
>>> stations = data["result"]["stations"]
>>> len(stations)
117 # <== Именно столько радиостанций должно быть
```

- Срез из 3 радиостанций. Вывод `stations[0]["title"]` и `stations[0]["stream_320"]`.

```python
>>> for st in stations[:3]:
...     print(st["title"], st["stream_320"])
...     
Record https://radiorecord.hostingradio.ru/rr_main96.aacp
Russian Mix https://radiorecord.hostingradio.ru/rus96.aacp
Хиты всех времен https://radiorecord.hostingradio.ru/alltimers96.aacp
```

- Проверка данных

``` python
>>> for st in stations:
...     if not stations[0].get("stream_320"):
...         print(st["title"], "без ссылки")
>>> # Цикл показал что все радиостанции с ссылками
```

- Убеждаемся что умеет находить
``` python
>>> for st in stations:
...     if not stations[0].get("нет такого"):
...         print(st["title"], st["stream_320"])
...

```
> [!example]- Развернуть вывод (117 станций)
> ```python
> Record https://radiorecord.hostingradio.ru/rr_main96.aacp
> Russian Mix https://radiorecord.hostingradio.ru/rus96.aacp
> Хиты всех времен https://radiorecord.hostingradio.ru/alltimers96.aacp
> Christmas Chill https://radiorecord.hostingradio.ru/christmaschill96.aacp
> Супердискотека 90-х https://radiorecord.hostingradio.ru/sd9096.aacp
> Christmas https://radiorecord.hostingradio.ru/christmas96.aacp
> Русская Зима https://radiorecord.hostingradio.ru/ruszima96.aacp
> Russian Hits https://radiorecord.hostingradio.ru/russianhits96.aacp
> Колбасный Цех https://radiorecord.hostingradio.ru/pump96.aacp
> Festivals https://radiorecord.hostingradio.ru/livedjsets96.aacp
> Deep https://radiorecord.hostingradio.ru/deep96.aacp
> Chill-Out https://radiorecord.hostingradio.ru/chil96.aacp
> Сказки MC V https://radiorecord.hostingradio.ru/skazki96.aacp
> На шашлыки! https://radiorecord.hostingradio.ru/nashashlyki96.aacp
> Megamix https://radiorecord.hostingradio.ru/mix96.aacp
> Rock https://radiorecord.hostingradio.ru/rock96.aacp
> Remix https://radiorecord.hostingradio.ru/rmx96.aacp
> Гоп FM https://radiorecord.hostingradio.ru/gop96.aacp
> Big Hits https://radiorecord.hostingradio.ru/bighits96.aacp
> Chill House https://radiorecord.hostingradio.ru/chillhouse96.aacp
> Рекорд 00-х https://radiorecord.hostingradio.ru/200096.aacp
> Melodic Techno https://radiorecord.hostingradio.ru/melodic96.aacp
> Record 80-х https://radiorecord.hostingradio.ru/198096.aacp
> Нафталин FM https://radiorecord.hostingradio.ru/naft96.aacp
> Маятник Фуко https://radiorecord.hostingradio.ru/mf96.aacp
> Summer Dance https://radiorecord.hostingradio.ru/summerparty96.aacp
> Trancemission https://radiorecord.hostingradio.ru/tm96.aacp
> Russian Gold https://radiorecord.hostingradio.ru/russiangold96.aacp
> Beach Party https://radiorecord.hostingradio.ru/beach96.aacp
> Pirate Station https://radiorecord.hostingradio.ru/ps96.aacp
> Mashup https://radiorecord.hostingradio.ru/mashup96.aacp
> Innocence https://radiorecord.hostingradio.ru/ibiza96.aacp
> Медляк FM https://radiorecord.hostingradio.ru/mdl96.aacp
> Party 24/7 https://radiorecord.hostingradio.ru/party96.aacp
> Phonk https://radiorecord.hostingradio.ru/phonk96.aacp
> Record Gold https://radiorecord.hostingradio.ru/gold96.aacp
> Руки Вверх! https://radiorecord.hostingradio.ru/rv96.aacp
> На Хайпе https://radiorecord.hostingradio.ru/hype96.aacp
> Rap Hits https://radiorecord.hostingradio.ru/rap96.aacp
> Rap Classics https://radiorecord.hostingradio.ru/rapclassics96.aacp
> Trance Classics https://radiorecord.hostingradio.ru/trancehits96.aacp
> D'n'B Classics https://radiorecord.hostingradio.ru/drumhits96.aacp
> Armin van Buuren https://radiorecord.hostingradio.ru/armin96.aacp
> Summer Lounge https://radiorecord.hostingradio.ru/summerlounge96.aacp
> Organic https://radiorecord.hostingradio.ru/organic96.aacp
> Ultra Music Festival https://radiorecord.hostingradio.ru/ultra96.aacp
> VIP House https://radiorecord.hostingradio.ru/vip96.aacp
> Breaks https://radiorecord.hostingradio.ru/brks96.aacp
> Liquid Funk https://radiorecord.hostingradio.ru/liquidfunk96.aacp
> Workout https://radiorecord.hostingradio.ru/workout96.aacp
> EDM https://radiorecord.hostingradio.ru/club96.aacp
> Bass House https://radiorecord.hostingradio.ru/jackin96.aacp
> GOA/PSY https://radiorecord.hostingradio.ru/goa96.aacp
> 10's Dance https://radiorecord.hostingradio.ru/201096.aacp
> Trancehouse https://radiorecord.hostingradio.ru/trancehouse96.aacp
> Black Rap https://radiorecord.hostingradio.ru/yo96.aacp
> Techno https://radiorecord.hostingradio.ru/techno96.aacp
> Tropical https://radiorecord.hostingradio.ru/trop96.aacp
> Lo-Fi https://radiorecord.hostingradio.ru/lofi96.aacp
> Tech House https://radiorecord.hostingradio.ru/techouse96.aacp
> Trap https://radiorecord.hostingradio.ru/trap96.aacp
> Technopop https://radiorecord.hostingradio.ru/technopop96.aacp
> 70's Dance https://radiorecord.hostingradio.ru/197096.aacp
> Dream Dance https://radiorecord.hostingradio.ru/dream96.aacp
> Neurofunk https://radiorecord.hostingradio.ru/neurofunk96.aacp
> Ambient https://radiorecord.hostingradio.ru/ambient96.aacp
> Record Classix https://radiorecord.hostingradio.ru/classix96.aacp
> Record Club Show https://radiorecord.hostingradio.ru/clubshow96.aacp
> Eurodance https://radiorecord.hostingradio.ru/eurodance96.aacp
> Lo-Fi House https://radiorecord.hostingradio.ru/lofihouse96.aacp
> House Hits https://radiorecord.hostingradio.ru/househits96.aacp
> Uplifting https://radiorecord.hostingradio.ru/uplift96.aacp
> Feel https://radiorecord.hostingradio.ru/feel96.aacp
> Tiesto https://radiorecord.hostingradio.ru/tiesto96.aacp
> A State of Trance https://radiorecord.hostingradio.ru/asot96.aacp
> Веснушка FM https://radiorecord.hostingradio.ru/deti96.aacp
> Симфония FM https://radiorecord.hostingradio.ru/symph96.aacp
> Minimal/Tech https://radiorecord.hostingradio.ru/mini96.aacp
> TOP 100 EDM https://radiorecord.hostingradio.ru/top100edm96.aacp
> Dream Pop https://radiorecord.hostingradio.ru/dreampop96.aacp
> House Classics https://radiorecord.hostingradio.ru/houseclss96.aacp
> David Guetta https://radiorecord.hostingradio.ru/guetta96.aacp
> DJ Цветкоff https://radiorecord.hostingradio.ru/tsvetkov96.aacp
> Disco/Funk https://radiorecord.hostingradio.ru/discofunk96.aacp
> Hard Bass https://radiorecord.hostingradio.ru/hbass96.aacp
> Afro House https://radiorecord.hostingradio.ru/afro96.aacp
> Rave FM https://radiorecord.hostingradio.ru/rave96.aacp
> Nu Dance https://radiorecord.hostingradio.ru/nudance96.aacp
> 60's Dance https://radiorecord.hostingradio.ru/cadillac96.aacp
> Lady Waks https://radiorecord.hostingradio.ru/ladywaks96.aacp
> Dancecore https://radiorecord.hostingradio.ru/dc96.aacp
> Future House https://radiorecord.hostingradio.ru/fut96.aacp
> Darkside https://radiorecord.hostingradio.ru/darkside96.aacp
> Future Rave https://radiorecord.hostingradio.ru/futurerave96.aacp
> Reggae https://radiorecord.hostingradio.ru/reggae96.aacp
> Electro https://radiorecord.hostingradio.ru/elect96.aacp
> Hardstyle https://radiorecord.hostingradio.ru/teo96.aacp
> Dubstep https://radiorecord.hostingradio.ru/dub96.aacp
> Progressive https://radiorecord.hostingradio.ru/progr96.aacp
> Nejtrino & Baur https://radiorecord.hostingradio.ru/nejtrinobaur96.aacp
> Synthwave https://radiorecord.hostingradio.ru/synth96.aacp
> Latina Dance https://radiorecord.hostingradio.ru/latina96.aacp
> DJ Gvozd https://radiorecord.hostingradio.ru/djgvozd96.aacp
> EDM Classics https://radiorecord.hostingradio.ru/edmhits96.aacp
> Tecktonik https://radiorecord.hostingradio.ru/tecktonik96.aacp
> Jungle https://radiorecord.hostingradio.ru/jungle96.aacp
> Hypnotic https://radiorecord.hostingradio.ru/hypno96.aacp
> UK Garage https://radiorecord.hostingradio.ru/ukgarage96.aacp
> Гастарбайтер FM https://radiorecord.hostingradio.ru/gast96.aacp
> Midtempo https://radiorecord.hostingradio.ru/mt96.aacp
> Future Bass https://radiorecord.hostingradio.ru/fbass96.aacp
> Martin Garrix https://radiorecord.hostingradio.ru/martingarrix96.aacp
> Oliver Heldens https://radiorecord.hostingradio.ru/oliverheldens96.aacp
> Moombahton https://radiorecord.hostingradio.ru/mmbt96.aacp
> 2-step https://radiorecord.hostingradio.ru/2step96.aacp
> Complextro https://radiorecord.hostingradio.ru/complextro96.aacp
> Groove/Tribal https://radiorecord.hostingradio.ru/groovetribal96.aacp
#### Из Клауда
``` python
def load_stations(path):
    with open(path, encoding="utf_8") as f:
        data = json.load(f)
    stations = data["result"]["stations"]
    result = []
    for st in stations:
        if not st.get("stream_320"):
            continue
        result.append(Station(st["title"], st["stream_320"]))
    return result
```

#### Проверка на наличие ссылок
~~~ python
for st in stations:
     if not stations[0].get("stream_320"):
         print(st["title"], "без ссылки")
~~~

##### 8.12.2026

#### Тестирую функцию  
``` python
>>> from stations import load_stations # Импортируем функцию
>>> lst = load_stations("api.json") # Подгружаем json с сайта радио Рекорд
>>> len(lst) # Спрашиваем размер массива. Должно быть 117 
117 # Верно
>>> lst[0].name # Спрашиваем имя первого элемента массива
'Record' # Верно. В файле первым по счету идет |0|{ id: 15016, prefix: "record", title: "Record", … }|
>>> lst[0].url # Спрашиваем ссылку первого элемента массива
'https://radiorecord.hostingradio.ru/rr_main96.aacp' # Верно
```
#### Подключаем к CLI
- Убрал из `cli.py` захардкоженый список станций
- Временно сделал одноименную переменную, куда подключил парсер

- Шаги из Клауда
1. Запусти `python cli.py`.
2. Набери `list`. Сколько строк?
3. Набери `play 2`. Какая станция заиграла? (По списку из `list` это должен быть Russian Mix.)
4. Набери `play 6`. Что напечатается?
5. Набери `play 117`.

``` python
python cli.py
>list
> # Показал 117 строк
> play 2 # Заиграла Tiesto из захардкоженного списка, должна была Russian Mix. 
```

- Сделал костыль в `stations.py`. Убрал захардкоженый список и вместо него, подключил парсер

``` python
python cli.py
>play 2
Now Playing: Russian Mix
>play 56
Now Playing: Black Rap
>play 117
Now Playing: Groove/Tribal
```

- `get_by_index` мигрировал в метод `Radio.get_station`. Убрал костыли. Парсер готов.

##### 23.12.26

На сайте Radio Record кнопка воспроизведения имеет свой стиль и анимацию (вероятно, спрайтовую — через jQuery `animateSprite`). Нужно повторить это в `RadioGUI`: форма, цвета, градиент, тень — через QSS, анимация — через PySide6-механизмы.

## 🔍Нужно выяснить:

#### Как именно анимируется кнопка на сайте?
  - спрайтовая ли анимация?  — наиболее вероятно;
  - используется ли CSS-переходы? 
  - SVG-анимация.
  
#### Где взять спрайт-лист или иконки?
  - исходники сайта 
  - репозиторий `Rimfoer/Radio-Record-Player-ver.-1.104s` (папка `img`);
  - репозиторий `goderfly/radio-record-windows-app` (папка `assets`, темы).
#### Точные цвета и форма кнопки 

## 🎨 Стиль QSS

- #### Форма: круглая `border-radius: 50%`

Судя по DevTools, нашел стили кнопки

``` css
@layer features {
  @media (min-width: 1024px) {
    .player-play-button-module__6tkAma__button {
      background: #fc581f4d;
      border: none;
      border-radius: 50%; /* <-- кнопка круглая */ 
      justify-content: center;
      align-items: center;
      display: flex;
      position: relative;
      outline: none !important;
      width: 64px !important;
      height: 64px !important;
    }
  }
}
```

- #### Цвета: фирменный градиент Радио Рекорд 

Так же нашел градиент 

``` css
--brand-orange-yellow: linear-gradient(100deg, #ff4e10 42.63%, #e8a700 100%);
```

==🔴Вместо `linear-gradient` надо использовать `qlineargradient`==

Подложка под градиентом

``` css
background: #fc581f4d;
```

- Тень: если есть на сайте — `QGraphicsDropShadowEffect` или `border`-трюк.
- Состояния: `:hover`, `:pressed` — как на сайте.
- Иконка: play → pause/stop, если анимация переключает состояние.

## 🎬 Анимация (варианты по типу)

### Если спрайтовая (наиболее вероятно)

- `QLabel` или `QPushButton` с фиксированным размером (равным кадру).
- Загрузить спрайт в `QPixmap`.
- `QTimer` с интервалом кадра (например, 100 мс).
- В слоте таймера: `pixmap.copy(x, y, w, h)` — вырезать следующий кадр.
- По нажатию: запуск/остановка таймера + переключение состояния.

### Если CSS-переходы

- `QPropertyAnimation` на `opacity`, `iconSize`, `geometry`.
- Пример: hover → плавно увеличить `iconSize` с 32 до 36 за 200 мс.

### Если сложная (вращение, пульсация)

- Комбинация `QPropertyAnimation` + `QGraphicsEffect`.
- Или `paintEvent` вручную (вращающийся диск, пульсация).

## 📦 Где взять ресурсы

- `Rimfoer/Radio-Record-Player-ver.-1.104s` — папка `img`.
- `goderfly/radio-record-windows-app` — папка `assets`, темы (`theme.ts` или CSS).
- DevTools на сайте: `Network` → фильтр `Img` → сохранить спрайт/иконки.

## ⚠️ Грабли

- QSS: `border-radius` работает только с `border` (уже проходили на кнопке).
- QSS: `padding` — только одним значением, не двумя.
- QSS: градиенты — только `qlineargradient`, не CSS `linear-gradient`.
- Спрайт может быть в нескольких файлах или в одном большом — проверить.
- Если спрайт-лист большой — `QTimer` + `copy()` может подтормаживать; альтернатива — `QMovie` (если GIF) или предзагрузка кадров в список `QPixmap`.

## ✅ Критерий готовности

- Кнопка выглядит как на сайте (форма, цвет, тень).
- Анимация работает при наведении/нажатии.
- Состояния play/stop переключаются визуально.
- Не ломает существующую логику `on_toggle` / `station_on` / `station_off`.

## 🔗 Ссылки

- `Rimfoer/Radio-Record-Player-ver.-1.104s` — пример плеера с ресурсами.
- `goderfly/radio-record-windows-app` — темы и палитра сайта.
- Документация Qt: `QPropertyAnimation`, `QTimer`, `QPixmap.copy`, `QGraphicsDropShadowEffect`.