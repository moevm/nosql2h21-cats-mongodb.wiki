# Схема БД
## SQL
![SQL Схема](https://lh3.googleusercontent.com/fife/AAWUweWbPPVZv3d1BM1tCaHOdxBQcQ7HfelN69PlMW2YuTGkZ67w7pY28-swM6AtG0Cxs55BLqxyq-NM4EXFNjnpqEuoEVdc6_edarGAS840BFzDklG7--PivqJkWzrK_iPrJF6ChfM9aJ2a2CFGZfBOjaM0pZ_L1VeY3ctsqMGCoHuGBb2miV_SVFE_JhfbrTWQsKK9CmWcyguN9tsfTT_RK3Of3oquqTXibhdDus9-FiUts0QN0984EM-5l8hPGZH2Mb1CQaECBScKaLDtVGnXqv3tzw4nyiyBZPZ0udtGw5lpY3PogKAhlr5Hzb5JU0AfjzuxuXI-VCd_uoR-HRpfmFjc7kHquGDK35wjM-R1HgnVrnX4PX9U6jINKcJWzzNrms6Z5Y4tAMtukPn7xPE2sw27-Fj9oBGfdFTgvdM1mdxXQRktK3hMptn9fs4wcEMv-G1-7qJiEXo23WdN1klDioo0pZxZboemTZDSsxd1adkYFwUiDrQEFFo04xfJRDdY5JF_IciJcHFQgT4WBt5wepLL8waaaG-oWdo_v2hs6lrkZd9fDO3dgMlWRNSG2b9-5k0AcqFeGJ_lvs60IhyjN0RtNcIqDraW-jAQ9nGNZ4tdjQHJtGGPR3KIHkEeTAo1b3dzHkzw_M8FCJVJGFOsu0_URmjDchs5CZc3w9nbqKr9iKUpiXQjcFRPk0A_HCayhRpF8_dmyNZdXPUgPeaHaDsWbLbYK3CSsc0=w3584-h2082-ft)
## NOSQL
``` json
{
    "_id": "<ObjectId>",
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
    "image": "https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.proplan.ru%2Fcat%2Farticle%2Fsibirskaya-koshka%2F&psig=AOvVaw2LsjAvG9dsdK9mtZ31eQjk&ust=1635078597624000&source=images&cd=vfe&ved=0CAsQjRxqFwoTCPjUu8zE4PMCFQAAAAAdAAAAABAD"
}
```

# Список сущностей
## SQL
1. `Breed` - сущность породы. Включает в себя следующие атрибуты:
   - `id`: bigint - уникальный идентификатор породы
   - `name`: varchar(30) - название породы
   - `origin`: varchar(60) - место происхождения
   - `avg_lifespan`: tinyint - средняя продолжительность жизни
   - `length_from`: tinyint - минимальная длина особей
   - `length_to`: tinyint - максимальная длина особей
   - `weight_from`: tinyint - минимальный вес особей
   - `weight_to`: tinyint - максимальный вес особей
   - `characteristic_id`: bigint - уникальный идентификатор характеристик породы
   - `description`: text - описание породы
   - `image`: text - ссылка на фото с изображением породы
2. `Characteristic` - сущность характеристик породы. Включает в себя следующие атрибуты:
   - `id`: bigint - уникальный идентификатор характеристик
   - `gentleness`: tinyint - ласковость
   - `immunity`: tinyint - иммунитет
   - `playfulness`: tinyint - игривость
   - `molt`: tinyint - объем линьки
   - `care`: tinyint - уход
   - `intelligence`: tinyint - интеллект
   - `childFriendliness`: tinyint - дружелюбность с детьми
   - `petFriendliness`: tinyint - дружелюбность с другими питомцами
## NOSQL (MongoDB)
Каждая порода является отдельным документом. Идентификатор документа - идентификатор породы `_id`.\
Документ имеет следующие свойства:
   - `name`
   - `origin`
   - `averageLifespan`
   - `description`
   - `image`
   - `length` - объект со свойствами `from`, `to`
   - `weight` - объект со свойствами `from`, `to`
   - `characteristics` - объект со свойствами `gentleness`, `immunity`, `playfulness`, `molt`, `care`, `intelligence`, `childFriendliness`, `petFriendliness`
# Оценка объема информации
## MongoDB, чистый объем
   - `name` - 30b
   - `origin` - 60b
   - `lifespan` - 4b
   - `length` - 8b (`from` - 4b, `to` - 4b)
   - `weight` - 8b (`from` - 4b, `to` - 4b)	
   - `characteristics` - 32b (8 * 4b)
   - `description` - 1000b
   - `image` - 255b

Чистый объем равен `N * (30b + 60b + ... + 255b)`, то есть `1397N` байт, где `N` - количество пород.
## MongoDB, фактический объем
   - `_id` - 15b
   - `name` - 34b
   - `origin` - 66b
   - `lifespan` - 12b
   - `length` - 20b (`from` - 8b, `to` - 6b)
   - `weight` - 20b (`from` - 8b, `to` - 6b)	
   - `characteristics` - 160b (`gentleness` - 14b, `immunity` - 12b, `playfulness` - 15b, `molt` - 8b, `care` - 8b, `intelligence` - 15b, `childFriendliness` - 21b, `petFriendliness` - 19b)
   - `description` - 1011b
   - `image` - 260b

Фактический объем равен `N * (15b + 34b + ... + 260b)`, то есть `1598N` байт, где `N` - количество пород.
## MongoDB, избыточность
Избыточность модели данных равна `1598N / 1397N`.
## SQL, чистый объем
Breed:
   - `name` - 30b
   - `origin` - 60b
   - `avg_lifespan` - 1b
   - `length_from` - 1b
   - `length_to` - 1b
   - `weight_from` - 1b
   - `weight_to` - 1b
   - `description` - 1000b
   - `image` - 255b

Characteristic:
   - `gentleness` - 1b
   - `immunity` - 1b
   - `playfulness` - 1b
   - `molt` - 1b
   - `care` - 1b
   - `intelligence` - 1b
   - `childFriendliness` - 1b
   - `petFriendliness` - 1b

Чистый объем равен `N * (size(Breed) + size(Characteristic))`, то есть `1357N` байт, где `N` - количество пород.
## SQL, фактический объем
Breed:
   - `id` - 8b
   - `name` - 30b
   - `origin` - 60b
   - `avg_lifespan` - 1b
   - `length_from` - 1b
   - `length_to` - 1b
   - `weight_from` - 1b
   - `weight_to` - 1b
   - `characteristic_id` - 8b
   - `description` - 1000b
   - `image` - 255b

Characteristic:
   - `id` - 8b
   - `gentleness` - 1b
   - `immunity` - 1b
   - `playfulness` - 1b
   - `molt` - 1b
   - `care` - 1b
   - `intelligence` - 1b
   - `childFriendliness` - 1b
   - `petFriendliness` - 1b

Фактический объем равен `N * (size(Breed) + size(Characteristic))`, то есть `1381N` байт, где `N` - количество пород.
## SQL, избыточность
Избыточность модели данных равна `1381N / 1357N`.
## Запрос на поиск породы по id
Для MongoDB - `O(B)`.\
Для SQL - `O(B * C)`, где `B` - таблица пород, `C` - таблица характеристик.
# Запросы
## Добавление породы
### MongoDB
``` json
breed = {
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
        "image": "https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.proplan.ru%2Fcat%2Farticle%2Fsibirskaya-koshka%2F&psig=AOvVaw2LsjAvG9dsdK9mtZ31eQjk&ust=1635078597624000&source=images&cd=vfe&ved=0CAsQjRxqFwoTCPjUu8zE4PMCFQAAAAAdAAAAABAD"
    }

db.breeds.insertOne(breed)
```

### SQL
``` sql
INSERT INTO characteristic(gentleness, immunity, playfulness, molt, care, intelligence, childFriendliness, petFriendliness)
VALUES (1, 2, 3, 4, 5, 6, 7, 8);

INSERT INTO breed(name, origin, avgLifespan, length_from, length_to, weight_from, weight_to, characteristic_id, description, image)
VALUES("Сибирская", "Россия, Сибирь", 5, 5, 10, 10, 20, 2, "Очень крутая порода", "https://www.google.com/");
```

## Получение всех пород
### MongoDB
``` js
db.breeds.find()
```
### SQL
``` sql
SELECT * FROM 
breed INNER JOIN characteristic
ON breed.characteristic_id = characteristic.id
```

## Поиск по id
### MongoDB
``` js
db.breeds.find({_id: ObjectId("6176bc9dcf931294d4ee22af")})
```

### SQL
``` sql
SELECT * FROM 
breed INNER JOIN characteristic
ON breed.characteristic_id = characteristic.id
WHERE breed.id = 2
```

## Поиск по фильтру
### MongoDB
``` js
db.breeds.find({
     "averageLifespan": {"$gte": 3, "$lte": 7},
     "length.from": 10,
     "length.to": 20,
     "weight.from": 10,
     "weight.to": 20,
     "characteristics.gentleness": {"$gte": 3, "$lte": 7},
     // ...
})
```
### SQL

``` sql
SELECT * FROM 
breed INNER JOIN characteristic
ON breed.characteristic_id = characteristic.id
WHERE characteristic.avgLifespan > 3 AND 
    characteristic.avgLifespan < 7 AND 
    characteristic.length_from > 10 AND 
    characteristic.length_to < 30
```

# Сравнение MongoDB и SQL
SQL требует меньше памяти: `1381N` против `1598N` у MongoDB. Написание SQL запросов занимает больше времени. Время доступа к данным является преимуществом MongoDB, потому что в SQL данные хранятся в 2 таблицах, а в MongoDB 1 коллекция (вложенные документы, данные не в нормальной форме).