# os-docker-examples

These are a few Docker examples for the lecture on **virtualization, containers, and Docker**.

Lecture slides: https://1drv.ms/p/c/22a8aca94f631ff9/IQB7KPdIB1i3T7HVhd1fuv6sAZCJpC9gGronwpsAFe-t_T8

## Files

- [Dockerfile](Dockerfile) — minimal single-stage Python image.
- [Dockerfile.multi-stage](Dockerfile.multi-stage) — multi-stage build: deps compiled in a `builder` stage, copied into a slim runtime image.
- [Dockerfile.multi-stage-buildkit](Dockerfile.multi-stage-buildkit) — same as above plus BuildKit `RUN --mount=type=cache` for a persistent pip download cache.
- [docker-compose.yml](docker-compose.yml) — API service + Postgres, wired with a named volume for database persistence.
- [main.py](main.py) — tiny stdlib HTTP server on port 8000.
- [requirements.txt](requirements.txt) — Python deps used to demonstrate layer caching.

## Run

Build the basic image:

```sh
docker build -t app .
docker run --rm -p 8000:8000 app
```

Build the multi-stage / BuildKit variants:

```sh
docker build -f Dockerfile.multi-stage -t app:slim .
docker build -f Dockerfile.multi-stage-buildkit -t app:slim-cached .
```

Bring up the full stack (api + postgres):

```sh
docker compose up --build
curl http://localhost:8000
```

Tear down and wipe the database volume:

```sh
docker compose down -v
```
