FROM golang:1.26.11-alpine3.23@sha256:23f198931d4bd83b4f5a613bd75656257ae8bf832dcbc2db80e1050b5219ca2a AS builder

WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -trimpath -ldflags="-s -w" -o /out/runner-worker .

FROM alpine:3.22.8@sha256:49340b346798875b5592e5d420241f2f9cfba5f47e62ebb1446a1b34734e898f

RUN apk add --no-cache ca-certificates docker-cli tzdata

WORKDIR /app
COPY --from=builder /out/runner-worker /app/runner-worker

ENV RUN_REQUESTED_QUEUE=benchlab.run.requested.q
ENV BENCHLAB_API_BASE_URL=http://api:8080
ENV TMPDIR=/opt/benchlab/worker-tmp
ENV WORKER_HEALTH_ADDRESS=:8081

RUN mkdir -p /opt/benchlab/worker-tmp

EXPOSE 8081

ENTRYPOINT ["/app/runner-worker"]
