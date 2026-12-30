# Universal Ad Network

A lightweight, platform-independent advertising feed designed to be consumed by different applications, plugins, websites, and services.

This repository contains the public ad catalog in JSON format. It is intended to keep advertisement content separate from the software that displays it, so the same feed can be reused across multiple projects.

## Public ad feed

Raw JSON URL:

```text
https://raw.githubusercontent.com/mahdis84/universal-ad-network/main/data/ads.json
```

Source file: [data/ads.json](data/ads.json)

## Repository structure

```text
universal-ad-network/
├── README.md
└── data/
    └── ads.json
```

## Feed format

The feed uses JSON and currently follows schema version `1.0`.

Top-level properties:

| Property | Description |
| --- | --- |
| `schema_version` | Version of the feed schema |
| `updated_at` | Timestamp of the last feed update (ISO 8601, UTC) |
| `ads` | Array of advertisement records |

Each advertisement can contain:

| Property | Type | Description |
| --- | --- | --- |
| `id` | string | Stable, unique advertisement identifier |
| `title` | string | Advertisement title |
| `description` | string | Short description |
| `image_url` | string | Absolute URL of the creative image |
| `target_url` | string | Destination URL opened when the ad is clicked |
| `category` | string | General advertisement category |
| `tags` | string[] | Optional tags for application-side filtering |
| `enabled` | boolean | Whether the ad is eligible to be shown |
| `priority` | number | Optional selection priority; interpretation is up to the client |
| `start_at` | string or null | Optional start time in ISO 8601 format |
| `end_at` | string or null | Optional end time in ISO 8601 format |

Dates should use ISO 8601 timestamps in UTC, for example `2026-12-31T12:00:00Z`. Use `null` when no start or end date is configured.

## Integration guidance

A consuming application should:

1. Fetch the raw JSON feed over HTTPS.
2. Validate the response and the expected schema before using it.
3. Ignore ads where `enabled` is `false`.
4. Apply `start_at` and `end_at` scheduling rules.
5. Filter by category or tags when appropriate for the application.
6. Select an eligible ad using its own selection and rotation policy.
7. Render the ad and open `target_url` only after a user interaction.

Clients should cache the feed and handle network failures gracefully. Do not assume that the feed is always available.

## Platform independence

The feed is not tied to WordPress, WooCommerce, or any specific application. It can be consumed by:

- WordPress plugins
- Websites and web applications
- Desktop applications
- Mobile applications
- Other software that can request and parse JSON

Each client is responsible for its own display interface, ad selection, caching, impression tracking, click tracking, and privacy controls.

## Adding or updating advertisements

1. Edit `data/ads.json`.
2. Add a new object to the `ads` array, or update an existing one.
3. Keep every ad `id` unique and stable.
4. Set `enabled` to `false` to disable an ad without deleting its record.
5. Update the top-level `updated_at` value.
6. Validate the JSON before committing the change.

Use image URLs and destination URLs that you control or are authorized to publish. Do not add misleading, malicious, or unlawful advertisements.

## Privacy and analytics

This repository publishes advertisement content only. It does not, by itself, collect impressions, clicks, visitor information, or application data.

If a consuming application implements analytics, that application must document the data it collects, obtain any required consent, and provide appropriate privacy controls. Avoid sending personal data or identifying information to analytics services unless there is a clear, lawful basis and transparent disclosure.

## Current status

The feed is initialized and currently contains no active advertisements. No real campaigns are being served yet.

## License

Unless a separate license is added to this repository, the advertisement assets, campaign text, and other contributed materials remain subject to their respective owners' rights. Contact the relevant owner before reusing them.
