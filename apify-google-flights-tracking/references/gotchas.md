# Gotchas: Google Flights API (`johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search`)

Cost guardrails, error recovery, and input quirks. The agent reads this on demand when building inputs or when a run fails.

## Cost guardrails

Pricing model: pay per event, plus a platform fee of about $0.00001 per run and per dataset item. Charge events:

- `page_processed`: about $0.012 per page of results (BRONZE tier at the time of writing).
- `setup`: about $0.001 per run.
- `booking_option_processed`: about $0.02 per booking link, only when `fetch_booking_options` is on. Leave it off for tracking.

Confirm the live price before scheduling:

```bash
apify actors info "johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search" --json \
  --user-agent apify-awesome-skills/apify-google-flights-tracking \
  2>/dev/null
```

Worked estimates for this skill, at `max_pages` 1:

- One reading is about $0.013.
- Daily for a month, one route, is roughly $0.40.
- Daily for a month, ten routes, is roughly $4. Twenty routes is roughly $8.
- Hourly on one route is roughly $9.50 a month. Always quote the monthly figure for a schedule, not the per-run one.

Suggested confirmation thresholds:

- Rough monthly estimate over $5: warn the user.
- Rough monthly estimate over $20: get explicit confirmation before scheduling.
- Always present cost as "around $X", not a guarantee.

## Actor-specific notes

- The Actor keeps no history and sends no alerts. Storing the readings and writing the notify rule are the caller's job, and copy must not imply otherwise.
- Output shape: one dataset item per page, fares nested in `all_flights`. Use the `flights` dataset view, or flatten client-side.
- The reference price is your own record. The schema has a `price_insights` block, but most responses come back without it. Never write a rule that needs it.
- One route and one pair of travel dates per run. Use one task and one schedule per trip; it keeps datasets clean and dedupe trivial.
- `outbound_date` must be in the future. A task for a fixed trip stops being useful the day the trip departs, so retire it then.
- The flights on the page change between runs. Treat a missing flight as missing data, never as a zero. For a series with no gaps, store the lowest `price` per reading as well as the individual fares.
- Keep the input fixed across runs, with stops, passengers, currency and `gl` included, or readings stop being comparable.
- Key stored rows on route, travel dates and `flight_numbers`, and keep `search_timestamp` from the page item as the reading time. It has no timezone marker, so store your own UTC time alongside it if you compare across systems.
- `max_stops` is an integer here: `0` is nonstop only.
- `airlines` takes two-letter airline codes, comma-separated.

## Error recovery

| Symptom | Cause | Fix |
|---------|-------|-----|
| No fares returned | Bad IATA code, or `outbound_date` in the past | Use three-letter IATA codes and a future `YYYY-MM-DD` date. |
| A gap in one flight's series | The flight sold out, was rescheduled, or fell off the first page | Check the run status before backfilling; track the trip's lowest price instead. |
| Prices in the wrong currency | Currency and country mismatch | Set `currency` and `gl` together. |
| Readings jump more than fares plausibly move | The task input was edited mid-series | Compare `search_parameters` between readings and restore the original input. |
| A run fails outright | Transient upstream failure | Retry once. Pages that were never delivered are not charged. |
| Costs climbing faster than expected | More tasks or a tighter schedule than planned | Count tasks times runs per month before widening. |
