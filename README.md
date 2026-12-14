# Medispatch

A symptom-to-hospital recommender that ranks nearby hospitals by how quickly a patient can reach appropriate care, not just by distance.

> **Disclaimer:** Medispatch is a decision-support prototype, not a diagnostic tool. In an emergency, call 108 immediately.

## Problem

Patients and caregivers often go to the nearest hospital, only to find it lacks the right specialty, facility, or capacity. The time lost getting redirected can affect outcomes. Medispatch recommends hospitals based on the patient's need, travel time, and hospital capability.

## What it does

1. Takes the patient's location (automatic or manual) and symptom or condition.
2. Fetches hospitals within about 20 km (Bhubaneswar and Cuttack).
3. Matches the condition to the required specialty and facilities.
4. Ranks hospitals with a transparent weighted score (travel time, capability match, capacity, optional ratings).
5. Displays the top 3 routes on a color-coded map, with click-through to any hospital.

## Architecture

```
Frontend (map + input)  -->  FastAPI backend  -->  Routing (GraphHopper)
                                  |
                  Scoring / triage / ML services
                                  |
              PostgreSQL + PostGIS  <--  Hospital data pipeline (scraper/)
```

Deployed on AWS (EC2, RDS, S3) with Docker and GitHub Actions CI/CD.

## Tech stack

- **Backend:** Python, FastAPI (Java services where suited, e.g. routing)
- **Data:** OpenStreetMap/Overpass, BeautifulSoup/Scrapy, PostgreSQL + PostGIS
- **Routing:** GraphHopper (OpenStreetMap data)
- **Frontend:** React/HTML, Leaflet
- **Cloud and DevOps:** AWS, Docker, GitHub Actions, Lambda + EventBridge, CloudWatch

## Repository structure

```
backend/    # FastAPI app, scoring, triage
scraper/    # hospital data pipeline
ml/         # models and experiments
frontend/   # map UI
infra/      # Docker, AWS, CI/CD configs
docs/       # data sources, design notes, paper drafts
```

## Getting started

```bash
git clone <repo-url>
cd medispatch
docker compose up        # starts backend, database, GraphHopper
```

Each folder has its own README with setup details.

## MVP scope

- [x] Planning and team roles
- [ ] Hospital dataset (about 30 hospitals, verified)
- [ ] Routing with GraphHopper
- [ ] Symptom-to-specialty mapping
- [ ] Scoring and ranking API
- [ ] Map UI with top 3 routes
- [ ] Cloud deployment

**Later:** reviews, onboarding quiz, live traffic, live tracking.

## Known limitations

- Live bed availability is not publicly available, so capacity is simulated.
- Traffic is modeled with time-of-day factors, not live feeds.
- Hospital data covers only the Bhubaneswar-Cuttack area.

## Team

Vagisha, Rajashmita, Mohak, Aryan, Sneha, Soroshi

## Data sources

OpenStreetMap, hospital websites, government health directories. See `docs/data_sources.md`.
