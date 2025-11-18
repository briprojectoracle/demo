# My Go Oracle App

This is a sample Go application that connects to an Oracle database.

## Prerequisites

Before you begin, ensure you have the following installed:

*   **Go**: Version 1.25.3 or higher. You can download it from [golang.org](https://golang.org/dl/).
*   **Docker**: Required for building and running the application as a Docker container. You can get Docker from [docker.com](https://www.docker.com/get-started).
*   **Oracle Database**: An instance of Oracle Database is required for the application to connect to.
*   **swag**: This tool is used to generate API documentation.
    ```shell
    go install github.com/swaggo/swag/cmd/swag@latest
    ```

## Configuration

The application requires a `config.env` file for environment variables. You can create one by copying the `sample-config.env`.

```shell
cp configs/sample-config.env configs/config.env
```

Then, edit `configs/config.env` with your database credentials and other settings.


## Build & Run

You can build and run the application using the provided `Makefile`.

### Build the application

To build the application binary:

```shell
make build
```

This will create a binary at `./bin/my-go-oracle-app-http`.

### Build and Run the application

To run the application directly:

```shell
make run-http
```

### Build and Run with Docker

To build a Docker image for the application:

```shell
make build-image-http
```

To run the application inside a Docker container:

```shell
make docker-run-http
```

## API Documentation

This project uses `swaggo` to generate API documentation. The documentation is available at `/swagger/index.html` when the application is running.

To regenerate the documentation, run:
```shell
make swag
```