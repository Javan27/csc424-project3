FROM golang:1.22-alpine AS build
WORKDIR /src

COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /app/server .

FROM alpine:3.20
WORKDIR /app
COPY --from=build /app/server .

EXPOSE 9090

ENTRYPOINT ["./server"]
