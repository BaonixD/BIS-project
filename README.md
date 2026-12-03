# TulparTaxi

| Course information | Details |
| --- | --- |
| Course | Basics of Information Systems |
| Lecture | Thursday, 08:00-11:00 |
| Group | 13 |
| Team | TulparTaxi |

TulparTaxi is a taxi application for Almaty. We developed it for the Basics of Information Systems course.

Passengers select a route and compare four tariffs. Drivers receive ride offers and manage accepted rides. An administrator reviews driver documents and manages accounts.

The application includes arrival estimates, Google sign-in, an AI support chat, and ride achievements. The interface supports Russian, Kazakh, and English.

Kaspi payment is simulated for this course project.

See the [feature guide](docs/service-expansion.md) for more information.

## Component status

| Component | Status | Implementation |
| --- | --- | --- |
| 5+ functions | Works | Ride ordering, tariff selection, driver assignment, ride tracking, ratings, document review, and support. |
| Multi-language | Works | Russian, Kazakh, and English interfaces with a saved language selection. |
| Search | Works | Address search for passengers and search filters for administrators. |
| Admin panel | Works | Driver approval, document review, account management, and ride lists. |

## Team

| Student ID | GitHub |
| --- | --- |
| 24B031916 | [ngzaaruu](https://github.com/ngzaaruu) |
| 24B031647 | [BaonixD](https://github.com/BaonixD) |
| 24B031694 | [W1dyy](https://github.com/W1dyy) |
| 24B031635 | [enlikaman](https://github.com/enlikaman) |
| 24B032174 | [aknurabdimalik](https://github.com/aknurabdimalik) |

## Before you start

Install these tools before the first setup.

- [uv](https://docs.astral.sh/uv/) for Python
- [Node.js](https://nodejs.org/) 20 or newer
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) for the local OSRM route server
- [osmium-tool](https://osmcode.org/osmium-tool/): `brew install osmium-tool` on a Mac

## Run it

Clone the repository and open its folder in a terminal. The route setup downloads map data for Kazakhstan and extracts the Almaty area.

**1. Set up the backend**

```bash
cp .env.example .env
uv sync
uv run alembic upgrade head
DEMO_PASSWORD=change-me-please uv run python scripts/seed.py
```

**2. Start the route server**

```bash
scripts/osrm_prepare.sh
docker compose -f infra/osrm/docker-compose.yml up -d
```

**3. Start the backend**

```bash
uv run uvicorn --factory taxi_service.main:create_app --port 8000
```

**4. Start the website** (in a second terminal)

```bash
cd frontend
npm ci
npm run dev
```

Now open <http://localhost:5173>.

For later runs, start Docker Desktop and the OSRM container. Then complete steps 3 and 4.

## Try a ride

Log in with one of the demo accounts. The password is the one you set in step 1.

| Who | Username |
| --- | --- |
| Passenger | `demo_passenger_1` |
| Driver | `demo_driver_1` |
| Admin | `demo_admin` |

Use two browser windows to demonstrate a ride.

1. Open a private window. Log in as `demo_driver_1` and go online.
2. In the other window, log in as `demo_passenger_1`. Select a destination and the Economy tariff. Order the ride.
3. Accept the order in the driver window. Complete each ride stage.

Select a language on the sign-in page, in your profile, or in the desktop header. The application saves your selection.

The interface supports phone and desktop screens.

Add a Kaspi link to `.env` to enable the Kaspi option. Add a Google client ID to enable Google sign-in.

## Deploy

The Dokploy deployment uses one Docker image for the frontend and API. A volume stores the SQLite database.

See the [deployment guide](docs/deploy-dokploy.md) in Russian.

## More

See the [developer guide](docs/development.md) for technical details in Russian.

Mapbox provides route estimates with available traffic information. See the [integration plan](docs/plans/mapbox-eta.md) and [API verification report](docs/reports/mapbox-eta.md).
