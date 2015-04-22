## Add manga to user
* URI : /user/manga/**{source}**/**{id-source}**/?
* Method : **PUT**

### Exemple request
**Request :**

URI : ``user/manga/mangafox.me/naruto/``

**Response :**
```json
{
    "error": false,
    "code": 200,
    "data": {
        "id": "36",
        "title": "Naruto",
        "chapter_nb": 700,
        "source_API": "MangaScrapper",
        "source_URL": "mangareader.net",
        "source_ID": "naruto",
        "update_date": "2015-04-22 18:29:43",
        "release_date": "1998-11-30 18:29:43",
        "completed": false,
        "description": "Before Naruto's birth, a great demon fox had attacked the Hidden Leaf Village. A man known as the 4th Hokage sealed the demon inside the newly born Naruto, causing him to unknowingly grow up detested by his fellow villagers. Despite his lack of talent in many areas of ninjutsu, Naruto strives for only one goal: to gain the title of Hokage, the strongest ninja in his village. Desiring the respect he never received, Naruto works towards his dream with fellow friends Sasuke and Sakura and mentor Kakashi as they go through many trials and battles that come with being a ninja.",
        "cover": "http://s3.mangareader.net/cover/naruto/naruto-l0.jpg",
        "authors": [
            "kishimoto-masashi"
        ],
        "genres": [
            "action",
            "drama",
            "fantasy",
            "martial-arts",
            "shounen",
            "super-power",
            "supernatural"
        ]
    }
}
```
## Add manga to user by ID
* URI : /user/manga/id/**{id}**/?
* Method : **PUT**

### Exemple request
**Request :**

URI : ``user/manga/id/1/``

**Response :**
```json
{
    "error": false,
    "code": 200,
    "data": {
        "id": "36",
        "title": "Naruto",
        "chapter_nb": 700,
        "source_API": "MangaScrapper",
        "source_URL": "mangareader.net",
        "source_ID": "naruto",
        "update_date": "2015-04-22 18:29:43",
        "release_date": "1998-11-30 18:29:43",
        "completed": false,
        "description": "Before Naruto's birth, a great demon fox had attacked the Hidden Leaf Village. A man known as the 4th Hokage sealed the demon inside the newly born Naruto, causing him to unknowingly grow up detested by his fellow villagers. Despite his lack of talent in many areas of ninjutsu, Naruto strives for only one goal: to gain the title of Hokage, the strongest ninja in his village. Desiring the respect he never received, Naruto works towards his dream with fellow friends Sasuke and Sakura and mentor Kakashi as they go through many trials and battles that come with being a ninja.",
        "cover": "http://s3.mangareader.net/cover/naruto/naruto-l0.jpg",
        "authors": [
            "kishimoto-masashi"
        ],
        "genres": [
            "action",
            "drama",
            "fantasy",
            "martial-arts",
            "shounen",
            "super-power",
            "supernatural"
        ]
    }
}
```

## Get manga from user library
* URI : /user/manga/**{source}**/**{source-id}**/?
* Method : **GET**
* TODO

## Get manga from user library by ID
* URI : /user/manga/id/**{id}**/?
* Method : **GET**
* TODO