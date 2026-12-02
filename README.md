# UK Parliament Bill Amendment Query Website

A web application to query UK Parliament bill amendment data, using a local database to handle API rate limiting.

## Tech Stack

- **Backend**: Node.js 24 + TypeScript + Express + Prisma
- **Frontend**: React + TypeScript + Vite + Tailwind CSS + Recharts
- **Database**: PostgreSQL
- **Hosting**: Railway (Railpack builder): a web service (`railway.toml`) and an incremental-sync cron service (`railway.cron.toml`)

## Quick Start

### Prerequisites

- Node.js 24
- pnpm 10 (`corepack enable` picks up the version pinned in `package.json`)
- PostgreSQL: `docker compose up -d` starts one locally; put its URL in `packages/backend/.env` (see `.env.example`)

### Setup

1. **Install dependencies and set up database:**

```bash
chmod +x scripts/setup.sh
./scripts/setup.sh
```

Or manually:

```bash
# Use the pinned pnpm
corepack enable

# Install dependencies
pnpm install

# Generate Prisma client and create database
pnpm db:generate
pnpm --filter @bill-data-app/backend run db:push

# Build shared types
pnpm --filter @bill-data-app/shared run build
```

2. **Run initial data sync:**

```bash
pnpm sync
```

This fetches data from the UK Parliament APIs for the last 3 sessions. It may take 10-30 minutes depending on the amount of data.

3. **Start development servers:**

```bash
pnpm dev
```

- Frontend: http://localhost:5173
- Backend API: http://localhost:3001

## Project Structure

```
billDataApp/
├── packages/
│   ├── shared/          # Shared TypeScript types
│   ├── backend/         # Express API + Prisma + Sync jobs
│   │   ├── prisma/schema.prisma
│   │   └── src/
│   │       ├── routes/      # API endpoints
│   │       ├── services/    # Database service
│   │       ├── sync/        # Sync job logic
│   │       └── parliament-api/  # Rate-limited API client
│   └── frontend/        # React + Vite
│       └── src/
│           ├── pages/       # Page components
│           ├── components/  # Reusable components
│           └── api/         # API client
└── scripts/             # Setup scripts
```

## API Endpoints

### Amendments
- `GET /api/v1/amendments` - Search amendments
  - Query params: `memberId`, `billId`, `sessionId`, `decision`, `skip`, `take`
- `GET /api/v1/amendments/stats` - Amendment statistics
  - Query params: `groupBy` (bill|decision|member|stage), `sessionId`, `memberId`

### Bills
- `GET /api/v1/bills` - List bills
  - Query params: `sessionId`, `activeOnly`, `skip`, `take`
- `GET /api/v1/bills/:id` - Bill details with stages
- `GET /api/v1/bills/:id/stages/:stageId/amendments` - Amendments for a stage

### Members
- `GET /api/v1/members/search` - Search members by name
  - Query params: `q`, `house`, `take`
- `GET /api/v1/members/:id` - Member details with amendment stats

### Other
- `GET /api/v1/sessions` - List parliamentary sessions
- `GET /api/v1/sync/status` - Sync job status and database stats

## Features

### Amendment Search
- Search by member/sponsor with autocomplete
- Filter by session, bill, and decision status
- Paginated results table
- CSV export

### Statistics
- Group amendments by bill, decision, stage, or member
- Bar charts and pie charts
- Filter by session and member

### Bills List
- Browse active bills by session
- View amendment counts per bill

### Member Profile
- View member details and party
- Decision breakdown pie chart
- Recent amendments list

## Sync Job

The sync job:

1. Fetches bills for the last 3 sessions
2. Fetches all bills regardless of status (including withdrawn, defeated, and enacted)
3. Fetches all stages for each bill
4. Fetches amendments for each stage
5. Stores sponsor/member details

**Rate limiting**: 5 requests/second with exponential backoff on 429 responses.

### Running Sync

```bash
# Full sync (all data)
pnpm sync

# Or from the backend package
pnpm --filter @bill-data-app/backend run sync
```

## Dependencies and security

- `pnpm-workspace.yaml` sets the supply-chain policy: only allowlisted packages may run install scripts, versions published in the last 3 days aren't installed, packages whose publishing trust drops are refused, and transitive dependencies must come from the registry. Exceptions there are listed with the reason and the date they were reviewed.
- Dependabot opens weekly update PRs, and CI (`.github/workflows/ci.yml`) builds each one and audits production dependencies.
- Run `pnpm audit` to check for known vulnerabilities locally.

## Data Sources

- [UK Parliament Bills API](https://bills-api.parliament.uk/)
- [UK Parliament Members API](https://members-api.parliament.uk/)
