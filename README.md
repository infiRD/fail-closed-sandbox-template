# fail-closed-sandbox-template

A basic Docker Compose template for running custom network scripts (probing, scraping, ad-hoc requests) anonymously.
The script container sits on an internal network whose only reachable peer is a Tor proxy, so tools like curl, wget
or your own code can't accidentally connect directly and expose your real IP. If Tor is down or misconfigured,
connections fail instead of falling back to the clearnet.

## Usage

Sanity checks:

```bash
# 1) must print {"IsTor":true,"IP":"<not your IP>"}
docker compose run --rm sandbox python -c "import urllib.request as u;print(u.urlopen('https://check.torproject.org/api/ip',timeout=90).read().decode())"

# 2) must FAIL (name resolution error): proves sandbox can't connect direct to outside world
docker compose run --rm -e HTTPS_PROXY= -e https_proxy= sandbox python -c "import urllib.request as u;u.urlopen('https://example.com',timeout=10)"
```

Run:

```bash
docker compose run --rm sandbox python /app/script.py
```
