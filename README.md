# Amazon Smart Air Quality Monitor exporter

Prometheus exporter for the Amazon Smart Air Quality Monitor. The monitor has no public API and the Alexa app only keeps 7 days of data, so this reads the values from Amazon's internal API with [AlexaPy](https://gitlab.com/keatontaylor/alexapy). Amazon can change that API at any time.

## Usage

```bash
mkdir -p data && chmod 700 data
docker run -d --name air-quality --restart unless-stopped -v "$PWD/data:/data" \
  -p 127.0.0.1:9120:9120 -p 127.0.0.1:8099:8099 \
  ghcr.io/manuellerchner/amazon-smart-air-quality-monitor-logger
```

Sign in once, then open http://localhost:8099. The password goes to Amazon's own page and is not stored:

```bash
docker exec -it air-quality python exporter.py login
```

On a remote server, forward the port: `ssh -t -L 8099:127.0.0.1:8099 <server> docker exec -it air-quality python exporter.py login`. The exporter notices the login by itself and serves the metrics on port 9120.

The container runs as user 1000, which must own `data`. **`data` gives access to the Alexa account, so treat it like a password.** Expired cookies are renewed automatically. `air_quality_up` is 0 when Amazon returns no readings; if it stays 0, sign in again.

| Variable | Default | |
|---|---|---|
| `AMAZON_DOMAIN` | `amazon.de` | Amazon site of the account, used when signing in |
| `POLL_SECONDS` | `300` | Time between requests to Amazon |

Test: `python test_exporter.py`
