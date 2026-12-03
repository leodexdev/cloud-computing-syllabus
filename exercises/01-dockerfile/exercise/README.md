# Voting app: Dockerfiles

Three services, each with its own `Dockerfile` and `.dockerignore`:

```
vote/     FastAPI (Python)   voting page and API        port 8080
worker/   Go                 moves votes Redis -> PostgreSQL   no port
result/   Next.js (TypeScript)   live results page      port 8080
```

Data flow: `vote -> Redis -> worker -> PostgreSQL -> result`

## Build

From the folder that contains the three service folders (vote is built as version 1.0):

```bash
docker build -t vote   --build-arg APP_VERSION=1.0 ./vote
docker build -t worker ./worker
docker build -t result ./result
```

## Run

```bash
docker network create votenet

docker run -d --name redis --network votenet redis:7-alpine
docker run -d --name db --network votenet \
  -e POSTGRES_PASSWORD=example postgres:17-alpine

docker run -d --name worker --network votenet \
  -e PGHOST=db -e PGUSER=postgres -e PGPASSWORD=example worker

docker run -d --name vote --network votenet -p 8081:8080 vote

docker run -d --name result --network votenet -p 8080:8080 \
  -e PGHOST=db -e PGUSER=postgres -e PGPASSWORD=example result
```

- Vote at http://localhost:8081
- Results at http://localhost:8080

## Check

The version built into vote:

```bash
docker exec vote printenv APP_VERSION
```

It prints `1.0`, and the footer of the vote page shows **Version 1.0**.

All containers are running:

```bash
docker ps
```

## Table

| Measure | Value |
|---------|-------|
| worker image size, single stage (build with the build stage only) | 746 MB |
| worker image size, multi-stage | 22.3 MB |
| vote rebuild time after changing `vote/main.py`, code copied before the install | 1.137 s |
| vote rebuild time after changing `vote/main.py`, code copied after the install | 0.713 s |

How to measure:

```bash
# worker, single stage
docker build --target build -t worker:single ./worker
docker images worker:single

# worker, multi-stage
docker images worker

# vote rebuild time: change vote/main.py, then
time docker build -t vote --build-arg APP_VERSION=1.0 ./vote
```

For "code copied before the install", repeat the rebuild test with a Dockerfile where `COPY vote/ ./vote/` comes before `RUN pip install ...`.

## Clean up

Containers first, then the network:

```bash
docker rm -f vote worker result redis db
docker network rm votenet
```