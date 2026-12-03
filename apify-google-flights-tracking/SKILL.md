---
name: apify-google-flights-tracking
description: Build your own fare history for google flights tracking with the Apify Google Flights API Actor (johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search). Save one route and one pair of travel dates as a task, run it on a schedule, and every run returns the current fares for that trip with price, currency, airlines, stops, duration, departure and arrival times and flight numbers, so successive runs accumulate into a price record you own and can query. This is the data layer under a price-alert product, not the alerting itself. The Actor takes a snapshot, keeps no history and sends no notifications, so the repeated observation is yours to store and the notify rule is yours to write against your own earlier readings. Use when the user wants flight price tracking for a specific route, airfare monitoring on a schedule, a fare log for chosen dates, or the source feed behind flight price alerts. Pay per page of results, MCP-ready for Claude and other AI agents.
author: John Cole
author_url: https://github.com/johnisanerd
license: MIT
metadata:
  version: "2.0"
  keywords: "google flights tracking, flight price tracking, airfare monitoring, fare history, flight price alerts, google flights, apify"
---

# Google Flights Tracking: Your Own Fare History for the Routes You Name

Save a route and its travel dates as a task, schedule it, store the rows, and you own a fare record for exactly the trip you care about.

## When to use this skill

- The user wants "flight price tracking" for a route they have already picked.
- They are building a price-alert product and need a source feed to sit under it.
- They want a fare log for fixed travel dates, to see how the price moves as departure gets closer.
- They want to watch several routes, each on its own schedule.

Not for: a one-off fare lookup or a date comparison (use the companion apify-flight-price-api skill), finding cheap destinations when no route is chosen, fare forecasts, or booking. See `references/actor-index.md`.

## What this does and does not do

An alert is two pieces: a repeated observation, and a rule about when to notify. This Actor is the observation half. It returns a snapshot each run, keeps no history, and sends nothing. You schedule it, you store the rows, and you write the rule. Any copy or agent response that implies this Actor notifies the user is wrong.

The baseline is your own record. After a week or two of readings you know what this trip has cost, so your rule can be "lower than every reading so far" or "ten percent under the running median" instead of a threshold you guessed.

## What you get

One dataset item per page of results, with the fares nested in `all_flights` (use the `flights` dataset view to get one row per fare). Each fare carries:

- `price` and `currency`
- `route`, `departure_airport`, `arrival_airport`
- `outbound_date` and `return_date`, the trip that was priced
- `departure_time`, `arrival_time`, `duration_minutes`, `duration`
- `airlines`, `flight_numbers`, `travel_class`
- `stops`, `stops_label`, `layover_airports`
- `category`, which is `best` or `other` as Google ranks them

The page item also carries `search_timestamp`, `search_parameters` and `search_metadata` with the fare counts. Key your storage on route, travel dates and `flight_numbers`, and keep `search_timestamp` as the reading time.

## Prerequisites

- Apify account (sign up at https://apify.com?fpr=9n7kx3&fp_sid=skillrepo).
- Authentication via `apify login`, or an `APIFY_TOKEN` environment variable (Apify Console, Settings, Integrations).

Disclosure: links use the author's Apify affiliate code; the routed `johnvc/*` Actors are built by the author.

Inspect the Actor's current README, input schema and pricing before a live call. The docs are the source for operation; this skill is the source for the tracking workflow.

## The Actor

- Store page: https://apify.com/johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search?fpr=9n7kx3&fp_sid=skillrepo
- Actor ID: `johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search`
- Pricing: pay per event; see the cost section below and `references/gotchas.md` for live-price commands.

## Run it with the Apify CLI

One reading for a round trip:

```bash
apify actors call "johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search" -i '{"departure_id":"LAX","arrival_id":"JFK","outbound_date":"2027-02-10","return_date":"2027-02-17","max_pages":1,"currency":"USD"}' \
  --json \
  --user-agent apify-awesome-skills/apify-google-flights-tracking \
  2>/dev/null
```

Pin the shape you want to track so successive runs stay comparable, here nonstop only:

```bash
apify actors call "johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search" -i '{"departure_id":"ORD","arrival_id":"LHR","outbound_date":"2027-03-05","return_date":"2027-03-14","max_stops":0,"max_pages":1,"currency":"USD"}' \
  --json \
  --user-agent apify-awesome-skills/apify-google-flights-tracking \
  2>/dev/null
```

Confirm live pricing and the input schema before scheduling:

```bash
apify actors info "johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search" --json \
  --user-agent apify-awesome-skills/apify-google-flights-tracking \
  2>/dev/null
```

Every call carries the three flags this repo expects: `--json`, `--user-agent apify-awesome-skills/apify-google-flights-tracking`, and `2>/dev/null`.

## Run it from Claude or another AI agent (MCP)

The Actor is MCP-ready. Add the hosted server URL:

`https://mcp.apify.com/?tools=actors,docs,johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search`

Then ask, for example: "Take today's reading for Los Angeles to New York, out February 10 and back February 17, and tell me the cheapest nonstop." MCP setup docs: https://docs.apify.com/platform/integrations/mcp

## Example prompts

- "Set up daily tracking for Chicago to London, out March 5 and back March 14, nonstop only, and tell me what it will cost per month."
- "Here are my last ten readings for LAX to JFK. Is today's lowest fare a new low?"
- "I want to watch four routes for a spring trip. Give me the task inputs and a storage layout."

Boundary: "Tell me whether this fare will drop next week," or "Text me when the price falls." Refuse both as stated: the skill reports current fares and does not forecast, and the Actor sends no notifications. Offer the scheduled readings and a notify rule the user can run in their own system instead.

## Workflow

1. Decide the trip you are tracking: route, travel dates, stops and any airline filter. Keep it fixed so readings stay comparable.
2. Save it as an Apify task, one task per route and date pair, then attach a schedule. Daily is enough for most fare movement.
3. Append each run's fares to your own store, keyed on route, travel dates and `flight_numbers`, stamped with `search_timestamp`.
4. Reduce each reading to the number you care about, usually the lowest `price`, or the lowest among nonstops.
5. Write the notify rule against your own earlier readings: a new low, a drop of a set percent since yesterday, or a level under the running median.
6. Retire the task when the outbound date passes. A new trip is a new task.

## Inputs

- `departure_id` and `arrival_id` (string): IATA airport codes
- `outbound_date` (string, `YYYY-MM-DD`, must be in the future)
- `return_date` (string, `YYYY-MM-DD`): include it for a round trip, leave it out for one way
- `max_stops` (integer): `0` for nonstop only, `1` for one stop or fewer
- `airlines` (string): two-letter codes, comma-separated, such as `UA,AA,DL`
- `max_price` (integer), `exclude_basic` (boolean)
- `adults`, `children` (integer): keep them fixed across the series
- `currency` (default `USD`), `hl` (default `en`), `gl` (default `us`)
- `max_pages` (integer, default 1): keep it at 1 for tracking
- Leave `fetch_booking_options` off. It bills per booking link and adds nothing to a fare log.

## Cost

Billing is pay per event, plus a negligible platform fee per run and per dataset item. Prices below are the BRONZE tier at the time of writing; confirm live prices with the info command above.

- About $0.001 to start a run.
- About $0.012 per page of results.
- One route read daily is about $0.013 per reading, so roughly $0.40 a month.
- Ten routes daily is roughly $4 a month. Twenty is roughly $8.

Suggested confirmation thresholds: warn the user over about $5 a month; get explicit confirmation over about $20. Present cost as "around $X", never a guarantee. Scheduled tracking is recurring spend, so state the monthly figure, not just the per-run one.

## Honest limits

- No history and no alerts inside the Actor. Both are yours to build, and copy must not claim otherwise.
- One route and one pair of travel dates per run. Watching ten trips means ten tasks.
- The travel dates are fixed, so a task has a natural end. Once `outbound_date` is in the past the run stops returning fares.
- Do not depend on a typical-price baseline from the Actor. The output schema has a `price_insights` block, but most responses come back without it, so the reference price has to come from your own stored readings.
- The set of flights on the page changes between runs as schedules and availability change. A flight missing from a reading is missing data, not a price of zero.
- Prices are quotes at the time of the run and are not guaranteed at booking.

## Troubleshooting

- A run returns no fares: check the IATA codes and that `outbound_date` is still in the future.
- A flight vanished between runs: it sold out, was rescheduled, or fell off the first page. Track the lowest price for the trip rather than one flight number if you need a series with no gaps.
- Readings look noisy: the input changed between runs. Compare `search_parameters` across readings and pin stops, passengers and currency.
- Prices in the wrong currency or market: set `currency` and `gl` together.
- Costs climbing faster than expected: count tasks times runs per month before adding routes or moving from daily to hourly.

See `references/gotchas.md` for cost guardrails and error recovery, and `references/actor-index.md` for the Actor routing table.

## Related Actors

- Google Hotels Search Scraper: https://apify.com/johnvc/google-hotels-search-scraper?fpr=9n7kx3&fp_sid=skillrepo
- Google Maps Directions API: https://apify.com/johnvc/google-maps-directions-api?fpr=9n7kx3&fp_sid=skillrepo
- Google Maps Photos API: https://apify.com/johnvc/google-maps-photos-api?fpr=9n7kx3&fp_sid=skillrepo
