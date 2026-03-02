# Frontend Architecture

## Tech Stack
- **Framework**: React 19
- **Build Tool**: Vite
- **Styling**: Vanilla CSS (Tailwind if requested)
- **State Management**: Zustand or React Context
- **Routing**: React Router

## App Structure
The frontend is a Single Page Application (SPA) that communicates with the Backend via a REST API.

### Core Routes
- `/`: Dashboard showing the next/current race and user's credit/point balance.
- `/bet/:raceId`: Detailed view of a race to place a bet.
- `/rewards`: Marketplace to view and redeem rewards.
- `/history`: Personal history of bets and redemptions.
- `/admin/races`: (Admin only) Create and manage races.
- `/admin/settle`: (Admin only) Settle finished races.

### Key Components
- **Dashboard**: High-level summary of game state.
- **RaceCard**: Displays horse details, odds, and a betting input.
- **RewardItem**: Displays reward details and a "Redeem" button.
- **BalanceHeader**: Persistent header showing current Credits and Points.

### API Integration
- Uses standard `fetch` or `axios`.
- Services layer to encapsulate API calls (e.g., `bets.service.ts`, `races.service.ts`).
