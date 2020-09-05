Docker Compose can be used to build and run this application and all the different tests in separate Docker containers.

## Prerequisites

- [Docker](https://www.docker.com)

## Build and Run

Build and run the project in Docker:

```console
docker-compose up -d
```

## Tests

Code style, unit, integration, security and performance tests will run automatically in separate Docker containers.

Check which containers are running with:

```console
docker ps
```

### Code coverage

When `weather_api_test_cover` container finishes its execution, access generated code coverage report on `coverage` directory or open `coverage/lcov-report/index.html` in a web browser.

### Performance

When `weather_api_test_performance` container finishes its execution, access generated performance report on `logs/performance.log` or run:

```console
npm run performance:report
```

`logs/performance.log.html` should open in a web browser.

## Shutdown and cleanup

Remove all containers and network:

```console
docker-compose down
```
