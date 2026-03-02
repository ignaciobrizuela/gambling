# Domain Model

## Core Entities

### User
The primary actor in the system.
- **Attributes**: `id`, `name`, `email`, `weekly_credits`, `total_points`.
- **Relationships**: Places multiple `Bets`, performs multiple `RewardRedemptions`.

### Race
A scheduled competitive event involving multiple horses.
- **Attributes**: `id`, `name`, `scheduled_at`, `status` (pending, settled, cancelled).
- **Relationships**: Contains multiple `Horses`. One winning `Horse` after settlement. Associated with many `Bets`.

### Horse
A participant in a race.
- **Attributes**: `id`, `name`, `odds_multiplier`.
- **Relationships**: Belongs to one `Race`.

### Bet
A user's stake on a specific horse within a race.
- **Attributes**: `id`, `amount` (in credits), `placed_at`.
- **Relationships**: Linked to one `User`, one `Race`, and one `Horse`.

### Reward
A redeemable item or privilege.
- **Attributes**: `id`, `name`, `description`, `point_cost`.
- **Relationships**: Can be redeemed multiple times by different users.

### RewardRedemption
A record of a reward being claimed by a user.
- **Attributes**: `id`, `redeemed_at`.
- **Relationships**: Links one `User` to one `Reward`.

## Domain Constraints & Rules

### Weekly Credit Reset
- Every Monday at 00:00, `weekly_credits` are reset to a fixed base amount.
- The base amount is calculated to allow at least one minimum bet per weekday.

### Betting Rules
- Users can bet any amount up to their current `weekly_credits` balance.
- Once a race status is no longer "pending", no more bets can be placed.

### Settlement & Points
- Points are awarded *only* when a race is settled and the user's bet was on the winning horse.
- Awarded points = `bet_amount` * `horse_odds_multiplier`.

### Rewards
- Redemptions are permanent once confirmed.
- A user must have `total_points` >= `reward.point_cost` to redeem.

## Relationships Diagram

```mermaid
erDiagram
    USER ||--o{ BET : places
    USER ||--o{ REWARD_REDEMPTION : performs
    RACE ||--|{ HORSE : contains
    RACE ||--o{ BET : has
    HORSE ||--o{ BET : chosen_by
    REWARD ||--o{ REWARD_REDEMPTION : is_redeemed
```
