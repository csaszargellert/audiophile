# Audiophile

## Setup

### Requirements

To run this project, you need to have the following installed on your system:

- maven 3.10
- java 21
- node 24

### Start project in docker

In the root directory, you can simply run:

```shell
mvn
```

This will build both the server and client in the target folder.

Then, still in the root directory, to run it locally through docker compose, simply run the following command:

```shell
docker compose build
```

```shell
docker compose up
```

These command will automatically start up the containers in order:

1. mongo, keycloak, storage (AWS S3 mock server)
2. server
3. client

At the end, the application will be available on port: `5173`

[Audiophile webshop](http://localhost:5173)
