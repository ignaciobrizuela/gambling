# Backend Architecture

## Tech Stack
- **Runtime**: Node.js
- **Database**: PostgreSQL
- **ORM**: Prisma (or SQL migrations)
- **Containerization**: Docker & Docker Compose

## Main Services

### Auth Service
- Handles user login and session management.
- Internal-only authentication (likely simplified for initial version).

### Betting Service
- Manages placing and retrieving bets.
- Ensures credits are deducted correctly and constraints are met.

### Race Service
- Handles CRUD operations for races and horses.
- Manages race status transitions (Pending -> Settled).

### Reward Service
- Manages reward definitions and the redemption process.
- Validates point balances before redemption.

## Database Schema (High-Level)

### Users
- `id` (UUID), `email` (String), `credits` (Int), `points` (Int)

### Races
- `id` (UUID), `name` (String), `scheduled_at` (DateTime), `status` (Enum: pending, settled, cancelled), `winner_id` (FK -> Horse)

### Horses
- `id` (UUID), `race_id` (FK -> Race), `name` (String), `odds` (Float)

### Bets
- `id` (UUID), `user_id` (FK -> User), `race_id` (FK -> Race), `horse_id` (FK -> Horse), `amount` (Int)

### Rewards
- `id` (UUID), `name` (String), `description` (Text), `cost` (Int)

### Redemptions
- `id` (UUID), `user_id` (FK -> User), `reward_id` (FK -> Reward), `redeemed_at` (DateTime)

## Background Jobs
### Weekly Credit Reset
- **Frequency**: Every Monday at 00:00.
- **Action**: Iterates through all users and updates `credits` to the base amount (e.g., 500).
- **Implementation**: Likely a cron job or a scheduled script within the Node.js process.
