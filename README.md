Usage
=====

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