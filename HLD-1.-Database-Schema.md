# Database Schema - High Level Design

**By:** Sandro Ferreira - Mar. 26, 2020

## 1. Relational Model

<p align="center">
  <img src="resources/images/escout_server_database_schema.png" title="Database schema" width="90%" height="90%"/>
</p>

### 1.1. Considerations

* Most of the fields are marked as varchar to improve the Entity Framework flexibility.
* The **key** field is used to uniquely identify the entity outside the eScout environment.
  * It can be used for operations like bulk operations, insertion or update of data, like athletes and teams.
  * Example: Athlete unique federation id, internal team id or any other unique value.

## 2. Database Entities

### 2.1. User Entity

Stores the users of eScout platform, providing the authentication capabilities.

|#|Name|Type|Properties|Description|
|---|---|---|---|---|
|1|id|int|Primary Key, Auto Increment||
|2|username|varchar|Not Null, Unique||
|3|password|varchar|Not Null||
|4|email|varchar|Not Null, Unique||
|5|accessLevel|int|Not Null, default '0'|Defines the authenticated user acessLevel, used to filter the user capabilities|
|6|notifications|int|Not Null, default '0'|User notifications agreement. **0** stands for not subscribed to notifications, and **1** means that the user subscribed to notifications |
|7|status|int|default '0'||
|8|imageId|int||References Image Entity|
|9|created|varchar|Not Null|Setted when the row is created|
|10|updated|varchar|Not Null|Setted every time the row is updated|

### 2.2. Athlete Entity

Stores the athletes, allowing the access to individual team reports.
Each athlete can have a team associated.

|#|Name|Type|Properties|Description|
|---|---|---|---|---|
|1|id|int|Primary Key, Auto Increment||
|2|key|varchar|Unique|Uniquely identifies the athlete outside the database|
|3|name|varchar|Not Null||
|4|fullname|varchar|||
|5|birthDate|varchar|||
|6|birthPlace|varchar|||
|7|citinzenship|varchar|||
|8|height|float|||
|9|weight|float|||
|10|position|varchar|||
|11|positionKey|int|default '0'||
|12|agent|varchar|||
|13|currentInternational|varchar|||
|14|status|varchar|||
|15|clubId|int|Foreign Key|References Club Entity|
|16|imageId|int|Foreign Key|References Image Entity|
|17|created|varchar|Not Null|Setted when the row is created|
|18|updated|varchar|Not Null|Setted every time the row is updated|

### 2.3. Club Entity

Stores the clubs/teams.

|#|Name|Type|Properties|Description|
|---|---|---|---|---|
|1|id|int|Primary Key, Auto Increment||
|2|key|varchar|Unique|Uniquely identifies the club outside the database|
|3|name|varchar|Not Null||
|4|fullname|varchar|||
|5|country|varchar|||
|6|founded|varchar|||
|7|colors|varchar|||
|8|members|varchar|||
|9|stadium|varchar|||
|10|address|varchar|||
|11|homepage|varchar|||
|12|imageId|int|Foreign Key|References Image Entity|
|13|created|varchar|Not Null|Setted when the row is created|
|14|updated|varchar|Not Null|Setted every time the row is updated|

### 2.4. Competition Entity

Stores the competitions.

|#|Name|Type|Properties|Description|
|---|---|---|---|---|
|1|id|int|Primary Key, Auto Increment||
|2|key|varchar|Unique|Uniquely identifies the competition outside the database|
|3|name|varchar|Not Null||
|4|edition|varchar|||
|5|sportId|int|Foreign Key, Not Null|References Sport Entity|
|6|imageId|int|Foreign Key|References Image Entity|
|7|created|varchar|Not Null|Setted when the row is created|
|8|updated|varchar|Not Null|Setted every time the row is updated|

### 2.5. CompetitionBoard Entity

Stores the competition board of each competition.

|#|Name|Type|Properties|Description|
|---|---|---|---|---|
|1|id|int|Primary Key, Auto Increment||
|2|position|int|||
|3|played|int|||
|4|won|int|||
|5|drawn|int|||
|6|lost|int|||
|7|goalsFor|int|||
|8|goalsAgainst|int|||
|9|goalsDifference|int|||
|10|points|int|||
|11|clubId|int|Foreign Key, Not Null|References Club Entity|
|12|competitionId|int|Foreign Key, Not Null|References Competition Entity|
|13|created|varchar|Not Null|Setted when the row is created|
|14|updated|varchar|Not Null|Setted every time the row is updated|

### 2.6. Event Entity

Stores the events of each sport.

|#|Name|Type|Properties|Description|
|---|---|---|---|---|
|1|id|int|Primary Key, Auto Increment||
|2|key|varchar|Unique|Uniquely identifies the Event outside the database|
|3|name|varchar|Not Null||
|4|Description|varchar|||
|5|sportId|int|Foreign Key, Not Null|References Sport Entity|
|6|imageId|int|Foreign Key|References Image Entity|
|7|created|varchar|Not Null|Setted when the row is created|
|8|updated|varchar|Not Null|Setted every time the row is updated|

### 2.7. GameEvent Entity

Stores every events of a given game and athlete.

|#|Name|Type|Properties|Description|
|---|---|---|---|---|
|1|id|int|Primary Key, Auto Increment||
|2|key|varchar|Not Null, Unique|Unique generated when the event is registred on the device, allowing the syncronization of events between local and remote databases|
|3|time|varchar|Not Null|UTC Time (yyyy/MM/dd HH:mm:ss)|
|4|gameTime|varchar||Game minutes after start (mm:ss)|
|5|eventDescription|varchar||Optional notes about the event|
|6|gameId|int|Foreign Key|References Game Entity|
|7|eventId|int|Foreign Key|References Event Entity|
|8|athleteId|int|Foreign Key|References Athlete Entity|
|9|clubId|int|Foreign Key|References Club Entity|
|10|userId|int|Foreign Key|References User Entity|
|11|created|varchar|Not Null|Setted when the row is created|
|12|updated|varchar|Not Null|Setted every time the row is updated|

### 2.8. GameAthlete Entity

Stores the athletes that will participate on a specific game.

|#|Name|Type|Properties|Description|
|---|---|---|---|---|
|1|id|int|Primary Key, Auto Increment||
|2|status|int|Default '0'|**0** - starting; **1** - substitute|
|3|gameId|int|Foreign Key, Not Null|References Game Entity|
|4|athleteId|int|Foreign Key|References Athlete Entity|
|5|created|varchar|Not Null|Setted when the row is created|
|6|updated|varchar|Not Null|Setted every time the row is updated|

### 2.9. GameUser Entity

Stores the usersthat will participate on a specific game.

|#|Name|Type|Properties|Description|
|---|---|---|---|---|
|1|id|int|Primary Key, Auto Increment||
|2|userId|int|Foreign Key|References User Entity|
|3|gameId|int|Foreign Key|References Game Entity|
|4|athleteId|int|Foreign Key|References Athlete Entity|
|5|created|varchar|Not Null|Setted when the row is created|
|6|updated|varchar|Not Null|Setted every time the row is updated|

### 2.10. Game Entity

Stores the games.

|#|Name|Type|Properties|Description|
|---|---|---|---|---|
|1|id|int|Primary Key, Auto Increment||
|2|timeStart|varchar||Game start time. UTC time (yyyy/MM/dd HH:mm:ss)|
|3|timeEnd|varchar||Game end time. UTC time (yyyy/MM/dd HH:mm:ss)|
|4|homeColor|varchar||Color in Hexadecimal notation. Example: #ffffff|
|5|visitorColor|varchar||Color in Hexadecimal notation. Example: #ffffff|
|6|homeScore|int|Default '0'|Goals scored during the game by the home team|
|7|visitorScore|int|Default '0'|Goals scored during the game by the visitor team|
|8|homePenaltyScore|int|Default '0'|Goals scored by the home team on the penalties time.|
|9|visitorPenaltyScore|int|Default '0'|Goals scored by the visitor team on the penalties time.|
|10|status|int|Default '0'|**-1** - cancelled; **0** - not started; **1** - ongoing; **2** - ended;|
|11|type|varchar||Game type. Example: friendly, competition, other|
|12|location|varchar||Game location. Example: latitude and longitude|
|13|homeId|int|Foreign Key, Not Null|References Club Entity|
|14|visitorId|int|Foreign Key, Not Null|References Club Entity|
|15|competitionId|int|Foreign Key|References Competition Entity|
|16|imageId|int|Foreign Key|References Image Entity|
|17|userId|int|Foreign Key, Not Null|The id of the game owner. The game was created by the specified user.|
|18|created|varchar|Not Null|Setted when the row is created|
|19|updated|varchar|Not Null|Setted every time the row is updated|

### 2.11. Sport Entity

Stores the sports supported by the solution.

|#|Name|Type|Properties|Description|
|---|---|---|---|---|
|1|id|int|Primary Key, Auto Increment||
|2|name|varchar|Not Null, Unique||
|3|imageId|int|Foreign Key|References Image Entity|
|4|created|varchar|Not Null|Setted when the row is created|
|5|updated|varchar|Not Null|Setted every time the row is updated|

### 2.12. Image Entity

Stores every image on the solution.

|#|Name|Type|Properties|Description|
|---|---|---|---|---|
|1|id|int|Primary Key, Auto Increment||
|2|image|varchar||Binary string with the image data|
|3|imageUrl|varchar||External image url|
|4|created|varchar|Not Null|Setted when the row is created|
|5|updated|varchar|Not Null|Setted every time the row is updated|

### 2.13 Favorites Entity

Stores user favorite elements

|#|Name|Type|Properties|Description|
|---|---|---|---|---|
|1|id|int|Primary Key, Auto Increment||
|2|userId|int|Foreign Key|References User Entity|
|3|athleteId|int|Foreign Key|References Athlete Entity|
|4|clubId|int|Foreign Key|References Club Entity|
|5|competitionId|int|Foreign Key|References Competition Entity|
|6|gameId|int|Foreign Key|References Game Entity|
|7|created|varchar|Not Null|Setted when the row is created|
|8|updated|varchar|Not Null|Setted every time the row is updated|
