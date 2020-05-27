# What is an Audius Content Service?

An Audius Content Service monitors activity on the audius network and caches content to create public availability of that content. The content service can be intelligently written to select content in order to maximize revenue for the operator of the service.

__NOTE: Because the content service is only a cache, redundancy and backups are not strictly necessary. A service operator can decide what level of potential downtime, in what scenario, may be acceptable given the cost savings associated with less redundancy.__

# Table of Contents
- [Up and Running](#up-and-running)
  - [Service Dependencies](#service-dependencies)
  - [Docker Compose](#docker-compose)
  - [Docker](#docker)
    - [Environment Variables](#environment-variables)
    - [Docker for Local Dev](#docker-for-local-dev)
  - [Available Images](#available-images)
    - [Official image (stable and tested)](#official-image-(stable-and-tested))
    - [Latest Release Image](#latest-release-image)
    - [Specific Release Image](#specific-release-image)
    - [Discovering existing releases](#discovering-existing-releases)
- [Overview](#overview)
    - [Developing](#developing)
    - [Tests](#tests)
    - [DB and ORM](#db-and-orm)
    - [Configuration](#configuration)
- [Contributing](#contributing)
- [License](#license)

# Up and Running 

## Service Dependencies
The Content Service depends on external services to run: 
* [IPFS](https://ipfs.io/)
* [Postgres](https://www.postgresql.org/)

## Docker Compose
[Docker Compose](https://docs.docker.com/compose/) is used for a bit more automated management of the service dependencies.  
**Make sure you have Docker and Docker-compose installed and operational.**

To run the application along with its services, run 
```
docker-compose -f docker-compose/docker-compose.yml up
```

*In development, it may be useful to use the `--build` flag to rebuild changes.*

## Docker
The Audius Content Service is an evolving FOSS project. The application is dockerized for the ease of development and deployment of our user community. To use these images you will need to have Docker installed and operational.

### Environment Variables 

Variables listed in [`default-config.json`]() can also be overridden via   
1.) environment variables, using a `:` delimiter for nested fields  
2.) Creating a `local-config.json` file with the `:` delimited keys as nested fields.  

The environment variables take the highest priority, then the `local-config.json`, then `default-config.json`

**ipfsHost** `Default: localhost`  
The host application uses to connect with IPFS

**ipfsPort** `Default: 6001`  
The port application uses to connect with IPFS

**ipfsPeerAddresses** `Default: /ip4/172.19.0.2/tcp/4001/ipfs/QmTbpbQx2x54KLY7EWYpHEhHxoHusiDKU6j2N2humSz2ji`  
IPFS peer addresses

**dbUrl** `Default: postgres://postgres:postgres@localhost:8432/audius_content_service`  
The postgres database connection url

**port** `Default: 8000`  
THe port the application run on

**logLevel** `Default: debug`  
TODO: Describe log levels


**web3ProviderUrl** `Default: "http://localhost:8545"`  
The web3 provider URL

**WAIT_HOSTS**  `Default: http://docker.for.mac.localhost:8545`  
The urls to wait for an open TCP connection before starting the applciation

### Docker for local dev
** WIP: Need to test fuicnationality of the following commands **  
The external services (postgres, & ipfs) must be running and 
accessible for the Content Service application to function. 
The following commands instantiate each service dependecy and the Content Service. 
If a service dependecy is already running, its setup can be skipped with the 
host and port correctly passed to the Content Service. 

*A docker network is recommended to isolate the container ports, but the ports are forwarded to the host network for debugging purposes*

**Create a Docker Network**  
```
docker network create content-service
```

**Start an IPFS Node Instance**  
```
docker run -d --network=content-service \
    --name=content-service-ipfs \ 
    ipfs/go-ipfs:release
```


**Start a Postgres Instance**  
```
docker run -d --network=content-service \
    --name=content-service-postgres \
    -p 4432:5432 \
    -e "POSTGRES_USER=postgres" \
    -e "POSTGRES_DB=audius_content_service" \
    -v postgres_data:/var/lib/postgresql/data/ \
    postgres:11.1
```

**Build & Run the Content Service**  
```
# Build the project locally
docker build -t audius/content-service .

# Run the Content Service in docker 
docker run -d --net-host \
    -v $(pwd):/usr/src/app \
    -e "dbUrl=postgres://postgres:postgres@content-service-postgres:5432/audius_content_service" \
    -e "ipfsHost=content-service-ipfs" \
    -e "ipfsPort=5001" \
    -e "redisHost=content-service-redis" \
    -e "redisPort=6379" \
    -e "WAIT_HOSTS=content-service-redis:6379,content-service-postgres:5432"
    audius/content-service
```


## Available Images

## Official image (stable and tested)
The Official Docker Image Repository is where Audius' official, stable image is maintained.

```
docker pull audius/content-service
```

## Latest Release Image
This is an image released from the latest master branch.

```
docker pull audius/content-service:latest
```

## Specific Release Image
This is an image with an associated with a release build that has been published to the audius docker repository. 
Check the [release notes](https://github.com/AudiusProject/audius-monorepo/releases) 
for details on each version.

```
docker pull audius/content-service:X.X.X
```

## Discovering existing releases
You can select the release you need from our GitHub Release Page. 
Here’s a description of our current development and versioning strategy.

**TODO: input dev/versioning strategy for publishing docker image**


# Overview

## Developing

When making changes, [nodemon](https://nodemon.io/) handles auto-restarting to load code
changes without having to manually restart the process.

## Tests

Tests can be run with the included script `./scripts/run-tests.sh` or via npm by running
`npm test`. The CircleCI configuration uses the same testing entry point.

## DB and ORM

The content service currently depends on postgres, but uses the Sequelize ORM which would
allow other databases to potentially be used in future. [Migrations](http://docs.sequelizejs.com/manual/tutorial/migrations.html) are run every time the
content service starts.

For full documentation on how to interact with the Sequelize models, including migrations,
see the [extensive documentation](http://docs.sequelizejs.com/) provided on the Sequelize
website.

## Configuration

All available configuration values are listed in default-config.json. The precedence order for
loading config values is as follows (in decreasing order of priority):
1) environment variables (ex. `ipfsPort=5001 node src/index.js`), 2) a local-config.json
file located in the root of the repository, and 3) values set in default-config.json. For
example, if ipfsPort were set via an environment variable and in `local-config.json`,
the value provided in the environment variable would be used.

# Contributing
TBD

# License
TBD

