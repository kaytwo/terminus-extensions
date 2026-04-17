# TRMNL Pirate Weather Plugin

This repository contains a Trmnl weather plugin template mapped to the [Pirate Weather API](https://pirateweather.net/).

## Webhook Configuration

Set up your TRMNL plugin webhook URL as follows (replacing `<YOUR_API_KEY>` with your actual Pirate Weather key):

`https://api.pirateweather.net/forecast/<YOUR_API_KEY>/41.88,-87.63?exclude=minutely,hourly,alerts,flags&version=2`

*Note: Ensure that `&version=2` remains appended so the payload includes granular precipitations like `ice` and `mixed`!*

> Keep your API key private safely inside a local `.env` file instead of pushing it to version control!

## Repository Structure

- `pirateweather.liquid` - The live Liquid template that fetches and formats Pirate Weather API data to TRMNL's display framework.
- `openmeteo.liquid` - The legacy Open-Meteo Liquid plugin logic.
- `openmeteo-backup.liquid` - A backup of the legacy Open-Meteo Liquid template.
- `AGENTS.md` - Technical log documenting Trmnl V2 grid nuances, DST edge cases, and API-specific formatting lessons during migration.
- `framework-v2.json` - Trmnl V2 design system documentation containing layout properties and utility classes.
- `icons.txt` - Complete reference list of SVG weather icons hosted natively on TRMNL's servers.
- `pirate-weather-schema.yaml` - The Pirate Weather API OpenAPI standard JSON schema specification.
- `openmeteo-example.json` - Historical mock JSON payload sample used for local schema review.
- `.env` - (Not tracked in git) Local environment variable file template storing your `PIRATE_WEATHER_API_KEY`.