# Go Kafka Project

This project demonstrates a simple Kafka-based system in Go, consisting of a producer and a worker (consumer). It uses Docker Compose to orchestrate the required services.

## Project Structure

- `producer/producer.go`: Kafka producer implementation in Go.
- `worker/worker.go`: Kafka consumer (worker) implementation in Go.
- `docker-compose.yaml`: Docker Compose file to set up Kafka, Zookeeper, and other dependencies.
- `go.mod`, `go.sum`: Go module files.

## Prerequisites

- [Go](https://golang.org/dl/) 1.18+
- [Docker](https://www.docker.com/get-started)
- [Docker Compose](https://docs.docker.com/compose/)

## Setup

1. **Start Kafka and Zookeeper using Docker Compose:**

   ```sh
   docker-compose up -d
   ```

2. **Install Go dependencies:**

   ```sh
   go mod tidy
   ```

## Running the Producer

```sh
cd producer
go run producer.go
```

## Running the Worker (Consumer)

```sh
cd worker
go run worker.go
```

## Test Case


You can test the system by running both the producer and the worker, and using `curl` to send requests:

1. **Start the worker in one terminal:**

   ```sh
   cd worker
   go run worker.go
   ```

2. **Start the producer (API server) in another terminal:**

   ```sh
   cd producer
   go run producer.go
   ```


3. **Send test comments using curl:**

    ```sh
   curl -X POST http://localhost:3000/api/v1/comment \
       -H "Content-Type: application/json" \
       -d '{"text": "message 1"}'

   curl -X POST http://localhost:3000/api/v1/comment \
       -H "Content-Type: application/json" \
       -d '{"text": "message 2"}'
    ```

    Or using form data:

    ```sh
   curl -X POST http://localhost:3000/api/v1/comment \
       -H "Content-Type: application/x-www-form-urlencoded" \
       -d 'text=message+1'

   curl -X POST http://localhost:3000/api/v1/comment \
       -H "Content-Type: application/x-www-form-urlencoded" \
       -d 'text=message+2'
    ```

4. **Expected Result:**
   - The producer will respond with a success message.
   - The worker will consume and print the message from the topic in its terminal.

## Stopping the Services

To stop Kafka and Zookeeper:

```sh
docker-compose down
```

## License

MIT License
