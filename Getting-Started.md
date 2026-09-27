# Getting Started
To get started with building this project, there are a few key applications we need in order for this to work.

## Prerequisites
- .NET SDK 11.0.2
- Docker (Desktop is fine)

## Clone the repository
In order to start working with this backoffice backend, we first need to clone the repository.
For this project I use the CLI, but it works just as well with GitHub Desktop.
```bash
git clone https://github.com/rasmus-bremholm/dotnet-backoffice.git
cd dotnet-backoffice
```
## Infrastructure
Next up, we need to spin up the Docker containers for Redis and PostgreSQL. This is done by navigating to the root folder of the project and typing the following command.
```bash
docker compose up -d
```
This spins up a Postgres 17 and a Redis 8.1 container in Docker.
Postgres uses port `5433`, while Redis uses port `6379`.
If these ports are taken, they can be adjusted in `docker-compose.yml` in the root folder.

## Run Migrations
Once the containers are up, we need to navigate to the project folder.
```bash
cd src/Backoffice.Api/
```
And then run the migrations.
```bash
dotnet ef database update
```
