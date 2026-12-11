# TripJar: Trip Budget Planner

TripJar helps travelers plan a trip and afford it. You set up a trip, get a recommended budget split into categories, save toward it in a savings jar, and track what you actually spend.

Built by team **Hello World** for CS 451 (Fall 2026), sponsored by Commerce Bank.

**Demo and slides:** [Final demo video](https://drive.google.com/file/d/14RzR9qJRlUqw_BYiAeSo3hCDiukCgk2Q/view?usp=drive_link) · [Final presentation](https://canva.link/um6mj793lwsdvy3) · [Final slides (PDF)](https://drive.google.com/file/d/1qbi24KUORVvVdV1nZfCiJ6Sjr8ZRO0Qk/view) · [Prototype demo video](https://drive.google.com/file/d/14DPtVskfwiyqv32vJ7WkRHoxf1GLK4gk/view) · [Prototype presentation](https://canva.link/wo4nir3c0gc3ff5) · [User guide](docs/04-final/HelloWorld_UserGuide.pdf)

## Features

- **Create a trip:** a step-by-step wizard with recommended travel dates, a recommended total budget, and per-category caps (flights, accommodation, food, local transport, activities)
- **Budget:** per-trip summary (total, per person, per night) with a category donut and an expense tracker
- **Savings:** a savings jar for each trip that fills with coins, suggested monthly amounts, savings history, and bank accounts (added manually or through a demo bank connection)
- **Itineraries:** build a day-by-day plan by hand, or answer a short questionnaire and compare AI-generated options
- **Travel search:** flights, hotels, restaurants, and things to do for a trip's destination
- **Shared trips:** invite others to a trip by link, with roles and group savings contributions
- **Account:** sign up and log in with two-factor codes, password reset, notifications, and settings
- **Currency conversion** for trips budgeted in another currency

## Tech stack

| Part | Technology |
|---|---|
| Frontend | React 19, Vite, React Router |
| Backend | Java 21, Spring Boot 4, Spring Data JPA |
| Database | MySQL 8 |
| Outside services (optional) | Claude API (recommendations, itineraries, search), SerpApi (flights and hotels), Unsplash (destination photos), Frankfurter (exchange rates) |

The app runs without any API keys: recommendations fall back to built-in rules, search can use demo data, and exchange rates fall back to fixed demo rates.

## Quick start

You need Git, Java 21, Node.js 22 (or 20.19+), and MySQL 8.

1. **Database:** run `database/schema.sql` in MySQL Workbench (optionally `database/seed.sql` for sample data).
2. **Secrets:** copy `backend/secrets.properties.example` to `backend/secrets.properties` and fill in your MySQL password (and any API keys). This file is never committed.
3. **Backend:**
   ```
   cd backend
   ./mvnw spring-boot:run
   ```
   Runs on http://localhost:8080.
4. **Frontend** (in a second terminal):
   ```
   cd frontend
   npm install
   npm run dev
   ```
   Open http://localhost:5173 and sign up.

For Windows-specific steps, common errors, and how to update an existing database, see the [developer setup guide](docs/developer-setup.md).

## Project structure

```
backend/     Spring Boot API, one package per feature (auth, trip, budget, savings, bank,
             expense, itinerary, search, member, notification, currency, recommendation, ai)
frontend/    React app: pages/, components/, api/ (backend calls), lib/ (helpers), styles/
database/    schema.sql, seed.sql, and updates/ (dated ALTER scripts for existing databases)
docs/        Course deliverables (01-planning, 02-design, 03-testing, 04-final),
             developer and API notes, presentations
```

## Documentation

### Course deliverables

| Phase | Document |
|---|---|
| Planning & requirements | [Project proposal](docs/01-planning/HelloWorld_ProjectProposal.docx) · [Project charter v1.1](docs/01-planning/HelloWorld_ProjectCharter_v1.1.docx) · [Project requirements v1.2](docs/01-planning/HelloWorld_ProjectRequirement_v1.2.docx) · [Project plan v1.1](docs/01-planning/HelloWorld_ProjectPlan_v1.1.docx) |
| Design | [System architecture v1.0](docs/02-design/HelloWorld_SystemArchitecture_v1.0.docx) · [Use case specifications](docs/02-design/HelloWorld_UseCaseSpecifications.docx) · [App UI features](docs/02-design/HelloWorld_TripBudgetPlanner_AppUIFeatures.docx) · [Estimated effort](docs/02-design/HelloWorld_Estimated_Effort.xlsx) |
| Testing | [Test plan v1.0](docs/03-testing/HelloWorld_TestPlan_v1.0.docx) · [Test specification v1.0](docs/03-testing/HelloWorld_TestSpecification_v1.0.docx) · [Test report v1.0](docs/03-testing/HelloWorld_TestReport_v1.0.docx) |
| Final submission | [User guide](docs/04-final/HelloWorld_UserGuide.pdf) · [Presentations and demos](docs/presentations/README.md) |

The demo videos and the final slides PDF are too large for GitHub, so they're linked from Google Drive above.

### Developer notes

| Document | What's in it |
|---|---|
| [Developer setup](docs/developer-setup.md) | Running the project and pushing changes |
| [Project charter](docs/project-charter.md) · [Project proposal](docs/project-proposal.md) · [Use cases](docs/use-case-specifications.md) | Markdown versions, easy to read on GitHub |
| [Trip planning features](docs/trip-planning-features.md) | Create Trip, recommendations, Edit Trip, Budget |
| [Itinerary options API](docs/itinerary-options-api.md) | AI itinerary options |
| [Travel search API](docs/travel-search-api.md) | Flights, hotels, restaurants, activities |
| [Shared trips API](docs/shared-trips-api.md) | Invites, members, roles |
| [Savings and deletion API](docs/savings-and-deletion-api.md) | Savings contributions and deleting trips |
| [Two-factor auth API](docs/two-factor-auth-api.md) | Sign-in codes and password reset |

## Running the tests

```
cd backend
./mvnw test
```

## Team

Hafsa Ahmed, Oh May Ishar, Mahnoor Shahid (team lead), and Hajar Wilkes.

## Contributing

- Pull before you start: `git pull --rebase origin main`
- Write a commit message that says what changed and why.
- Never commit passwords or API keys; they belong in `backend/secrets.properties`.
- Database changes go in `database/schema.sql` **and** a new dated script in `database/updates/`.
- Test your change locally before pushing to `main`.
