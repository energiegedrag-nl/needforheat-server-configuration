# Manuals

The [NeedForHeat Manual Server](https://github.com/energiegedrag-nl/needforheat-manual-server) is an open souce solution that serves the NeedForHeat manuals.

Follow the steps in the [deploying section of the main README](../README.md#deploying) to create the stack on Portainer, using the compose path and environment variables below.

## Compose path

The compose path for this stack is:

### Production
```
manuals/prd/docker-compose.yml
```

### Test
```
manuals/tst/docker-compose.yml
```

## Environment variables

### `NFH_MANUAL_SOURCE`

This environment variable is used to set the source of the NeedForHeat manuals.

Example values: `/source` or `https://github.com/<org>/<repo>`

### `NFH_FALLBACK_LANG`

This environment variable is used to set the fallback language for serving the NeedForHeat manuals.

Example values: `en-GB` or `nl-NL`

### `NFH_ADMIN_TOKEN`

The token the Cockpit must send to reload the manuals (*Handleidingen › Nu bijwerken*). Use a long random string, e.g. `openssl rand -hex 32`, and give the Cockpit stack of the same environment the same value as `MANUALS_ADMIN_TOKEN`. The admin port (8081) is only reachable on the Docker network.
