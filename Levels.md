# Downloading levels

By using a `dlLevel()` function, the entire level can be downloaded and converted into JSON afterwards.

## Parameters
`id` - the level ID.

## Example
```js
const gd = require("gj-boomlings-api");
gd.dlLevel(42584142).then(console.log);
```
## Response
Returns a level object.
```json
{
  "id": 42584142,
  "name": "Bloodlust",
  "description": "Your thirst for blood continues? Very well, let the blood spill. Let the demons feed off your unfortunate soul...",
  "creator": "Knobbelboy",
  "level_version": 3,
  "difficulty": "Extreme Demon",
  "stars": 10,
  "downloads": 19173059,
  "likes": 704974,
  "disliked": false,
  "length": "XL",
  "password": "121296",
  "demon": true,
  "featured": true,
  "epic": true,
  "objects": 170739,
  "uploaded": "4 years",
  "updated": "6 months",
  "stars_requested": 10,
  "game_version": "2.1",
  "ldm": false,
  "copied": 25066306,
  "large": true,
  "two_p": false,
  "coins": 0,
  "verified_coins": false,
  "song": {
    "name": "At the Speed of Light",
    "id": 467339,
    "artist": "Dimrain47",
    "artistId": 52,
    "fileSize": "9.56 MB",
    "link": "https://geometrydashcontent.b-cdn.net/songs/467339.mp3"
  },
  "pointercrate": {
    "position": 50,
    "publisher": "knobbelboy",
    "verifier": "knobbelboy"
  }
}
```

# Daily/Weekly levels
There are `getDailyLevel()` and `getWeeklyDemon()` functions to get the daily/weekly level. Basically it's `dlLevel()` function, but it's set up to daily/weekly levels.

## Parameters
No parameters!

## Example
```js
// This is an example of a getDailyLevel() function, but getWeeklyDemon() function works the exact same since they both don't have any parameters.
const gd = require("gj-boomlings-api");
gd.getDailyLevel().then(console.log);
```
## Response
no response example 'cause daily levels are always different

# Gauntlets
There is a `getGauntlets()` function to get all of the gauntlets.

## Parameters
No parameters!

## Example
```js
const gd = require("gj-boomlings-api");
gd.getGauntlets().then(console.log);
```
## Response
Returns an array of gauntlet objects.
```json
[
  {
    "name": "Fire Gauntlet",
    "levels": [
      "27732941",
      "28200611",
      "27483789",
      "28225110",
      "27448202"
    ]
  },
  {
    "name": "Ice Gauntlet",
    "levels": [
      "20635816",
      "28151870",
      "25969464",
      "24302376",
      "27399722"
    ]
  },
  {
    "name": "Poison Gauntlet",
    "levels": [
      "28179535",
      "29094196",
      "29071134",
      "26317634",
      "12107595"
    ]
  },
  {
    "name": "Shadow Gauntlet",
    "levels": [
      "26949498",
      "26095850",
      "27973097",
      "27694897",
      "26070995"
    ]
  },
  {
    "name": "Lava Gauntlet",
    "levels": [
      "18533341",
      "28794068",
      "28127292",
      "4243988",
      "28677296"
    ]
  },
  {
    "name": "Bonus Gauntlet",
    "levels": [
      "28255647",
      "27929950",
      "16437345",
      "28270854",
      "29394058"
    ]
  },
  {
    "name": "Chaos Gauntlet",
    "levels": [
      "25886024",
      "4259126",
      "26897899",
      "7485599",
      "19862531"
    ]
  },
  {
    "name": "Demon Gauntlet",
    "levels": [
      "18025697",
      "23189196",
      "27786218",
      "27728679",
      "25706351"
    ]
  },
  {
    "name": "Time Gauntlet",
    "levels": [
      "40638411",
      "32614529",
      "31037168",
      "40937291",
      "35165900"
    ]
  },
  {
    "name": "Crystal Gauntlet",
    "levels": [
      "37188385",
      "35280911",
      "37187779",
      "36301959",
      "36792656"
    ]
  },
  {
    "name": "Magic Gauntlet",
    "levels": [
      "37269362",
      "29416734",
      "36997718",
      "39853981",
      "39853458"
    ]
  },
  {
    "name": "spike Gauntlet",
    "levels": [
      "27873500",
      "34194741",
      "34851342",
      "36500807",
      "39749578"
    ]
  },
  {
    "name": "Monster Gauntlet",
    "levels": [
      "43908596",
      "41736289",
      "42843431",
      "44063088",
      "44131636"
    ]
  },
  {
    "name": "Doom Gauntlet",
    "levels": [
      "38427291",
      "38514054",
      "36966088",
      "38398923",
      "36745142"
    ]
  },
  {
    "name": "Death Gauntlet",
    "levels": [
      "44121158",
      "43923301",
      "43537990",
      "33244195",
      "35418014"
    ]
  }
]
```

# Getting the level by its ID
Yeah, sounds pretty weird, since we already can download levels, but... let me explain.

Levels' search results are basically the same thing as downloading them, except they don't provide the password, update date, upload date, the LDM checkbox and the actual level string. It can be really useful in some sort of bots to get the basic info really quick.

You can use the `getLevelByID()` function to do this. Actually it just searches for the levels with the provided ID.

## Parameters
`id` - the level ID.

## Example
```js
const gd = require("gj-boomlings-api");
gd.getLevelByID(42584142).then(console.log);
```

## Response
Returns the level object.
```json
{
  "id": 42584142,
  "name": "Bloodlust",
  "description": "Your thirst for blood continues? Very well, let the blood spill. Let the demons feed off your unfortunate soul...",
  "creator": "Knobbelboy",
  "level_version": 3,
  "difficulty": "Extreme Demon",
  "stars": 10,
  "downloads": 19173179,
  "likes": 704976,
  "disliked": false,
  "length": "XL",
  "demon": true,
  "featured": true,
  "epic": true,
  "objects": 65535,
  "stars_requested": 10,
  "game_version": "2.1",
  "copied": 25066306,
  "large": true,
  "two_p": false,
  "coins": 0,
  "verified_coins": false,
  "song": {
    "name": "At the Speed of Light",
    "id": 467339,
    "artist": "Dimrain47",
    "artistId": 52,
    "fileSize": "9.56 MB",
    "link": "https://geometrydashcontent.b-cdn.net/songs/467339.mp3"
  },
  "pointercrate": {
    "position": 50,
    "publisher": "knobbelboy",
    "verifier": "knobbelboy"
  }
}
```
**NOTE:** Since `dlLevel()` actually downloads the level string, I used it to make a pretty accurate object counter. But it doesn't work for search results, so they just cap at **65535** objects, for some reason.

# Map packs
There's a `getMapPacks()` function to get the info about map packs.

## Parameters
`page` (optional) - the search page.

## Example
```js
const gd = require("gj-boomlings-api");
gd.getMapPacks(2).then(console.log)
```

## Response
Returns an array of map pack objects.
```json
[
  {
    "name": "Ruby Pack",
    "id": 55,
    "levels": [
      1446958,
      1063115,
      1734354
    ],
    "stars": 4,
    "coins": 1,
    "difficulty": "Hard",
    "textColor": "#FF3232",
    "barColor": "#FF3232"
  },
  {
    "name": "Electro Pack",
    "id": 70,
    "levels": [
      5131543,
      8157377,
      8571598
    ],
    "stars": 4,
    "coins": 1,
    "difficulty": "Hard",
    "textColor": "#AFFF19",
    "barColor": "#AFFF19"
  },
  {
    "name": "Laser Pack",
    "id": 71,
    "levels": [
      12178580,
      11357573,
      11591917
    ],
    "stars": 4,
    "coins": 1,
    "difficulty": "Hard",
    "textColor": "#FF32C8",
    "barColor": "#FF32C8"
  },
  {
    "name": "Glow Pack",
    "id": 72,
    "levels": [
      4449079,
      6979485,
      10110092
    ],
    "stars": 4,
    "coins": 1,
    "difficulty": "Hard",
    "textColor": "#C832FF",
    "barColor": "#C832FF"
  },
  {
    "name": "Spirit Pack",
    "id": 73,
    "levels": [
      13766381,
      13242284,
      13963465
    ],
    "stars": 4,
    "coins": 1,
    "difficulty": "Hard",
    "textColor": "#00FFFF",
    "barColor": "#00FFFF"
  },
  {
    "name": "Hard Pack",
    "id": 5,
    "levels": [
      217631,
      3785,
      281148
    ],
    "stars": 5,
    "coins": 1,
    "difficulty": "Hard",
    "textColor": "#00C8FF",
    "barColor": "#00C8FF"
  },
  {
    "name": "Morph Pack",
    "id": 33,
    "levels": [
      364445,
      411459,
      509393
    ],
    "stars": 5,
    "coins": 1,
    "difficulty": "Hard",
    "textColor": "#FFC800",
    "barColor": "#FFC800"
  },
  {
    "name": "Phoenix Pack",
    "id": 37,
    "levels": [
      674454,
      750434,
      835854
    ],
    "stars": 5,
    "coins": 1,
    "difficulty": "Hard",
    "textColor": "#FF00C8",
    "barColor": "#FF00C8"
  },
  {
    "name": "Power Pack",
    "id": 38,
    "levels": [
      809579,
      741941,
      577710
    ],
    "stars": 5,
    "coins": 1,
    "difficulty": "Hard",
    "textColor": "#FFFF00",
    "barColor": "#FFFF00"
  },
  {
    "name": "Shiny Pack",
    "id": 56,
    "levels": [
      980341,
      1541962,
      1160937
    ],
    "stars": 5,
    "coins": 1,
    "difficulty": "Hard",
    "textColor": "#FFFFAF",
    "barColor": "#FFFFAF"
  }
]
```

# Level comments
You can use a `getComments()` function to get the level comments.

## Parameters
`level` - the level ID to get the comments from.

`page` (optional) - the comments page.

`mode` (optional) - the searching mode. 0 for recent, 1 for most liked.

## Example
```js
const gd = require("gj-boomlings-api");
gd.getComments(42584142).then(console.log);
```

## Response
Returns an array of comment objects.
```json
[
  {
    "username": "RobTop",
    "content": "All demons default to hard when first rated, they get the real rating from votes later :)",
    "playerID": 16,
    "likes": 73259,
    "percent": 0,
    "id": 12967791,
    "age": "4 years"
  },
  {
    "username": "Knobbelboy",
    "content": "IT IS FINALLY OVER!!!!!!!!!!!!!! THIS IS IT!!! THANK YOU ALL!!!!",
    "playerID": 4214375,
    "likes": 72260,
    "percent": 0,
    "id": 12958654,
    "age": "4 years"
  },
  {
    "username": "shaggy23",
    "content": "Zobros: Easy Insane 9",
    "playerID": 1995959,
    "likes": 32187,
    "percent": 0,
    "id": 12968377,
    "age": "4 years"
  },
  {
    "username": "IInfinityy",
    "content": "pro tip : don't play bloodlust on phone",
    "playerID": 15630652,
    "likes": 30469,
    "percent": 1,
    "id": 12960792,
    "age": "4 years"
  },
  {
    "username": "RobTop",
    "content": "1% :O :O :O :O",
    "playerID": 16,
    "likes": 30005,
    "percent": 0,
    "id": 16183012,
    "age": "4 years"
  },
  {
    "username": "AdvyStyles",
    "content": "ok",
    "playerID": 2434963,
    "likes": 17068,
    "percent": 0,
    "id": 13190982,
    "age": "4 years"
  },
  {
    "username": "SerSerpent",
    "content": "Guess now Knobbelboy evolved to Knobbelman",
    "playerID": 19203596,
    "likes": 15443,
    "percent": 0,
    "id": 12962171,
    "age": "4 years"
  },
  {
    "username": "GDWindex",
    "content": "Pass is 121296, now like this comment so others can see",
    "playerID": 78434904,
    "likes": 14802,
    "percent": 0,
    "id": 13250862,
    "age": "4 years"
  },
  {
    "username": "Juniper",
    "content": "PRESS F TO RESPECT THE H*CK OUT OF KNOBBELBOY",
    "playerID": 2614903,
    "likes": 14301,
    "percent": 0,
    "id": 12970170,
    "age": "4 years"
  },
  {
    "username": "lSunix",
    "content": "aoc",
    "playerID": 14251090,
    "likes": 6519,
    "percent": 100,
    "id": 14252314,
    "age": "4 years"
  }
]
```

---

This documentation is currently under development. So there's might not be some useful info as of now.