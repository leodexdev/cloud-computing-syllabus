# Stage 1: build the binary
FROM golang:1.26-alpine AS build

WORKDIR /src

# Download modules first (cached unless they change)
COPY go.mod go.sum ./
RUN go mod download

# Copy the code and build a static binary
COPY cmd/ ./cmd/
COPY internal/ ./internal/
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o /out/worker ./cmd/worker

# Stage 2: run it in a minimal image
FROM gcr.io/distroless/static-debian13:nonroot

COPY --from=build /out/worker /worker

# Non-root user included in the image
USER 65532:65532

ENTRYPOINT ["/worker"]