# Rest Endpoints Requests and Responses

**By:** Sandro Ferreira - Mar. 26, 2020

## 1. Schemas

### 1.1. User

``` json
{
  "id": 0,
  "username": "string",
  "password": "string",
  "email": "string",
  "accessLevel": 0,
  "notifications": 0,
  "status": 0,
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

### 1.2. AuthData

``` json
{
  "token": "string",
  "tokenExpirationTime": 0,
  "id": "string"
}
```

### 1.3. SvcResult

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 1.4. Athlete

``` json
{
  "id": 0,
  "key": "string",
  "name": "string",
  "fullname": "string",
  "birthDate": "string",
  "birthPlace": "string",
  "citizenship": "string",
  "height": 0,
  "weight": 0,
  "position": "string",
  "positionKey": 0,
  "agent": "string",
  "currentInternational": "string",
  "status": "string",
  "clubId": 0,
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

### 1.5. Club

``` json
{
  "id": 0,
  "key": "string",
  "name": "string",
  "fullname": "string",
  "country": "string",
  "founded": "string",
  "colors": "string",
  "members": "string",
  "stadium": "string",
  "address": "string",
  "homepage": "string",
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

### 1.6. Competition

``` json
{
  "id": 0,
  "key": "string",
  "name": "string",
  "edition": "string",
  "sportId": 0,
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

### 1.7. CompetitionBoard

``` json
{
  "id": 0,
  "position": 0,
  "played": 0,
  "won": 0,
  "drawn": 0,
  "lost": 0,
  "goalsFor": 0,
  "goalsAgainst": 0,
  "goalsDifference": 0,
  "points": 0,
  "clubId": 0,
  "competitionId": 0,
  "created": "string",
  "updated": "string"
}
```

### 1.8. Event

``` json
{
  "id": 0,
  "key": "string",
  "name": "string",
  "description": "string",
  "sportId": 0,
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

### 1.9. GameEvent

``` json
{
  "id": 0,
  "key": "string",
  "time": "string",
  "gameTime": "string",
  "eventDescription": "string",
  "gameId": 0,
  "eventId": 0,
  "athleteId": 0,
  "userId": 0,
  "created": "string",
  "updated": "string"
}
```

### 1.10. GameAthlete

``` json
{
  "id": 0,
  "status": 0,
  "gameId": 0,
  "athleteId": 0,
  "created": "string",
  "updated": "string"
}
```

### 1.11. GameUser

``` json
{
  "id": 0,
  "userId": 0,
  "gameId": 0,
  "athleteId": 0,
  "created": "string",
  "updated": "string"
}
```

### 1.12. **Sport:**

``` json
{
  "id": 0,
  "name": "string",
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

### 1.13. **Image:**

``` json
{
  "id": 0,
  "image": "string",
  "imageUrl": "string",
  "created": "string",
  "updated": "string"
}
```

### 1.14. **GameData:**

``` json
{
  "game": {
    "id": 0,
    "timeStart": "string",
    "timeEnd": "string",
    "homeColor": "string",
    "visitorColor": "string",
    "homeScore": 0,
    "visitorScore": 0,
    "homePenaltyScore": 0,
    "visitorPenaltyScore": 0,
    "status": 0,
    "type": "string",
    "location": "string",
    "homeId": 0,
    "visitorId": 0,
    "competitionId": 0,
    "imageId": 0,
    "userId": 0,
    "created": "string",
    "updated": "string"
  },
  "sport": {
    "id": 0,
    "name": "string",
    "imageId": 0,
    "created": "string",
    "updated": "string"
  },
  "clubs": [
    {
      "id": 0,
      "key": "string",
      "name": "string",
      "fullname": "string",
      "country": "string",
      "founded": "string",
      "colors": "string",
      "members": "string",
      "stadium": "string",
      "address": "string",
      "homepage": "string",
      "imageId": 0,
      "created": "string",
      "updated": "string"
    }
  ],
  "athletes": [
    {
      "id": 0,
      "key": "string",
      "name": "string",
      "fullname": "string",
      "birthDate": "string",
      "birthPlace": "string",
      "citizenship": "string",
      "height": 0,
      "weight": 0,
      "position": "string",
      "positionKey": 0,
      "agent": "string",
      "currentInternational": "string",
      "status": "string",
      "clubId": 0,
      "imageId": 0,
      "created": "string",
      "updated": "string"
    }
  ],
  "competition": {
    "id": 0,
    "key": "string",
    "name": "string",
    "edition": "string",
    "sportId": 0,
    "imageId": 0,
    "created": "string",
    "updated": "string"
  },
  "events": [
    {
      "id": 0,
      "key": "string",
      "name": "string",
      "description": "string",
      "sportId": 0,
      "imageId": 0,
      "created": "string",
      "updated": "string"
    }
  ],
  "gameEvents": [
    {
      "id": 0,
      "key": "string",
      "time": "string",
      "gameTime": "string",
      "eventDescription": "string",
      "gameId": 0,
      "eventId": 0,
      "athleteId": 0,
      "userId": 0,
      "created": "string",
      "updated": "string"
    }
  ]
}
```

***

## 2. Athletes

This controller manages athletes data.

<p align="center">
  <img src="https://imgur.com/GzipFVW.png" title="Athlete Controller" width="100%" height="100%"/>
</p>

### 2.1. POST - /api/v1/athlete

This endpoint creates new athletes.

**Request:**

``` json
[
  {
    "id": 0,
    "key": "string",
    "name": "string",
    "fullname": "string",
    "birthDate": "string",
    "birthPlace": "string",
    "citizenship": "string",
    "height": 0,
    "weight": 0,
    "position": "string",
    "agent": "string",
    "currentInternational": "string",
    "status": "string",
    "clubId": 0,
    "imageId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

**Response:**

Returns the previous object with the primary key.

``` json
[
  {
    "id": 0,
    "key": "string",
    "name": "string",
    "fullname": "string",
    "birthDate": "string",
    "birthPlace": "string",
    "citizenship": "string",
    "height": 0,
    "weight": 0,
    "position": "string",
    "agent": "string",
    "currentInternational": "string",
    "status": "string",
    "clubId": 0,
    "imageId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

### 2.2. PUT - /api/v1/athlete

This endpoint updates existing athlete.

**Request:**

``` json
{
  "id": 0,
  "key": "string",
  "name": "string",
  "fullname": "string",
  "birthDate": "string",
  "birthPlace": "string",
  "citizenship": "string",
  "height": 0,
  "weight": 0,
  "position": "string",
  "agent": "string",
  "currentInternational": "string",
  "status": "string",
  "clubId": 0,
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

**Response:**

Returns the operation result.

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 2.3. DELETE - /api/v1/athlete

**Request:**

Receives the athlete id.
Example: /api/v1/athlete?id=1

**Response:**

Returns the operation result.

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 2.4. GET - /api/v1/athlete

**Request:**

Receives the athlete id.
Example: /api/v1/athlete?id=1

**Response:**

Returns the athlete data.

``` json
{
  "id": 0,
  "key": "string",
  "name": "string",
  "fullname": "string",
  "birthDate": "string",
  "birthPlace": "string",
  "citizenship": "string",
  "height": 0,
  "weight": 0,
  "position": "string",
  "agent": "string",
  "currentInternational": "string",
  "status": "string",
  "clubId": 0,
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

### 2.5. GET - /api/v1/athletes

**Request:**

Receives the query object **on the request url**:
Example: /api/v1/athletes?query={"fieldName": "string","condition": "string","value": "string"}

**Response:**

Returns the athletes that match the query.

``` json
[
  {
    "id": 0,
    "key": "string",
    "name": "string",
    "fullname": "string",
    "birthDate": "string",
    "birthPlace": "string",
    "citizenship": "string",
    "height": 0,
    "weight": 0,
    "position": "string",
    "agent": "string",
    "currentInternational": "string",
    "status": "string",
    "clubId": 0,
    "imageId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

***

## 3. Authentication

This controller manages SignIn and SignUp requests.

<p align="center">
  <img src="https://imgur.com/ldbvGEb.png" title="Authentication Controller" width="100%" height="100%"/>
</p>

### 3.1. POST - /api/v1/signIn

**Request:**

``` json
{
  "id": 0,
  "username": "string",
  "password": "string",
  "email": "string",
  "accessLevel": 0,
  "notifications": 0,
  "status": 0,
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

**Response:**

``` json
{
  "token": "string",
  "tokenExpirationTime": 0,
  "id": "string"
}
```

### 3.2. POST - /api/v1/signUp

**Request:**

``` json
{
  "id": 0,
  "username": "string",
  "password": "string",
  "email": "string",
  "accessLevel": 0,
  "notifications": 0,
  "status": 0,
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 3.3. GET - /api/v1/authenticated

**Request:**

Empty.

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

***

## 4. Club

This controller manages clubs data.

<p align="center">
  <img src="https://imgur.com/isX5ezX.png" title="Club Controller" width="100%" height="100%"/>
</p>

### 4.1. POST - /api/v1/club

**Request:**

``` json
[
  {
    "id": 0,
    "key": "string",
    "name": "string",
    "fullname": "string",
    "country": "string",
    "founded": "string",
    "colors": "string",
    "members": "string",
    "stadium": "string",
    "address": "string",
    "homepage": "string",
    "imageId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

**Response:**

``` json
[
  {
    "id": 0,
    "key": "string",
    "name": "string",
    "fullname": "string",
    "country": "string",
    "founded": "string",
    "colors": "string",
    "members": "string",
    "stadium": "string",
    "address": "string",
    "homepage": "string",
    "imageId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

### 4.2. PUT - /api/v1/club

**Request:**

``` json
{
  "id": 0,
  "key": "string",
  "name": "string",
  "fullname": "string",
  "country": "string",
  "founded": "string",
  "colors": "string",
  "members": "string",
  "stadium": "string",
  "address": "string",
  "homepage": "string",
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 4.3. DELETE - /api/v1/club

**Request:**

Example: /api/v1/club?id=1

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 4.4. GET - /api/v1/club

**Request:**
Receives the club id.
Example: /api/v1/club?id=1

**Response:**

``` json
{
  "id": 0,
  "key": "string",
  "name": "string",
  "fullname": "string",
  "country": "string",
  "founded": "string",
  "colors": "string",
  "members": "string",
  "stadium": "string",
  "address": "string",
  "homepage": "string",
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

### 4.5 GET - /api/v1/clubs

**Request:**

Receives the query object **on the request url**:
Example: /api/v1/athletes?query={"fieldName": "string","condition": "string","value": "string"}

**Response:**

``` json
[
  {
    "id": 0,
    "key": "string",
    "name": "string",
    "fullname": "string",
    "country": "string",
    "founded": "string",
    "colors": "string",
    "members": "string",
    "stadium": "string",
    "address": "string",
    "homepage": "string",
    "imageId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

***

## 5. Competition

This controller manages competitions data.

<p align="center">
  <img src="https://imgur.com/LM3dfH2.png" title="Competition Controller" width="100%" height="100%"/>
</p>

### 5.1. POST - /api/v1/competition

**Request:**

``` json
[
  {
    "id": 0,
    "key": "string",
    "name": "string",
    "edition": "string",
    "sportId": 0,
    "imageId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

**Response:**

``` json
[
  {
    "id": 0,
    "key": "string",
    "name": "string",
    "edition": "string",
    "sportId": 0,
    "imageId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

### 5.2. PUT - /api/v1/competition

**Request:**

``` json
{
  "id": 0,
  "key": "string",
  "name": "string",
  "edition": "string",
  "sportId": 0,
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 5.3. DELETE - /api/v1/competition

**Request:**

Receives the competition id.
Example: /api/v1/competition?id=1

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 5.4. GET - /api/v1/competition

**Request:**

Receives the competition id.
Example: /api/v1/competition?id=1

**Response:**

``` json
{
  "id": 0,
  "key": "string",
  "name": "string",
  "edition": "string",
  "sportId": 0,
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

### 5.5. GET - /api/v1/competitions

**Request:**

Receives the query object **on the request url**:
Example: /api/v1/athletes?query={"fieldName": "string","condition": "string","value": "string"}

**Response:**

``` json
[
  {
    "id": 0,
    "key": "string",
    "name": "string",
    "edition": "string",
    "sportId": 0,
    "imageId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

### 5.6. POST - /api/v1/competitionBoard

**Request:**

``` json
[
  {
    "id": 0,
    "position": 0,
    "played": 0,
    "won": 0,
    "drawn": 0,
    "lost": 0,
    "goalsFor": 0,
    "goalsAgainst": 0,
    "goalsDifference": 0,
    "points": 0,
    "clubId": 0,
    "competitionId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

**Response:**

``` json
[
  {
    "id": 0,
    "position": 0,
    "played": 0,
    "won": 0,
    "drawn": 0,
    "lost": 0,
    "goalsFor": 0,
    "goalsAgainst": 0,
    "goalsDifference": 0,
    "points": 0,
    "clubId": 0,
    "competitionId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

### 5.7. PUT - /api/v1/competitionBoard

**Request:**

``` json
{
  "id": 0,
  "position": 0,
  "played": 0,
  "won": 0,
  "drawn": 0,
  "lost": 0,
  "goalsFor": 0,
  "goalsAgainst": 0,
  "goalsDifference": 0,
  "points": 0,
  "clubId": 0,
  "competitionId": 0,
  "created": "string",
  "updated": "string"
}
```

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 5.8. DELETE - /api/v1/competitionBoard

**Request:**

Receives the competition id.
Example: /api/v1/competitionBoard?id=1

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 5.9. GET - /api/v1/competitionBoard

**Request:**

Receives the competition id.
Example: /api/v1/competitionBoard?id=1

**Response:**

``` json
{
  "id": 0,
  "position": 0,
  "played": 0,
  "won": 0,
  "drawn": 0,
  "lost": 0,
  "goalsFor": 0,
  "goalsAgainst": 0,
  "goalsDifference": 0,
  "points": 0,
  "clubId": 0,
  "competitionId": 0,
  "created": "string",
  "updated": "string"
}
```

***

## 6. Event

This controller manages events data.

<p align="center">
  <img src="https://imgur.com/tIbxQON.png" title="Event Controller" width="100%" height="100%"/>
</p>

### 6.1. POST - /api/v1/event

**Request:**

``` json
[
  {
    "id": 0,
    "name": "string",
    "description": "string",
    "sportId": 0,
    "imageId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

**Response:**

``` json
[
  {
    "id": 0,
    "name": "string",
    "description": "string",
    "sportId": 0,
    "imageId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

### 6.2. PUT - /api/v1/event

**Request:**

``` json
{
  "id": 0,
  "name": "string",
  "description": "string",
  "sportId": 0,
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 6.3. DELETE - /api/v1/event

**Request:**

Receives the event id.
Example: /api/v1/event?id=1

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 6.4. GET - /api/v1/event

**Request:**

Receives the event id.
Example: /api/v1/event?id=1

**Response:**

``` json
{
  "id": 0,
  "name": "string",
  "description": "string",
  "sportId": 0,
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

### 6.5. GET - /api/v1/events

**Request:**

Receives the query object **on the request url**:
Example: /api/v1/athletes?query={"fieldName": "string","condition": "string","value": "string"}

**Response:**

``` json
[
  {
    "id": 0,
    "name": "string",
    "description": "string",
    "sportId": 0,
    "imageId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

***

## 7. Game

This controller manages games data.

<p align="center">
  <img src="https://imgur.com/NSmbKz5.png" title="Game Controller" width="100%" height="100%"/>
</p>

### 7.1. POST - /api/v1/game

**Request:**

``` json
[
  {
    "id": 0,
    "timeStart": "string",
    "timeEnd": "string",
    "homeColor": "string",
    "visitorColor": "string",
    "homeScore": 0,
    "visitorScore": 0,
    "homePenaltyScore": 0,
    "visitorPenaltyScore": 0,
    "status": 0,
    "homeId": 0,
    "visitorId": 0,
    "competitionId": 0,
    "imageId": 0,
    "userId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

**Response:**

``` json
[
  {
    "id": 0,
    "timeStart": "string",
    "timeEnd": "string",
    "homeColor": "string",
    "visitorColor": "string",
    "homeScore": 0,
    "visitorScore": 0,
    "homePenaltyScore": 0,
    "visitorPenaltyScore": 0,
    "status": 0,
    "homeId": 0,
    "visitorId": 0,
    "competitionId": 0,
    "imageId": 0,
    "userId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

### 7.2. PUT - /api/v1/game

**Request:**

``` json
{
  "id": 0,
  "timeStart": "string",
  "timeEnd": "string",
  "homeColor": "string",
  "visitorColor": "string",
  "homeScore": 0,
  "visitorScore": 0,
  "homePenaltyScore": 0,
  "visitorPenaltyScore": 0,
  "status": 0,
  "homeId": 0,
  "visitorId": 0,
  "competitionId": 0,
  "imageId": 0,
  "userId": 0,
  "created": "string",
  "updated": "string"
}
```

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 7.3. DELETE - /api/v1/game

**Request:**

Receives the game id.
Example: /api/v1/game?id=1

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 7.4. GET - /api/v1/game

**Request:**

Receives the game id.
Example: /api/v1/game?id=1

**Response:**

``` json
{
  "id": 0,
  "timeStart": "string",
  "timeEnd": "string",
  "homeColor": "string",
  "visitorColor": "string",
  "homeScore": 0,
  "visitorScore": 0,
  "homePenaltyScore": 0,
  "visitorPenaltyScore": 0,
  "status": 0,
  "homeId": 0,
  "visitorId": 0,
  "competitionId": 0,
  "imageId": 0,
  "userId": 0,
  "created": "string",
  "updated": "string"
}
```

### 7.5. GET - /api/v1/games

**Request:**

**Response:**

``` json
[
  {
    "id": 0,
    "timeStart": "string",
    "timeEnd": "string",
    "homeColor": "string",
    "visitorColor": "string",
    "homeScore": 0,
    "visitorScore": 0,
    "homePenaltyScore": 0,
    "visitorPenaltyScore": 0,
    "status": 0,
    "homeId": 0,
    "visitorId": 0,
    "competitionId": 0,
    "imageId": 0,
    "userId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

### 7.6. POST - /api/v1/gameEvent

**Request:**

``` json
[
  {
    "id": 0,
    "key": "string",
    "time": "string",
    "gameTime": "string",
    "eventDescription": "string",
    "gameId": 0,
    "eventId": 0,
    "athleteId": 0,
    "userId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

**Response:**

``` json
[
  {
    "id": 0,
    "key": "string",
    "time": "string",
    "gameTime": "string",
    "eventDescription": "string",
    "gameId": 0,
    "eventId": 0,
    "athleteId": 0,
    "userId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

### 7.7. PUT - /api/v1/gameEvent

**Request:**

``` json
{
  "id": 0,
  "key": "string",
  "time": "string",
  "gameTime": "string",
  "eventDescription": "string",
  "gameId": 0,
  "eventId": 0,
  "athleteId": 0,
  "userId": 0,
  "created": "string",
  "updated": "string"
}
```

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 7.8. DELETE - /api/v1/gameEvent

**Request:**

Receives the game event id.
Example: /api/v1/gameEvent?id=1

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 7.9. GET - /api/v1/gameEvent

**Request:**

Receives the game event id.
Example: /api/v1/gameEvent?id=1

**Response:**

``` json
{
  "id": 0,
  "key": "string",
  "time": "string",
  "gameTime": "string",
  "eventDescription": "string",
  "gameId": 0,
  "eventId": 0,
  "athleteId": 0,
  "userId": 0,
  "created": "string",
  "updated": "string"
}
```

### 7.10. GET - /api/v1/gameEvents

**Request:**

Receives the game id.
Example: /api/v1/gameEvents?id=1

**Response:**

``` json
[
  {
    "id": 0,
    "key": "string",
    "time": "string",
    "gameTime": "string",
    "eventDescription": "string",
    "gameId": 0,
    "eventId": 0,
    "athleteId": 0,
    "userId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

### 7.11. POST - /api/v1/gameAthlete

**Request:**

``` json
[
  {
    "id": 0,
    "status": 0,
    "gameId": 0,
    "athleteId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

**Response:**

``` json
[
  {
    "id": 0,
    "status": 0,
    "gameId": 0,
    "athleteId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

### 7.12. PUT - /api/v1/gameAthlete

**Request:**

``` json
{
  "id": 0,
  "status": 0,
  "gameId": 0,
  "athleteId": 0,
  "created": "string",
  "updated": "string"
}
```

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 7.13. DELETE - /api/v1/gameAthlete

**Request:**

Receives the game id.
Example: /api/v1/gameAthlete?id=1

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 7.14. GET - /api/v1/gameAthletes

**Request:**

Receives the game id.
Example: /api/v1/gameAthletes?id=1

**Response:**

``` json
[
  {
    "id": 0,
    "status": 0,
    "gameId": 0,
    "athleteId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

### 7.15. GET - /api/v1/gameData

**Request:**

Receives the game id.
Example: /api/v1/gameData?id=1

**Response:**

``` json
{
  "game": {
    "id": 0,
    "timeStart": "string",
    "timeEnd": "string",
    "homeColor": "string",
    "visitorColor": "string",
    "homeScore": 0,
    "visitorScore": 0,
    "homePenaltyScore": 0,
    "visitorPenaltyScore": 0,
    "status": 0,
    "homeId": 0,
    "visitorId": 0,
    "competitionId": 0,
    "imageId": 0,
    "userId": 0,
    "created": "string",
    "updated": "string"
  },
  "sport": {
    "id": 0,
    "name": "string",
    "imageId": 0,
    "created": "string",
    "updated": "string"
  },
  "clubs": [
    {
      "id": 0,
      "key": "string",
      "name": "string",
      "fullname": "string",
      "country": "string",
      "founded": "string",
      "colors": "string",
      "members": "string",
      "stadium": "string",
      "address": "string",
      "homepage": "string",
      "imageId": 0,
      "created": "string",
      "updated": "string"
    }
  ],
  "athletes": [
    {
      "id": 0,
      "key": "string",
      "name": "string",
      "fullname": "string",
      "birthDate": "string",
      "birthPlace": "string",
      "citizenship": "string",
      "height": 0,
      "weight": 0,
      "position": "string",
      "agent": "string",
      "currentInternational": "string",
      "status": "string",
      "clubId": 0,
      "imageId": 0,
      "created": "string",
      "updated": "string"
    }
  ],
  "competition": {
    "id": 0,
    "key": "string",
    "name": "string",
    "edition": "string",
    "sportId": 0,
    "imageId": 0,
    "created": "string",
    "updated": "string"
  },
  "events": [
    {
      "id": 0,
      "name": "string",
      "description": "string",
      "sportId": 0,
      "imageId": 0,
      "created": 0,
      "updated": 0
    }
  ],
  "gameEvents": [
    {
      "id": 0,
      "key": "string",
      "time": "string",
      "gameTime": "string",
      "eventDescription": "string",
      "gameId": 0,
      "eventId": 0,
      "athleteId": 0,
      "userId": 0,
      "created": "string",
      "updated": "string"
    }
  ]
}
```

***

## 8. Image

This controller manages images data.

<p align="center">
  <img src="https://imgur.com/4KJ0fkE.png" title="Image Controller" width="100%" height="100%"/>
</p>

### 8.1. POST - /api/v1/image

**Request:**

``` json
[
  {
    "id": 0,
    "image": "string",
    "imageUrl": "string",
    "created": "string",
    "updated": "string"
  }
]
```

**Response:**

``` json
[
  {
    "id": 0,
    "image": "string",
    "imageUrl": "string",
    "created": "string",
    "updated": "string"
  }
]
```

### 8.2. PUT - /api/v1/image

**Request:**

``` json
{
  "id": 0,
  "image": "string",
  "imageUrl": "string",
  "created": "string",
  "updated": "string"
}
```

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 8.3. DELETE - /api/v1/image

**Request:**

Receives the image id.
Example: /api/v1/image?id=1

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 8.4. GET - /api/v1/image

**Request:**

Receives the image id.
Example: /api/v1/image?id=1

**Response:**

``` json
{
  "id": 0,
  "image": "string",
  "imageUrl": "string",
  "created": "string",
  "updated": "string"
}
```

***

## 9. Sport

This controller manages sports data.

<p align="center">
  <img src="https://imgur.com/AQacFex.png" title="Sport Controller" width="100%" height="100%"/>
</p>

### 9.1. POST - ​/api​/v1​/sport

**Request:**

``` json
[
  {
    "id": 0,
    "name": "string",
    "imageId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

**Response:**

``` json
[
  {
    "id": 0,
    "name": "string",
    "imageId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

### 9.2. PUT - /api​/v1​/sport

**Request:**

``` json
{
  "id": 0,
  "name": "string",
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 9.3. DELETE - /api​/v1​/sport

**Request:**

Receives the sport id.
Example: /api/v1/sport?id=1

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 9.4. GET - /api​/v1​/sport

**Request:**

Receives the sport id.
Example: /api/v1/sport?id=1

**Response:**

``` json
{
  "id": 0,
  "name": "string",
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

### 9.5. GET - /api​/v1​/sports

**Request:**

**Response:**

``` json
[
  {
    "id": 0,
    "name": "string",
    "imageId": 0,
    "created": "string",
    "updated": "string"
  }
]
```

***

## 10. User

This controller manages users data.

<p align="center">
  <img src="https://imgur.com/EaHND6N.png" title="User Controller" width="100%" height="100%"/>
</p>

### 10.1. POST - /api/v1/resetPassword

**Request:**

``` json
{
  "id": 0,
  "username": "string",
  "password": "string",
  "email": "string",
  "accessLevel": 0,
  "notifications": 0,
  "status": 0,
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 10.2. POST - /api/v1/changePassword

**Request:**

Receives the new password.
Example: /api/v1/changePassword?newPassword=password

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 10.3. PUT - /api/v1/user

**Request:**

``` json
{
  "id": 0,
  "username": "string",
  "password": "string",
  "email": "string",
  "accessLevel": 0,
  "notifications": 0,
  "status": 0,
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 10.4. DELETE - /api/v1/user

**Request:**

Empty. The authenticated user is removed.

**Response:**

``` json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### 10.5. GET - /api/v1/user

**Request:**

Empty. The authenticated user is returned.

**Response:**

``` json
{
  "id": 0,
  "username": "string",
  "password": "string",
  "email": "string",
  "accessLevel": 0,
  "notifications": 0,
  "status": 0,
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

### 10.6. GET - /api/v1/users

**Request:**

**Response:**

``` json
[
  {
    "id": 0,
    "username": "string",
    "password": "string",
    "email": "string",
    "accessLevel": 0,
    "notifications": 0,
    "status": 0,
    "imageId": 0,
    "created": "string",
    "updated": "string"
  }
]
```
