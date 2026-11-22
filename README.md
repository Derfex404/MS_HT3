как запускать:
```
cp .env.example .env
docker compose up -d --build
```
Логи:
4 балла
```
2026-11-22 13:05:08,675 listening port=8000 storage=sqlite
2026-11-22 13:05:13,638 http 172.17.0.1 "GET / HTTP/1.1" 200 -
2026-11-22 13:05:18,683 http 172.17.0.1 "POST /increment HTTP/1.1" 200 -
2026-11-22 13:05:23,710 http 172.17.0.1 "POST /increment HTTP/1.1" 200 -
```
6 баллов
```
curl -X POST localhost:8080/increment
curl -X POST localhost:8080/increment
docker compose down
docker compose up -d
curl localhost:8080
```

```
{"greeting": "welcome to the club, buddy!", "count": 1, "hostname": "6e9fca01d889", "storage": "sqlite"}
{"greeting": "welcome to the club, buddy!", "count": 2, "hostname": "6e9fca01d889", "storage": "sqlite"}
{"greeting": "welcome to the club, buddy!", "count": 2, "hostname": "0919fc1b94e3", "storage": "sqlite"}
```
8 баллов
```bash
curl -X POST localhost:8080/increment
curl -X POST localhost:8080/increment
curl -X POST localhost:8080/increment
docker compose down
docker compose up -d
curl localhost:8080
```

```text
{"greeting": "welcome to the club, buddy!", "count": 1, "hostname": "3f4a6d09c078", "storage": "redis"}
{"greeting": "welcome to the club, buddy!", "count": 2, "hostname": "3f4a6d09c078", "storage": "redis"}
{"greeting": "welcome to the club, buddy!", "count": 3, "hostname": "ab32d2ece5d7", "storage": "redis"}
```

```bash
docker compose stop redis
curl -i localhost:8080/healthz
curl -i localhost:8080/readyz
curl -i -X POST localhost:8080/increment
docker compose start redis
curl localhost:8080
curl -X POST localhost:8080/increment
```

```text
HTTP/1.0 200 OK
HTTP/1.0 503 Service Unavailable
HTTP/1.0 503 Service Unavailable
{"greeting": "welcome to the club, buddy!", "count": 3, "hostname": "ab32d2ece5d7", "storage": "redis"}
{"greeting": "welcome to the club, buddy!", "count": 4, "hostname": "ab32d2ece5d7", "storage": "redis"}
```