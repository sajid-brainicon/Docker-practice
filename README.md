# docker-testapp
Here is a short `README.md` for your Docker MongoDB + Mongo Express project:

````md
# Docker MongoDB Project

A simple project using Docker Compose to run MongoDB and Mongo Express.

## Requirements

- Docker Desktop installed
- Docker Compose installed

## Build and Run

Clone the project:

```bash
git clone <repository-url>
cd docker-testapp
````

Start the containers:

```bash
docker compose up -d
```

This will start:

* MongoDB → `localhost:27017`
* Mongo Express → `localhost:8081`

## Access Mongo Express

Open your browser:

```
http://localhost:8081
```

Login:

```
Username: admin
Password: qwerty
```

## Stop Containers

```bash
docker compose down
```

## Check Running Containers

```bash
docker ps
```

## Project Structure

```
docker-testapp/
│
├── docker-compose.yml
├── package.json
├── server.js
└── README.md
```

## Environment

MongoDB credentials:

```
Username: admin
Password: qwerty
```

```

This is enough for a GitHub/project submission README.
```
