# Horse-Race Betting Game

Welcome to the internal horse-race betting game project. This project is managed by an Orchestrator agent and three specialized agents.

## Project Structure
- `horse-race-frontend/`: React + Vite SPA
- `horse-race-backend/`: Node.js API + PostgreSQL
- `docs/`: DDD Documentation

## How to Run the Project

### 1. Infrastructure (Database)
The project uses PostgreSQL 15. Start the database using Docker Compose:
```bash
cd horse-race-backend
docker-compose up -d
```

### 2. Backend Setup
Initialize the database schema and start the API:
```bash
cd horse-race-backend
npm install
npx prisma generate
npx prisma migrate dev --name init
npm run dev
```
The API will be available at `http://localhost:3001`.

### 3. Frontend Setup
Start the React development server:
```bash
cd horse-race-frontend
npm install
npm run dev
```
The App will be available at `http://localhost:5173`.

## Management
- **Orchestrator Status**: [ORCHESTRATOR_STATUS.md](file:///Users/ibrizuela/Documents/ai/gambling/ORCHESTRATOR_STATUS.md)
- **Documentation**: [docs/overview.md](file:///Users/ibrizuela/Documents/ai/gambling/docs/overview.md)
- **Phase 1-4 Walkthrough**: [walkthrough.md](file:///Users/ibrizuela/.gemini/antigravity/brain/d964556b-220f-442d-8dbd-9979f175b0e7/walkthrough.md)
## Deployment

### Vercel (Frontend)
The frontend is configured for easy deployment on Vercel. 

1. **Import** the repository to Vercel.
2. **Framework Preset**: Vite.
3. **Root Directory**: `horse-race-frontend`.
4. **Environment Variables**:
   - `VITE_API_BASE_URL`: Your deployed backend URL (e.g., `https://api.yourgame.com/api`).

The [`vercel.json`](file:///Users/ibrizuela/Documents/ai/gambling/horse-race-frontend/vercel.json) file handles SPA routing automatically.
