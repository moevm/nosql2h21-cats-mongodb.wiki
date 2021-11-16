post /api/v1/breed
body:
``` json
{
    "name": "Сибирская",
    "origin": "Россия, Сибирь",
    "averageLifespan": 5,
    "length": {
        "from": 20,
        "to": 30
    },
    "weight": {
        "from": 3,
        "to": 15
    },
    "characteristics": {
        "gentleness": 5,
        "immunity": 5,
        "playfulness": 6,
        "molt": 3,
        "care": 8,
        "intelligence": 1,
        "childFriendliness": 10,
        "petFriendliness": 7
    },
    "description": "Очень крутая порода",
    "image": [
        "https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.proplan.ru%2Fcat%2Farticle%2Fsibirskaya-koshka%2F&psig=AOvVaw2LsjAvG9dsdK9mtZ31eQjk&ust=1635078597624000&source=images&cd=vfe&ved=0CAsQjRxqFwoTCPjUu8zE4PMCFQAAAAAdAAAAABAD",
        "https://upload.wikimedia.org/wikipedia/commons/thumb/c/c8/%D0%92%D0%B5%D1%82%D0%B5%D1%80%D0%BE%D0%BA_%D0%A1%D0%B8%D0%B1%D0%B5%D1%80%D0%B8%D1%8F.jpg/1200px-%D0%92%D0%B5%D1%82%D0%B5%D1%80%D0%BE%D0%BA_%D0%A1%D0%B8%D0%B1%D0%B5%D1%80%D0%B8%D1%8F.jpg"
    ]
}
```

get /api/v1/breed - возвращает все породы хранящиеся в бд, подходит и для экспорта из дб

get /api/v1/breed?name=<breed name>&origin=<origin name>&averageLifespanFrom=<int val>&averageLifespanTo<int val> - поиск с фильтрацией 

post /api/v1/breeds - отправить тело(новая бд) в виде массива json объектов