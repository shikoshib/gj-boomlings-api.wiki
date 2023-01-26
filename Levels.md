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
`page` (optional) - the search page. Defaults to 1.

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

`page` (optional) - the comments page. Defaults to 1.

`mode` (optional) - the searching mode. 0 for recent, 1 for most liked. Defaults to 1.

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

# Searching levels
The `searchLevels()` function can be used to search levels by a specified query.

The levels provided by this function don't have the pointercrate position, I did so just to make it work really fast.

## Parameters
`query` - the searching query.

`page` (optional) - the search page. Defaults to 1.

## Example
```js
const gd = require("gj-boomlings-api");
gd.searchLevels(42584142).then(console.log);
```

## Response
Returns an array of level objects.
```json
[
  {
    "id": 26681070,
    "name": "Sonic Wave",
    "description": "Mythical Demon by Cyclic! Video on my YouTube.",
    "level_version": 13,
    "difficulty": "Extreme Demon",
    "stars": 10,
    "downloads": 18048323,
    "likes": 649934,
    "disliked": false,
    "length": "XL",
    "demon": true,
    "featured": true,
    "epic": false,
    "objects": 24957,
    "stars_requested": 10,
    "game_version": "2.1",
    "copied": 8585365,
    "large": false,
    "two_p": false,
    "coins": 0,
    "verified_coins": false,
    "creator": "lSunix",
    "song": {
      "name": "F-777 - Sonic Blaster",
      "id": 574484,
      "artist": "F-777",
      "artistId": 286,
      "fileSize": "6.95 MB",
      "link": "http://audio.ngfiles.com/574000/574484_F-777---Sonic-Blaster.mp3"
    }
  },
  {
    "id": 28250365,
    "name": "Sonic wave noclip",
    "description": "Have fun! Message me or comment if there are any bugs.Update 9 - Fixed 64% bug.",
    "level_version": 10,
    "difficulty": "Harder",
    "stars": 0,
    "downloads": 1952477,
    "likes": 92093,
    "disliked": false,
    "length": "XL",
    "demon": false,
    "featured": false,
    "epic": false,
    "objects": 65535,
    "stars_requested": 1,
    "game_version": "2.1",
    "copied": 8585365,
    "large": true,
    "two_p": false,
    "coins": 0,
    "verified_coins": false,
    "creator": "Unary",
    "song": {
      "name": "F-777 - Sonic Blaster",
      "id": 574484,
      "artist": "F-777",
      "artistId": 286,
      "fileSize": "6.95 MB",
      "link": "http://audio.ngfiles.com/574000/574484_F-777---Sonic-Blaster.mp3"
    }
  },
  {
    "id": 13064746,
    "name": "Sonic Wave",
    "description": "Original Sonic Wave with NO SECRET WAY. Rate Demon & Pass is 666666.",
    "level_version": 1,
    "difficulty": "Insane",
    "stars": 0,
    "downloads": 1914965,
    "likes": 85588,
    "disliked": false,
    "length": "XL",
    "demon": false,
    "featured": true,
    "epic": false,
    "objects": 0,
    "stars_requested": 10,
    "game_version": "2.0",
    "copied": 8585365,
    "large": false,
    "two_p": false,
    "coins": 0,
    "verified_coins": false,
    "creator": "Cyrillic",
    "song": {
      "name": "F-777 - Sonic Blaster",
      "id": 574484,
      "artist": "F-777",
      "artistId": 286,
      "fileSize": "6.95 MB",
      "link": "http://audio.ngfiles.com/574000/574484_F-777---Sonic-Blaster.mp3"
    }
  },
  {
    "id": 8777348,
    "name": "Sonic Wave auto",
    "description": "here is the hardest circles auto version tell me if there is any bugs enjoy  pass is 123456",
    "level_version": 6,
    "difficulty": "Hard",
    "stars": 0,
    "downloads": 1526648,
    "likes": 61051,
    "disliked": false,
    "length": "XL",
    "demon": false,
    "featured": false,
    "epic": false,
    "objects": 0,
    "stars_requested": 0,
    "game_version": "1.9",
    "copied": 8585365,
    "large": false,
    "two_p": false,
    "coins": 0,
    "verified_coins": false,
    "creator": "therealniloc",
    "song": {
      "name": "F-777 - Sonic Blaster",
      "id": 574484,
      "artist": "F-777",
      "artistId": 286,
      "fileSize": "6.95 MB",
      "link": "http://audio.ngfiles.com/574000/574484_F-777---Sonic-Blaster.mp3"
    }
  },
  {
    "id": 69685815,
    "name": "Sonic Wave Infinity",
    "description": "Legendary Demon by APTeam. Verified by Xanii. Legacy mode can be enabled with LDM Checkbox. OG Legacy Concept by Viprin. Version 1.9",
    "level_version": 1,
    "difficulty": "Extreme Demon",
    "stars": 10,
    "downloads": 1277663,
    "likes": 58237,
    "disliked": false,
    "length": "XL",
    "demon": true,
    "featured": true,
    "epic": false,
    "objects": 65535,
    "stars_requested": 10,
    "game_version": "2.1",
    "copied": 0,
    "large": true,
    "two_p": false,
    "coins": 0,
    "verified_coins": false,
    "creator": "APTeamOfficial",
    "song": {
      "name": "F-777 - Sonic Blaster",
      "id": 574484,
      "artist": "F-777",
      "artistId": 286,
      "fileSize": "6.95 MB",
      "link": "http://audio.ngfiles.com/574000/574484_F-777---Sonic-Blaster.mp3"
    }
  },
  {
    "id": 8933726,
    "name": "Sonic Wave easy",
    "description": "Back to the uglier, buggier and worser arrow placement version, you wanted it",
    "level_version": 2,
    "difficulty": "Harder",
    "stars": 0,
    "downloads": 1316214,
    "likes": 46442,
    "disliked": false,
    "length": "XL",
    "demon": false,
    "featured": false,
    "epic": false,
    "objects": 0,
    "stars_requested": 7,
    "game_version": "2.0",
    "copied": 8585365,
    "large": false,
    "two_p": false,
    "coins": 0,
    "verified_coins": false,
    "creator": "DerGamerTyp",
    "song": {
      "name": "F-777 - Sonic Blaster",
      "id": 574484,
      "artist": "F-777",
      "artistId": 286,
      "fileSize": "6.95 MB",
      "link": "http://audio.ngfiles.com/574000/574484_F-777---Sonic-Blaster.mp3"
    }
  },
  {
    "id": 22058345,
    "name": "Sonic Wave Deluxe",
    "description": "Collab between ToshDeluxe & Rustam. Verified by me. Video & Pass on my channel. A SW Version that doesn't require 100K Attempts! buff update",
    "level_version": 3,
    "difficulty": "Hard",
    "stars": 0,
    "downloads": 762942,
    "likes": 45986,
    "disliked": false,
    "length": "XL",
    "demon": false,
    "featured": false,
    "epic": false,
    "objects": 0,
    "stars_requested": 10,
    "game_version": "2.0",
    "copied": 8585365,
    "large": false,
    "two_p": false,
    "coins": 0,
    "verified_coins": false,
    "creator": "toshey",
    "song": {
      "name": "F-777 - Sonic Blaster",
      "id": 574484,
      "artist": "F-777",
      "artistId": 286,
      "fileSize": "6.95 MB",
      "link": "http://audio.ngfiles.com/574000/574484_F-777---Sonic-Blaster.mp3"
    }
  },
  {
    "id": 9032544,
    "name": "Sonic Wave Auto",
    "description": "Get ready to turn off your mouse and pretend you're actually decent at the game! Sorry I'm no longer fixing bugs ;(",
    "level_version": 7,
    "difficulty": "Hard",
    "stars": 0,
    "downloads": 797832,
    "likes": 45015,
    "disliked": false,
    "length": "XL",
    "demon": false,
    "featured": false,
    "epic": false,
    "objects": 21228,
    "stars_requested": 1,
    "game_version": "2.1",
    "copied": 8585365,
    "large": false,
    "two_p": true,
    "coins": 0,
    "verified_coins": false,
    "creator": "BlueTheSquid",
    "song": {
      "name": "F-777 - Sonic Blaster",
      "id": 574484,
      "artist": "F-777",
      "artistId": 286,
      "fileSize": "6.95 MB",
      "link": "http://audio.ngfiles.com/574000/574484_F-777---Sonic-Blaster.mp3"
    }
  },
  {
    "id": 68688849,
    "name": "Sonic Wave Rebirth",
    "description": "Collab with FunnyGame, Verified by Moosh.",
    "level_version": 1,
    "difficulty": "Extreme Demon",
    "stars": 10,
    "downloads": 1062133,
    "likes": 30906,
    "disliked": false,
    "length": "XL",
    "demon": true,
    "featured": true,
    "epic": true,
    "objects": 52482,
    "stars_requested": 10,
    "game_version": "2.1",
    "copied": 8585365,
    "large": true,
    "two_p": false,
    "coins": 3,
    "verified_coins": true,
    "creator": "Serponge",
    "song": {
      "name": "F-777 - Sonic Blaster",
      "id": 574484,
      "artist": "F-777",
      "artistId": 286,
      "fileSize": "6.95 MB",
      "link": "http://audio.ngfiles.com/574000/574484_F-777---Sonic-Blaster.mp3"
    }
  },
  {
    "id": 37562566,
    "name": "Sonic Wave auto",
    "description": "it's an auto version of my favourite level",
    "level_version": 1,
    "difficulty": "Normal",
    "stars": 0,
    "downloads": 438229,
    "likes": 27439,
    "disliked": false,
    "length": "XL",
    "demon": false,
    "featured": false,
    "epic": false,
    "objects": 24646,
    "stars_requested": 1,
    "game_version": "2.1",
    "copied": 8585365,
    "large": false,
    "two_p": false,
    "coins": 0,
    "verified_coins": false,
    "creator": "SuperVegasXXX",
    "song": {
      "name": "F-777 - Sonic Blaster",
      "id": 574484,
      "artist": "F-777",
      "artistId": 286,
      "fileSize": "6.95 MB",
      "link": "http://audio.ngfiles.com/574000/574484_F-777---Sonic-Blaster.mp3"
    }
  }
]
```

# Getting someone's levels

Based on searching levels, you can get someone's levels. To do this, you can use the `getUserLevels()` function.

## Parameters
`str` - the player's username or player ID. It's important for the player to be registered. (i think i'll fix it later for non-registered accounts)

`page` (optional) - the searching page. Defaults to 1.

## Example
```js
const gd = require("gj-boomlings-api");
gd.getUserLevels("shikoshib").then(console.log);
```

## Response
Returns an array of level objects.
```json
[
  {
    "id": 87807263,
    "name": "Chushka Challenge",
    "description": "263 attempts",
    "level_version": 1,
    "difficulty": "Unrated",
    "stars": 0,
    "downloads": 44,
    "likes": 3,
    "disliked": false,
    "length": "Tiny",
    "demon": false,
    "featured": false,
    "epic": false,
    "objects": 105,
    "stars_requested": 0,
    "game_version": "2.1",
    "copied": 0,
    "large": false,
    "two_p": false,
    "coins": 0,
    "verified_coins": false,
    "creator": "shikoshib",
    "song": {
      "name": "Stereo Madness",
      "id": "Level 1",
      "artist": "ForeverBound",
      "link": "https://www.youtube.com/watch?v=JhKyKEDxo8Q"
    }
  },
  {
    "id": 87537414,
    "name": "Pusab Rus",
    "description": "(No description provided)",
    "level_version": 2,
    "difficulty": "Unrated",
    "stars": 0,
    "downloads": 26,
    "likes": 1,
    "disliked": false,
    "length": "Tiny",
    "demon": false,
    "featured": false,
    "epic": false,
    "objects": 98,
    "stars_requested": 0,
    "game_version": "2.1",
    "copied": 0,
    "large": false,
    "two_p": false,
    "coins": 0,
    "verified_coins": false,
    "creator": "shikoshib",
    "song": {
      "name": "Stereo Madness",
      "id": "Level 1",
      "artist": "ForeverBound",
      "link": "https://www.youtube.com/watch?v=JhKyKEDxo8Q"
    }
  },
  {
    "id": 86867510,
    "name": "lmao 123",
    "description": "ну короче привет. если ты читаешь этот текст, то ты вообще крутыш. хорошего тебе дня 🙂👍. ",
    "level_version": -1,
    "difficulty": "Insane",
    "stars": 0,
    "downloads": 44,
    "likes": -1,
    "disliked": true,
    "length": "XL",
    "demon": false,
    "featured": false,
    "epic": false,
    "objects": 65534,
    "stars_requested": 127,
    "game_version": "2.1",
    "copied": 14,
    "large": true,
    "two_p": false,
    "coins": 5,
    "verified_coins": false,
    "creator": "shikoshib",
    "song": {
      "name": "Unknown",
      "id": "This song is not defined by RobTop. In game it returns \"Back on Track\".",
      "artist": "DJVI",
      "link": null
    }
  },
  {
    "id": 86733451,
    "name": "mulpan challenge",
    "description": "It's an average cube challenge, but you can't hit the dual portals, otherwise you die. hehehe >:] verified by me on mobile, ~200 atts",
    "level_version": 1,
    "difficulty": "Insane",
    "stars": 0,
    "downloads": 48,
    "likes": 2,
    "disliked": false,
    "length": "Short",
    "demon": false,
    "featured": false,
    "epic": false,
    "objects": 353,
    "stars_requested": 0,
    "game_version": "2.1",
    "copied": 0,
    "large": false,
    "two_p": false,
    "coins": 2,
    "verified_coins": false,
    "creator": "shikoshib",
    "song": {
      "name": "Kube! Theme",
      "id": 1128307,
      "artist": "shikoshib",
      "artistId": 10001037,
      "fileSize": "2.2 MB",
      "link": "https://audio.ngfiles.com/1128000/1128307_Kube-Theme.mp3?f1651374478"
    }
  },
  {
    "id": 85555028,
    "name": "Insanity Key",
    "description": "(No description provided)",
    "level_version": 1,
    "difficulty": "Insane",
    "stars": 0,
    "downloads": 42,
    "likes": 2,
    "disliked": false,
    "length": "Long",
    "demon": false,
    "featured": false,
    "epic": false,
    "objects": 1362,
    "stars_requested": 0,
    "game_version": "2.1",
    "copied": 83430836,
    "large": false,
    "two_p": false,
    "coins": 0,
    "verified_coins": false,
    "creator": "shikoshib",
    "song": {
      "name": "The Key to the Insanity",
      "id": 1126264,
      "artist": "shikoshib",
      "artistId": 10001037,
      "fileSize": "7 MB",
      "link": "https://audio.ngfiles.com/1126000/1126264_The-Key-to-the-Insanity.mp3?f1650579048"
    }
  },
  {
    "id": 82407080,
    "name": "Cougar Clubstep",
    "description": "yet another extreme demon // free to verify",
    "level_version": 1,
    "difficulty": "Harder",
    "stars": 0,
    "downloads": 73,
    "likes": 6,
    "disliked": false,
    "length": "Long",
    "demon": false,
    "featured": false,
    "epic": false,
    "objects": 0,
    "stars_requested": 0,
    "game_version": "2.1",
    "copied": 0,
    "large": false,
    "two_p": false,
    "coins": 0,
    "verified_coins": false,
    "creator": "shikoshib",
    "song": {
      "name": "Clubstep",
      "id": "Level 14",
      "artist": "DJ-Nate",
      "link": "https://www.newgrounds.com/audio/listen/396093"
    }
  },
  {
    "id": 81304994,
    "name": "paketik",
    "description": "86 objects",
    "level_version": 5,
    "difficulty": "Hard",
    "stars": 0,
    "downloads": 155,
    "likes": 19,
    "disliked": false,
    "length": "Medium",
    "demon": false,
    "featured": false,
    "epic": false,
    "objects": 86,
    "stars_requested": 0,
    "game_version": "2.1",
    "copied": 81304994,
    "large": false,
    "two_p": false,
    "coins": 0,
    "verified_coins": false,
    "creator": "shikoshib",
    "song": {
      "name": "Back 2 the Retro",
      "id": 1099126,
      "artist": "shikoshib",
      "artistId": 10001037,
      "fileSize": "9.21 MB",
      "link": "https://audio.ngfiles.com/1099000/1099126_Back-2-the-Retro.mp3?f1640426505"
    }
  },
  {
    "id": 80679252,
    "name": "Windows Animations",
    "description": "why not",
    "level_version": 1,
    "difficulty": "Normal",
    "stars": 0,
    "downloads": 143,
    "likes": 19,
    "disliked": false,
    "length": "Medium",
    "demon": false,
    "featured": false,
    "epic": false,
    "objects": 65535,
    "stars_requested": 1,
    "game_version": "2.1",
    "copied": 0,
    "large": true,
    "two_p": false,
    "coins": 0,
    "verified_coins": false,
    "creator": "shikoshib",
    "song": {
      "name": "The Key to the Insanity",
      "id": 1126264,
      "artist": "shikoshib",
      "artistId": 10001037,
      "fileSize": "7 MB",
      "link": "https://audio.ngfiles.com/1126000/1126264_The-Key-to-the-Insanity.mp3?f1650579048"
    }
  },
  {
    "id": 80248211,
    "name": "Lost or Not 2",
    "description": "Ok, so I decided. Now the LoN trilogy is actually a dilogy. No part 3 // UPD: Added LDM and decorated a bit more",
    "level_version": 3,
    "difficulty": "Insane",
    "stars": 0,
    "downloads": 114,
    "likes": 8,
    "disliked": false,
    "length": "Long",
    "demon": false,
    "featured": false,
    "epic": false,
    "objects": 18092,
    "stars_requested": 0,
    "game_version": "2.1",
    "copied": 0,
    "large": false,
    "two_p": false,
    "coins": 3,
    "verified_coins": false,
    "creator": "shikoshib",
    "song": {
      "name": "Not Lost",
      "id": 1107430,
      "artist": "shikoshib",
      "artistId": 10001037,
      "fileSize": "8.5 MB",
      "link": "https://audio.ngfiles.com/1107000/1107430_Not-Lost.mp3?f1643365615"
    }
  },
  {
    "id": 79650761,
    "name": "Lost or Not",
    "description": "I'm going to make a level trilogy with my own song. Part 2 soon!",
    "level_version": 1,
    "difficulty": "Harder",
    "stars": 0,
    "downloads": 145,
    "likes": 14,
    "disliked": false,
    "length": "Long",
    "demon": false,
    "featured": false,
    "epic": false,
    "objects": 12020,
    "stars_requested": 6,
    "game_version": "2.1",
    "copied": 0,
    "large": false,
    "two_p": false,
    "coins": 3,
    "verified_coins": false,
    "creator": "shikoshib",
    "song": {
      "name": "Not Lost",
      "id": 1107430,
      "artist": "shikoshib",
      "artistId": 10001037,
      "fileSize": "8.5 MB",
      "link": "https://audio.ngfiles.com/1107000/1107430_Not-Lost.mp3?f1643365615"
    }
  }
]
```

That's it for levels.