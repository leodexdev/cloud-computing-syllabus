# Voting app: Dockerfiles

Three services, each with its own `Dockerfile` and `.dockerignore`:

```
vote/     FastAPI (Python)   voting page and API        port 8080
worker/   Go                 moves votes Redis -> PostgreSQL   no port
result/   Next.js (TypeScript)   live results page      port 8080
```

Data flow: `vote -> Redis -> worker -> PostgreSQL -> result`

## Build commands

From the folder that contains the three service folders:

```bash
docker build -t vote   ./vote
docker build -t worker ./worker
docker build -t result ./result
```

## Image table

Fill the size column with the output of:

```bash
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.Size}}" | grep -E "vote|worker|result|REPOSITORY"
```

| Service | Image | Build stages | Final base image | Port | Runs as | Size |
|---------|--------|--------------|------------------|------|---------|------|
| vote    | `vote`   | 1 | `python:3.14-slim` | 8080 | uid 1000 (`appuser`) | _fill in_ |
| worker  | `worker` | 2 (Go build, then runtime) | `gcr.io/distroless/static-debian13:nonroot` | none | uid 65532 | _fill in_ |
| result  | `result` | 2 (Node build, then runtime) | `node:24-alpine` | 8080 | uid 1000 (`node`) | _fill in_ |

## Run the three services together

Create a network, start Redis and PostgreSQL, then the services:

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

Clean up (containers first, then the network):

```bash
docker rm -f vote worker result redis db
docker network rm votenet
```

## Task 6

Command:

```bash
# paste the exact command requested in task 6 here, for example:
curl -s http://localhost:8080/api/results
```

Output:

```
# paste the real output here, for example:
{"a":1,"b":0,"total":1}
```