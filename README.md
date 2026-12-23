# CleanStreets

A web app that helps neighbors find streets and bike lanes that need cleaning, request cleanups, and share the cleaning they have done.

> **Status:** Planning. The setup steps below describe the intended project layout and will work once the app is scaffolded.

## Planned features

- Map of streets the city cleans regularly
- Heatmap of streets that have gone longest without a cleanup
- Bike lane filter, ranked by time since last sweep
- Public or anonymous cleanup reports
- Cleaning requests visible to all users

See [docs/requirements.md](docs/requirements.md) for details.

## Tech stack

| Layer | Technology |
|---|---|
| Front end | React, TypeScript, Vite |
| Map | Leaflet (react-leaflet), OpenStreetMap data |
| Backend | Supabase (PostgreSQL, PostGIS, Auth, Storage, Edge Functions) |

## Project structure

```
cleanstreets/
├── web/                 # React front end
├── supabase/            # Database migrations, functions, seed data
├── docs/                # Requirements and decisions
├── .env.example         # Required settings
└── README.md
```

## Getting started

### Prerequisites

- Node.js (current LTS release)
- Docker Desktop or another compatible container runtime, for running Supabase locally

### Setup

```bash
git clone <repository-url>
cd cleanstreets

# Start the local backend
npx supabase start

# Configure the front end
cp .env.example web/.env.local

# Run the front end
cd web
npm install
npm run dev
```

Copy the API URL and publishable key printed by `supabase start` into `web/.env.local`.

### Settings

| Name | Description |
|---|---|
| `VITE_SUPABASE_URL` | Supabase API URL |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | Public key used by the browser |
| `VITE_TILE_URL` | Map tile URL template |

Anything starting with `VITE_` is visible in the browser, so never put secret keys in these settings.

## Database changes

```bash
npx supabase migration new <name>   # create a migration
npx supabase db reset               # rebuild the local database and load seed data
```

`db reset` erases local data. Make all schema changes through migrations.

## Contributing

1. Create a branch from `main`.
2. Make your change, including any migration.
3. Open a pull request and describe what you tested.

## Map data

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). If using the public OpenStreetMap tile server, follow its [tile usage policy](https://operations.osmfoundation.org/policies/tiles/).

## License

To be decided.
