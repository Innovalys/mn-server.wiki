## Search manga using API
* URI : /manga/search/**{source}**/**{search}**/?
* Method : **GET**

### Exemple request
**Request :**

Note : It is possible to search on all the API using the keywork "all" instead of the source name.

URI : ``manga/search/mangafox.me/naruto/``

**Response :**
```json
{
    "error": false,
    "code": 200,
    "data": [
        {
            "sourceID": "mangafox.me",
            "mangaID": "naruto",
            "mangaName": "Naruto",
            "genres": [
                "action",
                "adventure",
                "comedy",
                "drama",
                "fantasy",
                "martial-arts",
                "shounen"
            ],
            "mangaImg": ""
        },
        {
            "sourceID": "mangafox.me",
            "mangaID": "naruto-dj---the-last---naruto-the-movie",
            "mangaName": "Naruto dj - The Last - Naruto the Movie",
            "genres": [
                "comedy",
                "doujinshi",
                "romance"
            ],
            "mangaImg": ""
        },
        {
            "sourceID": "mangafox.me",
            "mangaID": "naruto-gaiden--the-seventh-hokage",
            "mangaName": "Naruto Gaiden: The Seventh Hokage",
            "genres": [
                "action",
                "adventure",
                "comedy",
                "drama",
                "fantasy",
                "shounen"
            ],
            "mangaImg": ""
        },
        {
            "sourceID": "mangafox.me",
            "mangaID": "naruto-gaiden--the-seventh-hokage-manga",
            "mangaName": "Naruto Gaiden: The Seventh Hokage Manga",
            "genres": [],
            "mangaImg": ""
        },
        {
            "sourceID": "mangafox.me",
            "mangaID": "road-to-naruto-the-movie",
            "mangaName": "Road to Naruto The Movie",
            "genres": [
                "action",
                "adventure",
                "comedy",
                "fantasy",
                "one-shot",
                "shounen"
            ],
            "mangaImg": ""
        }
    ]
}
```

## Get a manga from an API
* URI : /manga/**{source}**/**{source-id}**/?
* Method : **GET**

### Exemple request
**Request :**

URI : ``manga/mangafox.me/naruto/``

**Response :**
```json
{
    "error": false,
    "code": 200,
    "data": {
        "id": "1",
        "title": "Naruto",
        "chapter_nb": "746",
        "source_API": "MangaScrapper",
        "source_URL": "mangafox.me",
        "source_ID": "naruto",
        "update_date": "2015-04-22 18:49:33",
        "release_date": "1998-11-30 18:49:33",
        "completed": "1",
        "description": "Twelve years ago, the powerful Nine-Tailed Demon Fox attacked the ninja village of Konohagakure the village hidden in the leaves.\n\r\nThe demon was defeated and sealed into the infant Naruto Uzumaki, by the Fourth Hokage who sacrificed his life to protect the village. <br>\r\nNow, Naruto is the number one most Unpredictable knuckleheaded ninja who's determined to become the next Hokage and be acknowledged by everyone who ever doubted him! From cool fights showing what it really means to be a ninja to fights for things they believe in to hairbrained fun and jokes naruto's adventures have got it all! <br>\r\nWith the will to never give up and a great left hook along with his ninja way: to never go back on his word, will Naruto the former outcast achieve his dream?",
        "cover": "http://a.mfcdn.net/store/manga/8/cover.jpg?1427097692",
        "authors": [
            "kishimoto-masashi"
        ],
        "genres": [
            "action",
            "adventure",
            "comedy",
            "drama",
            "fantasy",
            "martial-arts",
            "shounen"
        ]
    }
}
```

## Get a manga from an API by the local id
* URI : /manga/id/**{id}**/?
* Method : **GET**

### Exemple request
**Request :**

URI : ``manga/id/1/``

**Response :**
```json
{
    "error": false,
    "code": 200,
    "data": {
        "id": "1",
        "title": "Naruto",
        "chapter_nb": "746",
        "source_API": "MangaScrapper",
        "source_URL": "mangafox.me",
        "source_ID": "naruto",
        "update_date": "2015-04-22 18:49:33",
        "release_date": "1998-11-30 18:49:33",
        "completed": "1",
        "description": "Twelve years ago, the powerful Nine-Tailed Demon Fox attacked the ninja village of Konohagakure the village hidden in the leaves.\n\r\nThe demon was defeated and sealed into the infant Naruto Uzumaki, by the Fourth Hokage who sacrificed his life to protect the village. <br>\r\nNow, Naruto is the number one most Unpredictable knuckleheaded ninja who's determined to become the next Hokage and be acknowledged by everyone who ever doubted him! From cool fights showing what it really means to be a ninja to fights for things they believe in to hairbrained fun and jokes naruto's adventures have got it all! <br>\r\nWith the will to never give up and a great left hook along with his ninja way: to never go back on his word, will Naruto the former outcast achieve his dream?",
        "cover": "http://a.mfcdn.net/store/manga/8/cover.jpg?1427097692",
        "authors": [
            "kishimoto-masashi"
        ],
        "genres": [
            "action",
            "adventure",
            "comedy",
            "drama",
            "fantasy",
            "martial-arts",
            "shounen"
        ]
    }
}
```

## Get a manga's chapter from the API
* URI : /manga/**{source}**/**{source-id}**/**{chapitre-nb}**/?
* Method : **GET**

### Exemple request
**Request :**

URI : ``manga/mangafox.me/naruto/58/``

**Response :**
```json
{
    "error": false,
    "code": 200,
    "data": {
        "id": "59",
        "title": "Witnesses...!!",
        "page_nb": 19,
        "source_ID": "58",
        "pages": [
            {
                "page_nb": 1,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_00.jpg"
            },
            {
                "page_nb": 2,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_01.jpg"
            },
            {
                "page_nb": 3,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_02.jpg"
            },
            {
                "page_nb": 4,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_03.jpg"
            },
            {
                "page_nb": 5,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_04.jpg"
            },
            {
                "page_nb": 6,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_05.jpg"
            },
            {
                "page_nb": 7,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_06.jpg"
            },
            {
                "page_nb": 8,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_07.jpg"
            },
            {
                "page_nb": 9,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_08.jpg"
            },
            {
                "page_nb": 10,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_09.jpg"
            },
            {
                "page_nb": 11,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_10.jpg"
            },
            {
                "page_nb": 12,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_11.jpg"
            },
            {
                "page_nb": 13,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_12.jpg"
            },
            {
                "page_nb": 14,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_13.jpg"
            },
            {
                "page_nb": 15,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_14.jpg"
            },
            {
                "page_nb": 16,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_15.jpg"
            },
            {
                "page_nb": 17,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_16.jpg"
            },
            {
                "page_nb": 18,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_17.jpg"
            },
            {
                "page_nb": 19,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_18.jpg"
            }
        ]
    }
}
```


## Get a manga's chapter from the API by the local id
* URI : /manga/id/**{id}**/**{chapitre-nb}**/?
* Method : **GET**

### Exemple request
**Request :**

URI : ``manga/id/1/58/``

**Response :**
```json
{
    "error": false,
    "code": 200,
    "data": {
        "id": "59",
        "title": "Witnesses...!!",
        "page_nb": 19,
        "source_ID": "58",
        "pages": [
            {
                "page_nb": 1,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_00.jpg"
            },
            {
                "page_nb": 2,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_01.jpg"
            },
            {
                "page_nb": 3,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_02.jpg"
            },
            {
                "page_nb": 4,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_03.jpg"
            },
            {
                "page_nb": 5,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_04.jpg"
            },
            {
                "page_nb": 6,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_05.jpg"
            },
            {
                "page_nb": 7,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_06.jpg"
            },
            {
                "page_nb": 8,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_07.jpg"
            },
            {
                "page_nb": 9,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_08.jpg"
            },
            {
                "page_nb": 10,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_09.jpg"
            },
            {
                "page_nb": 11,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_10.jpg"
            },
            {
                "page_nb": 12,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_11.jpg"
            },
            {
                "page_nb": 13,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_12.jpg"
            },
            {
                "page_nb": 14,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_13.jpg"
            },
            {
                "page_nb": 15,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_14.jpg"
            },
            {
                "page_nb": 16,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_15.jpg"
            },
            {
                "page_nb": 17,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_16.jpg"
            },
            {
                "page_nb": 18,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_17.jpg"
            },
            {
                "page_nb": 19,
                "link": "http://a.mfcdn.net/store/manga/8/07-058.0/compressed/Nar_7_4_18.jpg"
            }
        ]
    }
}
```

