# API Contract

## Authentication

### POST `/api/auth/login`
Authenticates a user.
- **Request Body**:
  ```json
  {
    "email": "string",
    "password": "string"
  }
  ```
- **Response (200 OK)**:
  ```json
  {
    "token": "string",
    "user": { "id": "uuid", "name": "string", "credits": 500, "points": 0 }
  }
  ```

---

## Races

### GET `/api/races/today`
Retrieves races scheduled for today.
- **Response (200 OK)**:
  ```json
  [
    {
      "id": "uuid",
      "name": "string",
      "date": "ISO8601",
      "status": "pending|settled",
      "horses": [
        { "id": "uuid", "name": "string", "oddsMultiplier": 2.5 }
      ]
    }
  ]
  ```

---

## Bets

### POST `/api/bets`
Places a new bet.
- **Request Body**:
  ```json
  {
    "raceId": "uuid",
    "horseId": "uuid",
    "creditsBet": 100
  }
  ```
- **Response (201 Created)**:
  ```json
  {
    "id": "uuid",
    "userId": "uuid",
    "raceId": "uuid",
    "horseId": "uuid",
    "creditsBet": 100,
    "placedAt": "ISO8601"
  }
  ```
- **Errors**:
  - `400 Bad Request`: Insufficient credits or race is no longer pending.

### GET `/api/bets/me`
Retrieves the current user's betting history.
- **Response (200 OK)**: List of bet objects.

---

## Rewards

### GET `/api/rewards`
Lists all available meta-rewards.
- **Response (200 OK)**:
  ```json
  [
    {
      "id": "uuid",
      "name": "string",
      "description": "string",
      "cost": 1000
    }
  ]
  ```

### POST `/api/rewards/redeem`
Redeems points for a reward.
- **Request Body**:
  ```json
  {
    "rewardId": "uuid"
  }
  ```
- **Response (201 Created)**:
  ```json
  {
    "id": "uuid",
    "rewardId": "uuid",
    "redeemedAt": "ISO8601"
  }
  ```
- **Errors**:
  - `400 Bad Request`: Insufficient points.

---

## Admin Endpoints

### POST `/api/admin/races`
Creates a new race (with horses).

### POST `/api/admin/races/:raceId/settle`
Sets the winner and triggers point allocation.
- **Request Body**:
  ```json
  {
    "winnerHorseId": "uuid"
  }
  ```
- **Response (200 OK)**: Success message.
