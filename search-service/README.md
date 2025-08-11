# search-service

Spring Boot (3.3.x) service using Spring Data Elasticsearch with a local ELK stack via Docker Compose (Elasticsearch, Kibana, Logstash).

## Prerequisites
- Docker and Docker Compose

## Run the stack

```bash
docker compose up -d --build
```

Services:
- App: http://localhost:8080
- Elasticsearch: http://localhost:9200
- Kibana: http://localhost:5601
- Logstash (TCP input): localhost:5000, Beats: 5044

Security is disabled in Elasticsearch for local development.

## Configure
The app reads `spring.elasticsearch.uris` from `SPRING_ELASTICSEARCH_URIS` env var. In compose, it points to `http://elasticsearch:9200`.

## API examples

Create a product:
```bash
curl -s -X POST http://localhost:8080/products \
  -H 'Content-Type: application/json' \
  -d '{
    "name": "Acme Widget",
    "description": "A durable widget",
    "price": 19.99,
    "tags": ["widget", "acme"]
  }'
```

Get by id:
```bash
curl -s http://localhost:8080/products/{id}
```

Search by name:
```bash
curl -s 'http://localhost:8080/products/search?q=widget'
```

## Logstash test
Send a JSON log line to Logstash TCP input:
```bash
echo '{"service":"demo","level":"INFO","message":"hello"}' | nc -q0 localhost 5000
```

Data will appear in Elasticsearch index `logs-*` and in Kibana (create index pattern `logs-*`).

## Build locally (optional)
```bash
docker build -t search-service:local .
```

Or with Maven (if installed):
```bash
mvn -DskipTests package
java -jar target/*.jar
```