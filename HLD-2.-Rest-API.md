# Rest Endpoints Requests and Responses

**By:** Sandro Ferreira - Feb. 27, 2020

## Schemas

### **Athlete:**

```json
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

### **SvcResult:**

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **User:**

```json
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

### **AuthData:**

```json
{
  "token": "string",
  "tokenExpirationTime": 0,
  "id": "string"
}
```

### **Club:**

```json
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

### **Competition:**

```json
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

### **CompetitionBoard:**

```json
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

### **Event:**

```json
{
  "id": 0,
  "name": "string",
  "description": "string",
  "sportId": 0,
  "imageId": 0,
  "created": 0,
  "updated": 0
}
```

### **GameEvent:**

```json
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

### **GameAthlete:**

```json
  {
    "id": 0,
    "status": 0,
    "gameId": 0,
    "athleteId": 0,
    "created": "string",
    "updated": "string"
  }
```

### **Sport:**

```json
{
  "id": 0,
  "name": "string",
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

### **Image:**

```json
{
  "id": 0,
  "image": "string",
  "imageUrl": "string",
  "created": "string",
  "updated": "string"
}
```

### **GameData:**

```json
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

## Athletes

This controller manages athletes data.

<p align="center">
  <img src="https://imgur.com/GzipFVW.png" title="Athlete Controller" width="100%" height="100%"/>
</p>

### **POST - /api/v1/athlete**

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

```json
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

### **PUT - /api/v1/athlete**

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

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **DELETE - /api/v1/athlete**

**Request:**

Receives the athlete id.
Example: /api/v1/athlete?id=1

**Response:**

Returns the operation result.

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **GET - /api/v1/athlete**

**Request:**

Receives the athlete id.
Example: /api/v1/athlete?id=1

**Response:**

Returns the athlete data.

```json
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

### **GET - /api/v1/athletes**

**Request:**

Receives the query object **on the request url**:
Example: /api/v1/athletes?query={"fieldName": "string","condition": "string","value": "string"}

**Response:**

Returns the athletes that match the query.

```json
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

## Authentication

This controller manages SignIn and SignUp requests.

<p align="center">
  <img src="https://imgur.com/ldbvGEb.png" title="Authentication Controller" width="100%" height="100%"/>
</p>

### **POST - /api/v1/signIn**

**Request:**

```json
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

```json
{
  "token": "string",
  "tokenExpirationTime": 0,
  "id": "string"
}
```

### **POST - /api/v1/signUp**

**Request:**

```json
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

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **GET - /api/v1/authenticated**

**Request:**

Empty.

**Response:**

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

***

## Club

This controller manages clubs data.

<p align="center">
  <img src="https://imgur.com/isX5ezX.png" title="Club Controller" width="100%" height="100%"/>
</p>

### **POST - /api/v1/club**

**Request:**

```json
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

```json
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

### **PUT - /api/v1/club**

**Request:**

```json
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

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **DELETE - /api/v1/club**

**Request:**

Example: /api/v1/club?id=1

**Response:**

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **GET - /api/v1/club**

**Request:**
Receives the club id.
Example: /api/v1/club?id=1

**Response:**

```json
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

### **GET - /api/v1/clubs**

**Request:**

Receives the query object **on the request url**:
Example: /api/v1/athletes?query={"fieldName": "string","condition": "string","value": "string"}

**Response:**

```json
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

## Competition

This controller manages competitions data.

<p align="center">
  <img src="https://imgur.com/LM3dfH2.png" title="Competition Controller" width="100%" height="100%"/>
</p>

### **POST - /api/v1/competition**

**Request:**

```json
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

```json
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

### **PUT - /api/v1/competition**

**Request:**

```json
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

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **DELETE - /api/v1/competition**

**Request:**

Receives the competition id.
Example: /api/v1/competition?id=1

**Response:**

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **GET - /api/v1/competition**

**Request:**

Receives the competition id.
Example: /api/v1/competition?id=1

**Response:**

```json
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

### **GET - /api/v1/competitions**

**Request:**

Receives the query object **on the request url**:
Example: /api/v1/athletes?query={"fieldName": "string","condition": "string","value": "string"}

**Response:**

```json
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

### **POST - /api/v1/competitionBoard**

**Request:**

```json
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

```json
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

### **PUT - /api/v1/competitionBoard**

**Request:**

```json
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

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **DELETE - /api/v1/competitionBoard**

**Request:**

Receives the competition id.
Example: /api/v1/competitionBoard?id=1

**Response:**

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **GET - /api/v1/competitionBoard**

**Request:**

Receives the competition id.
Example: /api/v1/competitionBoard?id=1

**Response:**

```json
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

## Event

This controller manages events data.

<p align="center">
  <img src="https://imgur.com/tIbxQON.png" title="Event Controller" width="100%" height="100%"/>
</p>

### **POST - /api/v1/event**

**Request:**

```json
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

```json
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

### **PUT - /api/v1/event**

**Request:**

```json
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

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **DELETE - /api/v1/event**

**Request:**

Receives the event id.
Example: /api/v1/event?id=1

**Response:**

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **GET - /api/v1/event**

**Request:**

Receives the event id.
Example: /api/v1/event?id=1

**Response:**

```json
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

### **GET - /api/v1/events**

**Request:**

Receives the query object **on the request url**:
Example: /api/v1/athletes?query={"fieldName": "string","condition": "string","value": "string"}

**Response:**

```json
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

## Game

This controller manages games data.

<p align="center">
  <img src="https://imgur.com/NSmbKz5.png" title="Game Controller" width="100%" height="100%"/>
</p>

### **POST - /api/v1/game**

**Request:**

```json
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

```json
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

### **PUT - /api/v1/game**

**Request:**

```json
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

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **DELETE - /api/v1/game**

**Request:**

Receives the game id.
Example: /api/v1/game?id=1

**Response:**

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **GET - /api/v1/game**

**Request:**

Receives the game id.
Example: /api/v1/game?id=1

**Response:**

```json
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

### **GET - /api/v1/games**

**Request:**

**Response:**

```json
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

### **POST - /api/v1/gameEvent**

**Request:**

```json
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

```json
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

### **PUT - /api/v1/gameEvent**

**Request:**

```json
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

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **DELETE - /api/v1/gameEvent**

**Request:**

Receives the game event id.
Example: /api/v1/gameEvent?id=1

**Response:**

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **GET - /api/v1/gameEvent**

**Request:**

Receives the game event id.
Example: /api/v1/gameEvent?id=1

**Response:**

```json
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

### **GET - /api/v1/gameEvents**

**Request:**

Receives the game id.
Example: /api/v1/gameEvents?id=1

**Response:**

```json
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

### **POST - /api/v1/gameAthlete**

**Request:**

```json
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

```json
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

### **PUT - /api/v1/gameAthlete**

**Request:**

```json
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

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **DELETE - /api/v1/gameAthlete**

**Request:**

Receives the game id.
Example: /api/v1/gameAthlete?id=1

**Response:**

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **GET - /api/v1/gameAthletes**

**Request:**

Receives the game id.
Example: /api/v1/gameAthletes?id=1

**Response:**

```json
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

### **GET - /api/v1/gameData**

**Request:**

Receives the game id.
Example: /api/v1/gameData?id=1

**Response:**

```json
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

## Image

This controller manages images data.

<p align="center">
  <img src="https://imgur.com/4KJ0fkE.png" title="Image Controller" width="100%" height="100%"/>
</p>

### **POST - /api/v1/image**

**Request:**

```json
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

```json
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

### **PUT - /api/v1/image**

**Request:**

```json
{
  "id": 0,
  "image": "string",
  "imageUrl": "string",
  "created": "string",
  "updated": "string"
}
```

**Response:**

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **DELETE - /api/v1/image**

**Request:**

Receives the image id.
Example: /api/v1/image?id=1

**Response:**

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **GET - /api/v1/image**

**Request:**

Receives the image id.
Example: /api/v1/image?id=1

**Response:**

```json
{
  "id": 0,
  "image": "string",
  "imageUrl": "string",
  "created": "string",
  "updated": "string"
}
```

***

## Sport

This controller manages sports data.

<p align="center">
  <img src="https://imgur.com/AQacFex.png" title="Sport Controller" width="100%" height="100%"/>
</p>

### **POST - ​/api​/v1​/sport**

**Request:**

```json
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

```json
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

### **PUT - /api​/v1​/sport**

**Request:**

```json
{
  "id": 0,
  "name": "string",
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

**Response:**

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **DELETE - /api​/v1​/sport**

**Request:**

Receives the sport id.
Example: /api/v1/sport?id=1

**Response:**

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **GET - /api​/v1​/sport**

**Request:**

Receives the sport id.
Example: /api/v1/sport?id=1

**Response:**

```json
{
  "id": 0,
  "name": "string",
  "imageId": 0,
  "created": "string",
  "updated": "string"
}
```

### **GET - /api​/v1​/sports**

**Request:**

**Response:**

```json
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

## User

This controller manages users data.

<p align="center">
  <img src="https://imgur.com/EaHND6N.png" title="User Controller" width="100%" height="100%"/>
</p>

### **POST - /api/v1/resetPassword**

**Request:**

```json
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

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **POST - /api/v1/changePassword**

**Request:**

Receives the new password.
Example: /api/v1/changePassword?newPassword=password

**Response:**

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **PUT - /api/v1/user**

**Request:**

```json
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

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **DELETE - /api/v1/user**

**Request:**

Empty. The authenticated user is removed.

**Response:**

```json
{
  "errorCode": 0,
  "errorMessage": "string"
}
```

### **GET - /api/v1/user**

**Request:**

Empty. The authenticated user is returned.

**Response:**

```json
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

### **GET - /api/v1/users**

**Request:**

**Response:**

```json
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
