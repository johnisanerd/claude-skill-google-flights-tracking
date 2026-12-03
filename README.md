# claude-skill-google-flights-tracking

A [Claude and agent skill](https://agentskills.io/specification) for google flights tracking, powered by the [Google Flights API](https://apify.com/johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Save a route and its travel dates as a task, run it on a schedule, and every run returns the current fares for that trip, so successive runs accumulate into a fare record you own. This is the data layer under a price-alert product; the Actor keeps no history and sends no notifications. Pay per page of results.

Version 2.0 moved this skill to the Google Flights API. The earlier version used a deals feed that has since been retired.

## Install

```bash
npx skills add johnisanerd/claude-skill-google-flights-tracking
```

The skill lives in the `apify-google-flights-tracking/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Google Flights API](https://apify.com/johnvc/Google-Flights-Data-Scraper-Flight-and-Price-Search?fpr=9n7kx3&fp_sid=skillrepo) (pay per event, MCP-ready)

Disclosure: links use the author's Apify affiliate code; the Actor is built by the author.

## License

MIT
