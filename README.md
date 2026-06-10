# NBA API

A RESTful API for managing NBA teams and players built with Express.js.

## Features

- Retrieve all teams and players
- Get specific team or player by ID
- Get all players for a specific team
- Create new players
- Update player information
- Delete players
- Health check endpoint

## Local Setup

### Prerequisites
- Node.js 18+
- npm or yarn

### Installation

```bash
npm install
```

### Running Locally

```bash
npm start
```

The server will run on `http://localhost:3000`

For development with auto-reload:

```bash
npm run dev
```

## API Endpoints

### Teams
- `GET /api/teams` - Get all teams
- `GET /api/teams/:id` - Get team by ID

### Players
- `GET /api/players` - Get all players
- `GET /api/players/:id` - Get player by ID
- `GET /api/teams/:teamId/players` - Get players by team
- `POST /api/players` - Create new player
- `PUT /api/players/:id` - Update player
- `DELETE /api/players/:id` - Delete player

### Health
- `GET /health` - Server status

## Deployment to Zeabur

### Step 1: Repository Ready ✅
Your repository is already set up with all necessary files!

### Step 2: Connect to Zeabur

1. Go to [zeabur.com](https://zeabur.com)
2. Sign in with your GitHub account
3. Click "New Project"
4. Select "Deploy from GitHub"
5. Select the `mplandau/nba-api` repository
6. Click "Deploy"

Zeabur will automatically:
- Detect the Node.js application
- Build the Docker image
- Deploy the service
- Assign a public URL

### Step 3: Access Your API

Your API will be available at the Zeabur-assigned URL shown in your project dashboard.

Example:
```bash
curl https://nba-api-<random>.zeabur.app/api/teams
```

## Environment Variables

- `PORT` - Port to run the server on (default: 3000, set by Zeabur)

## Sample Data

The API comes with sample data for:
- 5 NBA teams (Lakers, Celtics, Warriors, Heat, Bulls)
- 7 NBA players with team associations

## Monitoring on Zeabur

- View logs in the Zeabur dashboard
- Monitor resource usage (CPU, Memory)
- Check deployment status and history
- Enable auto-redeploy on push

## License

ISC
