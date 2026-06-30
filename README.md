# KualaClock

A single-page web clock that shows the current time in **Kuala Lumpur** (Asia/Kuala_Lumpur, MYT / UTC+8). The time is computed with `Intl.DateTimeFormat`, so it's correct no matter where the viewer is, and it ticks live every second. Served as a static page by Nginx.

## Run with Docker

```bash
docker build -t kl-clock .
docker run -p 8080:80 kl-clock
```

Then open http://localhost:8080 — you'll see the current Kuala Lumpur time, date, and a `Kuala Lumpur — MYT` label.
