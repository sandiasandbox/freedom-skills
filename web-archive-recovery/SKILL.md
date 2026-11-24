---
name: web-archive-recovery
description: "Rebuild a site corpus from web archives."
version: 1.0.0
author: "Freedom Skills"
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [archive, wayback, commoncrawl, recovery, corpus]
    related_skills: [social-archive-research, blocked-page-recovery, research]
---


# Web Archive Recovery — rebuild a corpus from web archives

Recover a fallen or blocked site from web archives, feeds, and CommonCrawl, with
rate control and an explicit coverage report.

## When to Use

- Rebuild the posts of a blog or site that no longer exists.
- Recover pages the live site blocks.
- Estimate the coverage of a historical corpus.

## Inputs

- Domain and URL patterns.
- Target period.
- Required fields: title, date, author, body, images, canonical URL.

## Step 1 — Capture index

Query the archive's CDX endpoint for the domain:

```bash
curl -s "https://web.archive.org/cdx/search/cdx?url=example.com/*&output=json&fl=timestamp,original,statuscode,mimetype,length"
```

Normalize paths (strip scheme, `www`, default port). Keep status and MIME type;
discard non-200 unless it is the only capture and you mark it partial.

## Step 2 — Feeds first

Fetch `/feed/`, `/category/*/feed/`, `/tag/*/feed/`. RSS often contains the full
text and several capture dates. Parse `content:encoded` when present.

## Step 3 — Listings and pagination

Crawl category, author, and `/page/N/` listings to discover slugs with no own
capture. Estimate the total from the deepest page and posts per page.

## Step 4 — CommonCrawl

For periods without captures, query the CommonCrawl index and fetch the WARC
range. Validate the payload and mark the crawl as done only on a valid response.

## Step 5 — Extract

Parse with a real HTML parser. Reject pages that are comments, widgets, error
pages, or redirects. Keep the article body, images, and canonical URL.

## Output schema

```json
{
  "url": "https://example.com/post/",
  "title": "...",
  "published_at": "2015-03-01",
  "author": "...",
  "body": "...",
  "images": ["https://..."],
  "capture_timestamp": "20150302T101500Z",
  "source_type": "archive",
  "status": "full"
}
```

`status`: `full`, `metadata_only`, or `failed`.

## Coverage report

Compute from the artifacts, not by eye: estimated total, full, metadata-only,
failed, by year and by author. List the gaps explicitly.

## Pacing

Archives throttle hard. Use one serial queue with a pause and backoff; write each
result to disk so a restart resumes. Do not parallelize the index.

## Pitfalls

- A capture can be raw gzip; decompress before parsing.
- Late-life captures are often error pages or blocks.
- `id_` URLs return the original body; raw URLs return the wrapper page.
- Feeds include comment feeds; filter them out.
- A 200 does not prove the body is the article.

## Done criteria

- Every record has a capture timestamp, source type, and status.
- Coverage totals are computed from the output, with gaps listed.
- Missing text is reported, never invented.
