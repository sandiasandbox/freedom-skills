---
name: maps
description: "Geocode, POIs, routes and timezones via open services."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [maps, geocoding, routing, geospatial, timezone]
    related_skills: [research, service-recon]
---


# Maps — geocoding, routing, and time zones

Use open services (Nominatim, OSRM, a time-zone database) for address to
coordinates, distance and travel time, and time zones. Normal use needs no API
key; each service has its own usage rules.

## When to Use

- Convert an address to coordinates, or coordinates to an address.
- Compute distance or travel time between two or more points.
- Resolve a time zone or an administrative boundary.
- Validate the location of a property or business.

## When Not to Use

- Turn-by-turn navigation with live traffic.
- High-volume geocoding; use a local instance or a paid provider.
- Legal boundary determination.

## Requirements

- An HTTP client (`curl` or `requests`).
- A descriptive `User-Agent` with contact info for Nominatim.
- A local cache; public Nominatim allows about one request per second.
- Attribute results: geocoding by OpenStreetMap contributors; routing by OSRM.

## Geocode

```bash
curl -s "https://nominatim.openstreetmap.org/search?q=Av.+Providencia+1234,+Santiago&format=jsonv2&limit=5" \
  -H "User-Agent: freedom-skills (contact@example.com)"
```

Response fields to keep: `lat`, `lon`, `display_name`, `type`, `class`,
`importance`, `boundingbox`.

Choose by `type`/`class` and bounding box, not by list order. If the top results
disagree, return the top three and ask.

## Reverse geocode

```bash
curl -s "https://nominatim.openstreetmap.org/reverse?lat=-33.43&lon=-70.61&format=jsonv2"
```

Check that `display_name` matches the expected city and region.

## Route

```bash
curl -s "https://router.project-osrm.org/route/v1/driving/-70.61,-33.43;-70.57,-33.45?overview=false"
```

Fields: `distance` (meters), `duration` (seconds), `legs[].steps[]`.
Profiles: `driving`, `walking`, `cycling`. Coordinate order is **lon,lat**.

## Time zone

Resolve the IANA zone from coordinates with a local library or the tz database.
Return the IANA name (`America/Santiago`), not an abbreviation.

## Output schema

```json
{
  "query": "Av. Providencia 1234, Santiago",
  "lat": -33.43,
  "lon": -70.61,
  "display_name": "Avenida Providencia 1234, Providencia, Santiago",
  "type": "house",
  "confidence": "high",
  "source": "nominatim",
  "observed_at": "2026-01-01T00:00:00Z"
}
```

Route: `from`, `to`, `distance_m`, `duration_s`, `profile`, `source`,
`observed_at`.

## Evidence and verification

- Record provider, query, and timestamp for every result.
- Confirm the returned bounding box contains the expected area.
- Cross-check a second result when the first is a road or a district rather than
  a building.

## Pitfalls

- `lat,lon` in one API and `lon,lat` in another; OSRM is `lon,lat`.
- Ambiguous names; add city, region, and country.
- Public Nominatim rejects requests without a `User-Agent`.
- A route duration is free-flow, not live traffic.
- Postal codes and neighborhoods are not administrative boundaries.

## Worked example

1. Geocode the origin and pick the `house` result inside the expected bbox.
2. Geocode the destination the same way.
3. Request the route with `lon,lat` pairs.
4. Return distance, duration, both coordinates, both sources, and the timestamp.

## Done criteria

- Coordinates resolve to the expected place, or the ambiguity is reported.
- The output includes provider, timestamp, and confidence.
- Distance and duration use documented units and a declared profile.
