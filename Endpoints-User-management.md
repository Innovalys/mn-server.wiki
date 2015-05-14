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

## Delete manga from user library by ID
* URI : /user/manga/**{source}**/**{source-id}**/?
* Method : **DELETE**

### Exemple request
**Request :**

URI : ``user/manga/mangafox.me/naruto/``


**Response :**
```json
{ }
```

## Delete manga from user library
* URI : /user/manga/**{source}**/**{source-id}**/?
* Method : **DELETE**
* TODO

## Get manga from user library
* URI : /user/manga/**{source}**/**{source-id}**/?
* Method : **GET**
* TODO

## Get manga from user library by ID
* URI : /user/manga/id/**{id}**/?
* Method : **GET**
* TODO


## Get manga chapter from user library
* URI : /user/manga/**{source}**/**{id-source}**/**{chapter number}**/?
* Method : **GET**

### Exemple request
**Request :**

URI : ``/manga/mangareader.net/naruto/3``

**Response :**
```json
{
    "error": false,
    "code": 200,
    "data": {
        "id": "4",
        "title": "Uchiha Sasuke",
        "page_nb": 0,
        "source_ID": "3",
        "pages": [
            {
                "page_nb": 1,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_084.jpg"
            },
            {
                "page_nb": 2,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_085.jpg"
            },
            {
                "page_nb": 3,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_086.jpg"
            },
            {
                "page_nb": 4,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_087.jpg"
            },
            {
                "page_nb": 5,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_088.jpg"
            },
            {
                "page_nb": 6,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_089.jpg"
            },
            {
                "page_nb": 7,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_090.jpg"
            },
            {
                "page_nb": 8,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_091.jpg"
            },
            {
                "page_nb": 9,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_092.jpg"
            },
            {
                "page_nb": 10,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_093.jpg"
            },
            {
                "page_nb": 11,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_094.jpg"
            },
            {
                "page_nb": 12,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_095.jpg"
            },
            {
                "page_nb": 13,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_096.jpg"
            },
            {
                "page_nb": 14,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_097.jpg"
            },
            {
                "page_nb": 15,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_098.jpg"
            },
            {
                "page_nb": 16,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_099.jpg"
            },
            {
                "page_nb": 17,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_100.jpg"
            },
            {
                "page_nb": 18,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_101.jpg"
            },
            {
                "page_nb": 19,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_102.jpg"
            },
            {
                "page_nb": 20,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_103.jpg"
            },
            {
                "page_nb": 21,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_104.jpg"
            },
            {
                "page_nb": 22,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_105.jpg"
            },
            {
                "page_nb": 23,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_106.jpg"
            },
            {
                "page_nb": 24,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_107.jpg"
            }
        ]
    }
}
```

## Get manga chapter from user library by ID
* URI : /user/manga/id/**{id}**/**{chapter number}**/?
* Method : **GET**

### Exemple request
**Request :**

URI : ``/manga/id/1/3``

**Response :**
```json
{
    "error": false,
    "code": 200,
    "data": {
        "id": "4",
        "title": "Uchiha Sasuke",
        "page_nb": 0,
        "source_ID": "3",
        "pages": [
            {
                "page_nb": 1,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_084.jpg"
            },
            {
                "page_nb": 2,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_085.jpg"
            },
            {
                "page_nb": 3,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_086.jpg"
            },
            {
                "page_nb": 4,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_087.jpg"
            },
            {
                "page_nb": 5,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_088.jpg"
            },
            {
                "page_nb": 6,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_089.jpg"
            },
            {
                "page_nb": 7,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_090.jpg"
            },
            {
                "page_nb": 8,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_091.jpg"
            },
            {
                "page_nb": 9,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_092.jpg"
            },
            {
                "page_nb": 10,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_093.jpg"
            },
            {
                "page_nb": 11,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_094.jpg"
            },
            {
                "page_nb": 12,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_095.jpg"
            },
            {
                "page_nb": 13,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_096.jpg"
            },
            {
                "page_nb": 14,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_097.jpg"
            },
            {
                "page_nb": 15,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_098.jpg"
            },
            {
                "page_nb": 16,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_099.jpg"
            },
            {
                "page_nb": 17,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_100.jpg"
            },
            {
                "page_nb": 18,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_101.jpg"
            },
            {
                "page_nb": 19,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_102.jpg"
            },
            {
                "page_nb": 20,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_103.jpg"
            },
            {
                "page_nb": 21,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_104.jpg"
            },
            {
                "page_nb": 22,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_105.jpg"
            },
            {
                "page_nb": 23,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_106.jpg"
            },
            {
                "page_nb": 24,
                "link": "http://a.mfcdn.net/store/manga/8/01-003.0/compressed/naruto_v01_ch003_107.jpg"
            }
        ]
    }
}
```