# claude-skill-google-flights-tracking

A [Claude and agent skill](https://agentskills.io/specification) for google flights tracking, powered by the [Google Flights Deals API](https://apify.com/johnvc/google-flights-deals-api?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Run the deals feed on a schedule and every row arrives with the fare and what that route typically costs, so successive runs accumulate into a fare record you own. This is the data layer under a price-alert product; the Actor keeps no history and sends no notifications. Pay per deal returned.

## Install

```bash
npx skills add johnisanerd/claude-skill-google-flights-tracking
```

The skill lives in the `apify-google-flights-tracking/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Google Flights Deals API](https://apify.com/johnvc/google-flights-deals-api?fpr=9n7kx3&fp_sid=skillrepo) (pay per event, MCP-ready)
- Companion skill: [claude-skill-google-flights-deals](https://github.com/johnisanerd/claude-skill-google-flights-deals)

## License

MIT
