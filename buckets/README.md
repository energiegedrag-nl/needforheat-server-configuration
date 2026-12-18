# Buckets

Static **data buckets** for the NeedForHeat apps: per month, every Dutch dwelling's address, a few
building characteristics and its heat signature, cut into 16 fixed buckets. An app fetches one
whole bucket, picks its dwelling locally, and uploads only rounded values to the API, as before.
The files are built by [needforheat-openhome-databuckets](https://github.com/energiegedrag-nl/needforheat-openhome-databuckets)
(design, columns, sources and licences are described there).

This stack has two containers:

- **web** (nginx) serves the files under `https://api.<domain>/buckets/`: without login, without
  compression (the files are compressed already and padded to equal sizes, so the size of an
  answer does not tell which bucket was fetched) and without an access log. Do not turn on an
  access log in Traefik either: the server should not see which IP address fetched which bucket.
- **mirror** fetches the newest month that the GitHub workflow of needforheat-openhome-databuckets
  published (release `buckets-YYYY-MM`), checks every file against the month's manifest and only
  then switches `current` to it. Older months stay as a fallback (`NFH_BUCKETS_KEEP`). It checks
  again every `NFH_BUCKETS_INTERVAL` seconds and does nothing when the newest month is current.

An app reads `https://api.<domain>/buckets/current/manifest.json` (not cached) and then the files
of the month it names, e.g. `https://api.<domain>/buckets/2027-01/bucket-07.parquet`; the bucket
number of a postcode is in `pc6-bucket.csv`.

Follow the steps in the [deploying section of the main README](../README.md#deploying) to create
the stack on Portainer, using the compose path and environment variables below.

## Compose path

### Production
```
buckets/prd/docker-compose.yml
```

### Test
```
buckets/tst/docker-compose.yml
```

## Environment variables

All are optional.

### `NFH_BUCKETS_SOURCE`

Where the mirror installs `openhome-databuckets` from (only its standard-library part is used).
Default: the `main` branch of needforheat-openhome-databuckets as a tarball. Pin a release tag here
for a fixed version.

### `NFH_BUCKETS_REPO`

The GitHub repository whose releases are mirrored. Default:
`energiegedrag-nl/needforheat-openhome-databuckets`.

### `NFH_BUCKETS_KEEP`

How many months to keep. Default: `3`.

### `NFH_BUCKETS_INTERVAL`

Seconds between checks for a new month. Default: `21600` (6 hours).

## Building instead of mirroring

A server can also build the buckets itself (`openhome-databuckets population`, `grid`, `build`,
`install`; see the README of needforheat-openhome-databuckets) and install them into the same
volume. That is only needed for a layer that may not be published on GitHub, such as energy
labels; the files are then served the same way.
