# Actor index: Google Flights API

The primary Actor for this skill, plus the Actors worth chaining for adjacent intents. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|-------|
| Google Flights API | google flights tracking | `johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search` | community | Pay per event: `page_processed` about $0.012 per page, `setup` about $0.001 per run. Scheduled use is recurring spend. |

## Chain with adjacent Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| One-off fare lookup or date comparison | `johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search` | Same Actor, no schedule. The apify-flight-price-api skill covers this workflow. |
| Hotels at the destination | `johnvc/google-hotels-search-scraper` | Hotel search, photos, and reviews. |
| Getting to and from the airport | `johnvc/google-maps-directions-api` | Driving, transit and walking routes. |
| Imagery of where you land | `johnvc/google-maps-photos-api` | Real photos for places at the destination. |

## How to extend

1. Fetch the input schema: `apify actors info "johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search" --input --json --user-agent apify-awesome-skills/apify-google-flights-tracking 2>/dev/null`
2. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
