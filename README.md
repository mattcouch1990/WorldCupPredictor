# World Cup Predictor

A multi-user prediction game I built for friends and family to follow the 2026 FIFA World Cup (11 June to 19 July 2026). Players predicted every group-stage score and the teams reaching each knockout round, then climbed a live leaderboard as the real tournament played out.

Note: Site now taken down

## Why I built it

I wanted a simple way to make every match matter for a group of people who wouldn't normally follow the same games. It ended up with family rivalries, and players on three continents. Running it live with real users taught me more than any tutorial would have.

## Features

- Email and passcode login, with passcodes issued by an admin
- Predict the score of every group-stage match, with live group tables
- Predict the teams reaching each knockout round on an interactive bracket that fills in from your group predictions
- Predictions lock automatically at set times, with admin overrides
- Live leaderboard that updates as real results are entered
- Admin panel for results, lock control, users, scores and the top goalscorer
- Mobile-first design

## Scoring

| Prediction | Points |
|---|---|
| Group match: exact score | 3 |
| Group match: correct result, wrong score | 1 |
| Team reaching the Round of 32 / Round of 16 / Quarter-final / Semi-final | 4 / 8 / 16 / 32 |
| Finalist | 64 |
| Third place | 50 |
| Winner | 150 |
| Top goalscorer | 100 |

The tiebreaker is the closest prediction of total tournament goals. Group tables follow FIFA tiebreaker rules: points, head-to-head, goal difference, goals scored, fair play, then FIFA ranking. All scoring logic lives in `backend/scoring.py` and is covered by tests.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite, Tailwind CSS |
| Backend | FastAPI (Python 3.12), async SQLAlchemy 2.0 |
| Database | SQLite |
| Auth | bcrypt-hashed passcodes, JWT |
| Deployment | Docker Compose, nginx, Certbot, Hetzner VPS |

## Project structure

```
backend/     FastAPI app: routers, models, scoring logic, tests
frontend/    React app: pages, components, bracket and group-table logic
scripts/     Server setup and deploy scripts
```

## Running it locally

```bash
# Backend
cd backend
cp .env.example .env      # then set SECRET_KEY and ADMIN_PASSWORD
pip install -r requirements.txt
uvicorn backend.main:app --reload

# Frontend
cd frontend
npm install
npm run dev

# Tests
cd backend && pytest
```

Adjust the commands to match your setup if they differ. See `README-deployment.md` for the full production deployment guide.

## What I learned

- Tournament rules such as tiebreakers and best third-placed teams have many edge cases, so scoring needed proper tests
- The gap between a working dev setup and a production deployment is bigger than expected
- Users engage far more when there is a leaderboard

## What I'd do differently

- Automatically read scores from web
- Keep daily history of score standings for analysis
- Create app version and direct messaging options

Built using Claude Code

<img width="1392" height="498" alt="image" src="https://github.com/user-attachments/assets/ceb47ddb-31f0-481f-90f4-d34368dc0997" />
Leaderboard example

## Licence

MIT. See [LICENSE](LICENSE).
