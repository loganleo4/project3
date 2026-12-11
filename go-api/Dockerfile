FROM golang:1.23-alpine AS build
WORKDIR /app

COPY go.mod go.sum* ./
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /app/server .

FROM alpine:latest AS runtime
WORKDIR /app

EXPOSE 9090

COPY --from=build /app/server .
CMD ["./server"]
