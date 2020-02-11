# What is an Audius Creator Node?

An Audius Creator Node maintains the availability of creators' content on IPFS. The information stored includes audius user metadata, images, and audio content. The content is backed by either aws S3 or a local directory.


_Note: In the future, the service will be extended to handle proxy re-encryption requests from end-user clients and support other storage backends._

Staging: [creatornode.staging.audius.co](https://creatornode.staging.audius.co)  
Production: [creatornode.audius.co](https://creatornode.audius.co)

# Table of Contents
- [Up and Running](#up-and-running)
  - [Service Dependencies](#service-dependencies)
  - [Docker Compose](#docker-compose)
  - [Docker](#docker)
    - [Environment Variables](#environment-variables)
    - [Docker for Local Dev](#docker-for-local-dev)
  - [Running with a persistent local volume](#running-with-a-persistent-local-volume)
  - [Running with s3](#running-with-s3)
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
    - [Usage](#Usage)
- [Contributing](#contributing)
- [License](#license)

# Up and Running 

## Service Dependencies
The Creator Node depends on external services to run: 
* [IPFS](https://ipfs.io/)
* [Postgres](https://www.postgresql.org/)
* [Redis](https://redis.io/)

## Docker Compose
[Docker Compose](https://docs.docker.com/compose/) is used for a bit more automated management of the service dependencies.  
**Make sure you have Docker and Docker-compose installed and operational.**

To start the creator node along with its services, run 
```
docker-compose -f docker-compose/docker-compose.yml up
```

*In development, it may be useful to use the `--build` flag to rebuild changes.*

## Docker
The Audius Creator Node is an evolving FOSS project. The application is dockerized for the ease of development and deployment of our user community. To use these images you will need to have Docker installed and operational.

### Environment Variables 

Variables listed in [`default-config.json`]() can also be overridden via   
1.) Environment variables using a `:` delimiter for nested fields.  
2.) Creating a `local-config.json` file with the `:` delimited keys as nested fields.  

The environment variables take the highest priority, then the `local-config.json`, then `default-config.json`

#### Required environment variables

**ipfsClusterIP**  `Default: 127.0.0.1`  
The IP address of the node in the kube cluster running ipfs to expose it so outside nodes can peer into it.

**ipfsClusterPort**  `Default: 0`  
The port of the node in the kube cluster running ipfs to expose it so outside nodes can peer into it

**delegateOwnerWallet**  `Default: null`  
This required environment variable is the public wallet address of the service provider running this service

**delegatePrivateKey**  `Default: null`  
This required environment variable is the private key of the service provider running this service

**spOwnerWallet**  `Default: wallet used by SP to register SP on chain`  
This required evnironment variable is the owner wallet that owns Audius tokens and registered this service, not to be confused with the `delegateOwnerWallet`

#### Optional environment variables

**storagePath** `default: './file_storage'`  
The local storage path for content. Note, if the env vars: `awsBucket`, `awsAccessKeyId`, `awsSecretAccessKey` are defined then aws s3 will take precedence as the content storage. 

**port**  `Default: 4000`  
This optional environment variable defined the port the application uses to expose its API. 
If it is not specified, then the default port of `4000` will be used.

**logLevel**  `Default: debug`  
The npm package [bunyan](https://www.npmjs.com/package/bunyan) is used for logging. The [log level options](https://github.com/trentm/node-bunyan#levels) of the application are defined the the [library's documentation](https://github.com/trentm/node-bunyan)

**ipfsHost**  `Default: localhost`  
This optional environment variable is used in conjunction with `ipfsPort` to connect the application 
with an ipfs client. This variable will indicate the host on which the ipfs client is running. 
If it is not specified, then the default value of `localhost` will be used.

**ipfsPort**  `Default: 5001`  
This optional environment variable is used in conjunction with `ipfstHost` to connect the application with a 
ipfs client. This variable will indicate the port on which the ipfs client is running. 
If it is not specified, then the default port of `4379` will be used.

**dbUrl**  `Default: postgres://postgres:postgres@localhost:4432/audius_creator_node`  
This optional environment variable is used to define the postgres database url passed to the 
[sequelize constructor](http://docs.sequelizejs.com/class/lib/sequelize.js~Sequelize.html#instance-constructor-constructor). 
If it is not specified, then the default value of `postgres://postgres:postgres@localhost:4432/audius_creator_node` will be used.
Note that the pg user and password are passed as part of the `dbUrl`. 

**redisHost**  `Default: localhost`  
This optional environment variable is used in conjunction with `redisPort` to connect the application 
with a redis client. This variable will indicate the host on which the redis client is running. 
If it is not specified, then the default value of `localhost` will be used.

**redisPort**  `Default: 4379`  
This optional environment variable is used in conjunction with `redistHost` to connect the application with a 
redis client. This variable will indicate the port on which the redis client is running. 
If it is not specified, then the default port of `4379` will be used.

**rateLimiting:audiusUserReqLimit**  `Default: 3000`
This optional environment variable is used to define the maximum number of request per hour per ip.
The rate limiter is applied to the `/audius_user` endpoint. 
If it is not specified, then the value of `3000` will be used.

**rateLimiting:userReqLimit**  `Default: 3000`  
This optional environment variable is used to define the maximum number of request per hour per ip.
The rate limiter is applied to the `/users` endpoint. 
If it is not specified, then the value of `3000` will be used.

**rateLimiting:metadataReqLimit**  `Default: 3000`  
This optional environment variable is used to define the maximum number of request per hour per ip.
The rate limiter is applied to the `/metadata` endpoint. 
If it is not specified, then the value of `3000` will be used.

**rateLimiting:imageReqLimit**  `Default: 6000`  
This optional environment variable is used to define the maximum number of request per hour per ip.
The rate limiter is applied to the `/image_upload` endpoint. 
If it is not specified, then the value of `6000` will be used.

**rateLimiting:trackReqLimit**  `Default: 6000`
This optional environment variable is used to define the maximum number of request per hour per ip.
The rate limiter is applied to the `/track*` endpoint. 
If it is not specified, then the value of `6000` will be used.

**maxAudioFileSizeBytes**  `Default: 1000000000`  
This optional environment variable is used to define the maximum audio file size that can be uploaded in bytes.
If it is not specified, then the value of `1000000000` will be used. Note that by default: 1,000,000,000 bytes = 1GB

**maxMemoryFileSizeBytes**  `Default: 100000000`  
This optional environment variable is used to define the maximum memory file size that can be uploaded in bytes.
If it is not specified, then the value of `100000000` will be used. Note that by default: 100,000,000 bytes = 100MB

**WAIT_HOSTS**  `Default: 0.0.0.0:5432,0.0.0.0:6379`  
This optional environment variable is used to define the host:port pairs that the application waits for 
TCP port connection to before starting. The [wait script](https://github.com/ufoscout/docker-compose-wait) uses these
env vars. If not declared, the script executes without waiting.

#### Development-specific environment variables

**ethProviderUrl**  
Not to be used by service providers. URL of the ethereum provider to make contract calls

**ethNetworkId**  
Not to be used by service providers. Network Id of the ethereum provider to make contract calls

**ethTokenAddress**  
Not to be used by service providers. Address of the Audius token contract on Ethereum

**ethRegistryAddress**  
Not to be used by service providers. Address of the Audius registry on Ethereum

**ethOwnerWallet**  
Not to be used by service providers. Wallet used by Audius to deploy contracts

**debounceTime**  
Not to be used by service providers. Time to debounce between `/sync` requests

**discoveryProviderWhitelist**  
Not to be used by service providers. Whitelisted discovery providers to select from (comma-separated)

**userMetadataNode**
Not to be used by service providers. Boolean to indicate if this node is of type "user metadata node".



### Docker for local dev
The external services (redis, postgres, & ipfs) must be running and 
accessible for the creator node application to function. 
The following commands instantiate each service dependecy and the creator node. 
If a service dependecy is already running, it's setup can be skipping with the 
host and port correctly passed to the creator node. 

*A docker network is recommended to isolate the container ports, but the ports are forwarded to the host network for debugging*

**Create a Docker Network**  
```
docker network create creator-node
```

**Start an IPFS Node Instance**  
```
docker run -d --network=creator-node \
    --name=disc-prov-ipfs \ 
    ipfs/go-ipfs:release
```

**Start a Redis Instance**  
```
docker run -d --network=creator-node \
    --name=creator-node-redis \
    -p 4379:6379 \
    redis:5.0.4
```

**Start a Postgres Instance**  
```
docker run -d --network=creator-node \
    --name=creator-node-redis \
    -p 4432:5432 \
    -e "POSTGRES_USER=postgres" \
    -e "POSTGRES_DB=audius_creator_node" \
    -v postgres_data:/var/lib/postgresql/data/ \
    postgres:11.1
```

**Build & Run the Creator Node**  
```
# Build the project locally
docker build -t audius/creator-node .

# Run the creator node in docker 
docker run -d --net-host \
    -v $(pwd):/usr/src/app \
    -v file_storage:/file_storage \
    -e "dbUrl=postgres://postgres:postgres@creator-node-postgres:5432/audius_creator_node" \
    -e "ipfsHost=creator-node-ipfs" \
    -e "ipfsPort=5001" \
    -e "redisHost=creator-node-redis" \
    -e "redisPort=6379" \
    -e "WAIT_HOSTS=creator-node-redis:6379,creator-node-postgres:5432"
    audius/creator-node
```

## Running with a persistent local volume
The applcation runs by default by saving the content to a local path `/file_storage`.
The path can be change by updating the environmnet variable `storagePath` 
via [env vars](#environment-variables) or by creating/editing the `local-config.json`

Note: If running w/ docker, create a volume and attach it to the container at the 
storagePath so that content persists between container restarts
```
docker volume create <FILE_VOLUME_NAME>
docker run -p <EXTERNAL_HOST_PORT>:8000 \ 
    --mount source=<FILE_VOLUME_NAME>,target=/file_storage \
    -d repository/audius-creator-node
```

## Running with s3
To use aws S3 as the storage backing, define the following variables in the config: `awsBucket`, `awsAccessKeyId`, `awsSecretAccessKey`
These can be assigned by updating via [env vars](#environment-variables) or by creating/editing the `local-config.json`

Note: If running w/ docker, add the enviroment variables as follows
```
docker run --env awsBucket=<AWS_BUCKET_NAME>  \
    --env awsAccessKeyId=<AWS_ACCESS_KEY_ID>  \
    --env awsSecretAccessKey=<AWS_SECRET_ACCESS_KEY> 
    -p <EXTERNAL_HOST_PORT>:8000 
    -d repository/audius-creator-node
```

## Available Images

## Official image (stable and tested)
The Official Docker Image Repository is where Audius' official, stable image is maintained.

```
docker pull audius/creator-node
```

## Latest Release Image
This is an image released from the latest master branch.

```
docker pull audius/creator-node:latest
```

## Specific Release Image
This is an image with an associated with a release build that has been published to the audius docker repository. 
Check the [release notes](https://github.com/AudiusProject/audius-monorepo/releases) 
for details on each version.

```
docker pull audius/creator-node:X.X.X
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

Tests can be run with the included script `./scripts/run-tests.sh` or via npm by running `npm test`. 

To run the tests and see the code coverage, run `nyc npm run test`, or the npm script alias `npm run coverage`. These commands will output coverage results in the folder `./.nyc_output` (you may ignore; not very readable). You may also run `npm run report` to generate static html files that visually represent each tested file's code coverage. These html files will be stored in the folder `./coverage`.

The CircleCI configuration uses the same testing entry point.

## DB and ORM

The creator node currently depends on postgres, but uses the Sequelize ORM which would
allow other databases to potentially be used in future. [Migrations](http://docs.sequelizejs.com/manual/tutorial/migrations.html) are run every time the
creator node starts.

For full documentation on how to interact with the Sequelize models, including migrations,
see the [extensive documentation](http://docs.sequelizejs.com/) provided on the Sequelize
website.

## Configuration

All available configuration values are listed in default-config.json. The precedence order for
loading config values is as follows (in decreasing order of priority):  
1) environment variables (ex. `storagePath=./ipfs_repository node src/index.js`)  
2) a local-config.jsonfile located in the root of the repository  
3) values set in default-config.json.  
For example, if storagePath were set via an environment variable and in `local-config.json`,
the value provided in the environment variable would be used.

If both storagePath and awsBucket are set, awsBucket and AWS credentials will be used over
local storage. This is relevant to the Docker configuration below.

# Usage

Below is a sample of useful commands that use the `httpie` (brew install httpie) client interface.
This is a work in progress, and should be moved to a more permanent documentation platform.

```
# create signature
$ node
> // begin node
const sigUtil = require('eth-sig-util')
const { createStarterUser, testEthereumConstants } = require('./test/lib/dataSeeds')
const ts = Math.round((new Date()).getTime() / 1000)
const data = 'This is a message:' + ts.toString()
const signature = sigUtil.personalSign(Buffer.from(testEthereumConstants.privKeyHex, 'hex'), { data })
> data
'This is a message:1556128758'
> signature
'0xd48b32ae0d6f32a5aa55ffb41c7c262243e76f775f4b82976631984bb1f5ab0e02d2390fbdd189848f81d2ec1e862489c266aec2fe03897453704ba4e88a07221b'
>  // end node

# constants from ./test/lib/dataSeeds.js
PUB_KEY=0xadD36bad12002f1097Cdb7eE24085C28e960FC32
PRIV_KEY_HEX=acd6db99f7354043bf7a14a4fbb81b348e028717933eda978afd97b3e80cf1da
# from node session
DATA='This is a message:1556128758'
SIGNATURE='0xd48b32ae0d6f32a5aa55ffb41c7c262243e76f775f4b82976631984bb1f5ab0e02d2390fbdd189848f81d2ec1e862489c266aec2fe03897453704ba4e88a07221b'
```

USERS
```
# create user
http localhost:4000/users walletAddress="$PUB_KEY"

# login user
# note we use `jq` (brew install jq)
# to unpack returned json and bind to env var
SESSION_TOKEN=$(http localhost:4000/users/login data="$DATA" signature="$SIGNATURE" | jq -r .sessionToken)

# logout user
http POST localhost:4000/users/logout X-Session-ID:$SESSION_TOKEN
```

TRACKS
```
# upload track
http -f POST localhost:4000/track_content X-Session-ID:$SESSION_TOKEN file@test/testTrack.mp3 fileDir='file_storage'
...
{
    "track_segments": [
        {
            "duration": "11.882667",
            "multihash": "QmShxEN43D7YCJkQ22aS4CV8wXQ6Mi613tTzXiAJmg2bjt"
        },
        {
            "duration": "11.946667",
            "multihash": "QmcwfU2tK8PtYEeuZ6Kj563BCrAWWGNBpYoBAvtcyFM43g"
        },
        ...,
        {
            "duration": "11.946667",
            "multihash": "Qma8chHPgVgMYKHnE2K7ttE8rnjeH9ZvBxfJcXBwRWtL4e"
        },
        {
            "duration": "7.424000",
            "multihash": "QmeXQmzzVYALQFo1fvzUM3LfMfMEyyPkj9hjHYH13U6SRm"
        }
    ]
}
```