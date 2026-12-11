# Trip planning features

How trip creation, recommendations, editing, and the Budget and Savings pages fit together, and where the code lives.

## Page map

| Page | Route | What it's for |
|---|---|---|
| Create Trip | `/create-trip` | Step-by-step wizard for **new** trips, with date and budget recommendations |
| My Trips | `/trips` | Upcoming and past trips. Each card links to **Budget** and **Edit details** |
| Edit Trip | `/trips/:tripId/edit` | Edit one trip. `?tab=details` (name, destination, dates, travelers, delete) or `?tab=budget` (total, currency, category caps) |
| Budget | `/budget-planner`, `/budget-planner/:tripId` | One trip's budget: key numbers, category envelopes and expenses. With no trip ID it opens the next upcoming trip |
| Savings | `/savings-planner` | Savings for every upcoming trip: total saved, bank accounts, one jar per trip, and recent contributions |

---

## 1. Create Trip wizard

`frontend/src/pages/CreateTrip.jsx`, `frontend/src/styles/CreateTrip.css`

| Step | What happens |
|---|---|
| 1. Destination | Free text, or one of the "Popular right now" chips |
| 2. Travel timing | **I have set dates**, or let the app pick: **Recommend the best time** / **Find the cheapest time** take a travel window and a number of nights, then show recommended dates with a reason |
| 3. Travelers | Number of travelers and an optional trip name |
| 4. Trade-offs | Budget hotels, shared rooms, low-cost meals, long layovers, etc. These lower the budget estimate |
| 5. Total budget | Recommended total with Lean / Recommended / Comfortable presets and a per-category breakdown. Changing the currency recalculates it. Choose **Use the recommended split** or **I'll split it myself** |
| 6. Category caps | Edit each category (prefilled, or empty for a manual split) with a live breakdown on the right. It won't save while the caps add up to more than the total |

Saving creates the trip and its budget, then opens the trip on the Budget & Savings page.

## 2. Recommendation engine

`backend/.../recommendation/`

| File | What it does |
|---|---|
| `RecommendationController.java` | `POST /api/recommendations/timing` and `POST /api/recommendations/budget` (login required, nothing is saved) |
| `RecommendationProvider.java` | The interface both providers implement |
| `AiRecommendationProvider.java` | The default (`@Primary`): asks Claude through `ai/AnthropicClient.java`, and falls back to the rule-based provider when no API key is set or the call fails |
| `RuleBasedRecommendationProvider.java` | Fixed rules, no external calls |
| `DestinationProfiles.java` | Seasons and cost levels for Japan, Portugal, Colorado, Morocco, Paris, London and New York, plus an average fallback |
| `dto/*.java` | Request and response records |

- **Timing:** picks dates in the destination's best season (or low season for "cheapest", preferring Tuesday or Wednesday departures).
- **Budget:** estimates flights, accommodation, food, local transport and activities from travelers, nights, season and trade-offs, leaving about 10% unallocated as a buffer.
- Other currencies are converted with live rates from Frankfurter (`backend/.../currency/`), with fixed demo rates as the fallback.

Frontend helpers: `frontend/src/lib/budgetSuggestions.js` fits recommended caps to the user's total (with a local fallback if the recommendation can't load). `frontend/src/lib/budgetCategories.js` holds category icons and descriptions.

## 3. Edit Trip page

`frontend/src/pages/EditTrip.jsx`, `frontend/src/styles/EditTrip.css`

- **Trip details tab:** name, destination, dates, travelers, and **Delete trip**.
- **Budget tab:** total, currency, and an editable cap per category with a live breakdown (planned, unallocated buffer, or over budget). **✦ Suggest caps** fills the caps from the recommendation engine, scaled to the total. Nothing saves until **Save budget**.
- **Switch trip** (top right) jumps between trips.
- An orange dot on a tab means unsaved changes, and the page asks before you leave with unsaved changes.

## 4. Budget and Savings pages

**Budget:** `frontend/src/pages/BudgetPlanner.jsx`, `frontend/src/styles/BudgetPages.css`

- Trips appear as tabs along the top. Inside, a strip of key numbers (total, per person, per night), the category envelopes as the main view, and the trip's expenses compared with its caps.
- **Adjust caps** opens the Budget tab of Edit Trip.

**Savings:** `frontend/src/pages/SavingsPlanner.jsx`, `frontend/src/styles/BudgetPages.css`

- Top: total saved with a chart over time, next to the bank account card.
- Middle: one glass jar per trip that fills with coins as you save, with a suggested monthly amount. `/savings-planner?trip=12` highlights one jar.
- Bottom: recent contributions. Forms open in a dialog.
- Shared trips: each member who can save has their own jar (an equal share of the goal unless they set their own target), and the trip jar adds them together. Other members' jars are private; only the trip total is shown.

### Savings backend

`backend/.../savings/`, using the `savings_goals` and `transactions` tables.

| Method | Path | What it does |
|---|---|---|
| GET | `/api/budget-overview` | Every trip with its budget total and savings progress |
| GET | `/api/trips/{id}/savings` | The trip's goal, progress and contributions (404 if none) |
| PUT | `/api/trips/{id}/savings` | Create or update the goal: `{ targetAmount, targetDate, initialSavedAmount?, plannedMonthlyContribution? }` |
| POST | `/api/trips/{id}/savings/contributions` | Log savings: `{ amount, date?, description?, bankAccountId? }` |
| PUT | `/api/trips/{id}/savings/my-jar` | Set your own target on a shared trip |
| GET | `/api/trips/{id}/savings/contributions` | List contributions |
| DELETE | `/api/trips/{id}/savings/contributions/{cid}` | Remove a contribution |

Contributions are simulated, not real bank transfers. A linked `bankAccountId` must belong to the same user. Deleting a trip also deletes its savings goal, contributions and expenses (`ON DELETE CASCADE` in `schema.sql`).

---

## Known gaps

- **Timing preference and trade-offs aren't stored.** The wizard sends `timingPreference` and `tradeOffs`, but the `trips` table has no columns for them yet, so the backend ignores them.
- **Flexible dates still save a date range.** "Recommend the best time" and "Find the cheapest time" save the recommended dates as the trip's start and end dates, because `start_date` and `end_date` are required.

## Try it

1. Create a trip: Kyoto, Japan → **Recommend the best time** → a window like Nov 2026 – Jun 2027, 6 nights. Dates appear with a reason.
2. Switch to **Find the cheapest time**: it picks a low-season Tuesday or Wednesday departure.
3. On the budget step, change the currency and the estimate recalculates. Pick **I'll split it myself** and fill in a few categories.
4. Save. You land on the Budget page for that trip.
5. Open **Savings**, set a goal for the trip, then add savings. The trip's jar fills up.
6. On My Trips, **Edit details** opens the Edit Trip page. Deleting a trip that has savings works.