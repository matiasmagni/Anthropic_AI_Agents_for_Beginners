Lab 1.1 — Plain call vs. agent: the gap on paper

**Task:** "Plan a three-day trip to a city I have never visited."

### 1. The plain-call ceiling
A single model call could draft a plausible three-day itinerary for a popular destination, grouping classic landmarks by neighborhood, suggesting logical pacing, and offering a few backup cities in case you have already visited the first choice. However, it could not confirm which cities you have actually been to, nor could it verify current opening hours, ticket prices, renovation closures, seasonal transit disruptions, live flight or hotel availability, or any entry-rule changes made after its training cutoff.

### 2. The missing-facts inventory
* **Cities already visited and home airport:** *Private to you* — required to guarantee the destination is new and to build realistic travel routes.
* **Travel dates, party size, budget, and luggage/cabin preferences:** *Private to you* — constraints that determine whether an option is actually feasible.
* **Live flight and lodging availability and prices:** *Changing constantly* — fares and room inventory shift continuously.
* **Attraction opening hours, renovation closures, and local transit or weather alerts:** *Changing constantly* — schedules and disruptions update day to day.
* **Current visa, entry, and tourist-tax rules:** *After the training cutoff / changing constantly* — government policies can change after training.

### 3. The tool list
* `get_travel_profile(user_id)` — returns previously visited cities, home airport, and saved travel preferences.
* `search_flights(origin, destination, date_range, passengers, cabin, bags)` — returns available routes, schedules, and current fares.
* `search_lodging(destination, check_in, check_out, guests, budget)` — returns available accommodations and total prices.
* `get_place_status(place_ids, date)` — returns live opening hours, closures, and booking requirements for attractions.
* `get_entry_requirements(origin_country, destination_country, travel_date)` — returns current visa, entry, and local tax rules.

### 4. The loop sketch
1. **First step:** Call `get_travel_profile(user_id)` to see the user's visited cities and home airport, and ask the user only for any missing hard constraints (dates, budget, party size, luggage/cabin needs).
2. **Deciding the next step:** Pick an unvisited candidate city and check `search_flights` and `get_entry_requirements`. Inspect the results: if there are no viable flights within budget or entry requirements block the trip, drop that city and loop back to choose another unvisited destination. Once a city passes, call `search_lodging` and `get_place_status` for the planned dates. If a key attraction is closed on a given day, swap the day order or substitute another open stop.
3. **Stop condition:** Stop once all three days contain verified, non-conflicting stops grounded in tool outputs, costs fit the stated constraints (or any unverified detail is explicitly flagged), and the complete itinerary is ready for user approval—without executing any booking or payment automatically.

**Could you have written the full sequence of steps in advance?** Partially, not completely. A deterministic workflow handles the happy-path lookup sequence well, but handling real-world conflicts (sold-out flights, renovation closures, or pivoting to a different unvisited city mid-plan) requires conditional branching based on tool outputs, which is where a bounded agent loop fits better than a rigid script.

---

An agent adds real value here by reconciling shifting real-world constraints (like closures, sold-out dates, and unvisited-city fallbacks) into a coherent plan without forcing you to cross-check everything manually. At the same time, it introduces risks a plain call does not have: stale or manipulated external tool outputs (including prompt injection), and potential financial or privacy harm if the agent is ever given write access to bookings or payments.
