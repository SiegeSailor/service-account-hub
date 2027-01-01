# Account Hub

A REST service for account management within the OWASP SAMM framework. It is an Express and TypeScript application with JWT authentication, MySQL storage, and Redis sessions, wrapped with Docker.

## Overview

Every endpoint except the first 3 needs the token from `/account/access` in the `Authorization` header:

| Method | Path                               | Description                                  |
| ------ | ---------------------------------- | -------------------------------------------- |
| `GET`  | `/`                                | Check that the service is working            |
| `POST` | `/account/register`                | Create an account from an email and passcode |
| `POST` | `/account/access`                  | Sign in and get a token that lasts 1 hour    |
| `POST` | `/account/clear`                   | End the current session                      |
| `GET`  | `/account/profile/:email`          | Get an account's profile                     |
| `POST` | `/account/revive`                  | Extend the token by 1 hour                   |
| `POST` | `/account/privilege/grant/:email`  | Grant a privilege to an account              |
| `POST` | `/account/privilege/revoke/:email` | Revoke a privilege from an account           |
| `GET`  | `/history/range/:email`            | List an account's history within a range     |

An email is locked for 5 minutes after 3 failed sign-ins, and each IP address gets 50 requests per 15 minutes.

## Installation

The service, its database, and its session store all run in [Docker](https://www.docker.com/). Clone the repository first:

```shell
git clone https://github.com/SiegeSailor/service-account-hub.git
cd service-account-hub
```

Then create a `.env` file in the root folder. `DATABASE_HOST` and `SESSION_HOST` are the container names in [`docker-compose.yml`](./docker-compose.yml):

```shell
DATABASE_HOST=database
DATABASE_USER=root
DATABASE_PASSWORD=
DATABASE_CONNECTION_LIMIT=10
DATABASE_SKIP_TZINFO=1
DATABASE_PORT=3306
SESSION_HOST=session
SESSION_PORT=6379
SECRET=
HTTPS=0
SERVICE_PORT=3000
ORIGIN=http://localhost
```

## Usage

Start the 3 containers, then open `http://localhost`, which forwards to `SERVICE_PORT`:

```shell
docker compose up --build
```

## File Structure

Each container has its own folder:

```plaintext
└── 📁 service-account-hub
    └── 📁 database
        ├── Dockerfile
        └── initialize.sql
    └── 📁 service
        ├── Dockerfile
        ├── package.json
        └── 📁 source
            └── 📁 controllers
            └── 📁 databases
            └── 📁 middleware
            └── 📁 models
            └── 📁 routes
            └── 📁 settings
            └── 📁 utilities
    └── 📁 session
        └── Dockerfile
    └── docker-compose.yml
```
