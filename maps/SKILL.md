---
name: maps
description: "Geocode, POIs, routes and timezones via open services."
version: 1.0.0
author: Freedom Skills
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [maps, geocoding, routing, geospatial, timezone]
    related_skills: [research, service-recon]
---

# Maps — Geolocation and Routing with Open Services

Geocode addresses, find points of interest, calculate routes, and look up time zones using open services (OpenStreetMap/Nominatim/OSRM or equivalents).

## When to Use

- Convert between addresses and coordinates.
- Calculate distance or travel time between points.
- Look up a time zone or administrative boundaries.
- Verify the location of a property or business premises.

## Workflow

1. **Geocode** with an open provider; save lat/lon and precision.
2. **Validate** the match; do not accept the first result if it is ambiguous.
3. **Calculate the route** with an open routing engine; record the profile (driving/walking) and time.
4. **Look up the time zone** in a time zone database.
5. **Record** the provider, date, and parameters.

## Rules

- Preserve service attribution; the operator sets the request rate.
- Do not present a route estimate as a travel time based on live traffic.
- Convert units in code, not in your head.
- If a service fails, switch providers; do not invent coordinates.
