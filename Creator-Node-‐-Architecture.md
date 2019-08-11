# **What is an Audius Creator Node?**

An Audius Creator Node maintains the availability of creators' content on IPFS. The information stored includes Audius user metadata, images, and audio content.

# Table of Contents
- [Architecture](#architecture)
- [Data Model](#data-model)
- [API](#api)
- [Usage Example Flows](#usage-example-flows)

# Architecture

*The creator node is written in [NodeJS](https://nodejs.org). The node uses [FFMPEG](https://ffmpeg.org/ffmpeg.html) to process & segment tracks.*

**Web Server**

The creator node's core service is a web server with an HTTP API to process incoming requests and perform the following functions:

- user & track metadata upload
- user & track image upload
- user track file upload
- user & track associations with ETH contract values
    - All users and tracks are tied to Ethereum wallet addresses and unique IDs
- user & track data, metadata, and file retrieval

*The web server is an [Express app](https://expressjs.com/).*

**IPFS Node**

A creator node runs a dedicated [IPFS node](https://ipfs.io) to provide decentralized availability of all Audius creator content. The web server interacts with an IPFS node through the [JS IPFS API](https://github.com/ipfs/js-ipfs-http-client#api)

**Persistent Storage (Postgres)**

It stores all data in a SQL database and all images and metadata objects on its IPFS node. Each track is stored twice, once in persistent storage and second on a dedicated IPFS node, which is treated as ephemeral.

Pointers to all content and metadata stored in IPFS are persisted in the Postgres DB.

*Postgres is managed in the codebase using the [Sequelize](https://www.notion.so/audiusproject/Creator-Node-Architecture-Overview-92ab452368654bf5bd7c1a3178c27cd9#b513fd94f4fb4bb7aa2ff04eaa6319be) [ORM](https://sequelize.org/master/) which includes migrations, models and validations*

**Redis**

A [Redis client](https://redis.io/) is used for for resource locking, request rate limiting, and limited caching and key storage.

*Redis is managed in the codebase through the [ioredis](https://github.com/luin/ioredis) npm package*

**Track Segmenting**

As defined by the [Audius protocol](https://whitepaper.audius.co), the creator node segments all uploaded track files before storing/serving.

**Data Redundancy**

As defined by the [Audius protocol](https://whitepaper.audius.co), all creators are encouraged to store content redundantly across multiple nodes to maximize availability. Each node thus exposes sync functionality that a creator can use to transfer their metadata and files to another node. Metadata is transferred directly and files are transferred directly through the peer IPFS nodes.

Persistent storage can be cloud-backed (e.g. S3) or a local volume / directory.

# Data Model

**CNodeUser**

A CNodeUser object represents a creator node user, created for each Ethereum owner wallet address. All other data models are associated with a wallet indirectly through a CNodeUser.

**AudiusUser**

An AudiusUser object represents an Audius user on the Ethereum blockchain. It references Tracks for all track entries, references Files for coverArt, profilePic, and user metadata object, and redundantly holds the user metadata JSON object. Each AudiusUser is owned by a CNodeUser.

**Track**

A Track object represents an Audius track on the Ethereum blockchain. It references Files for coverArt and track metadata object, and redundantly holds the track metadata JSON object. Each Track is owned by an AudiusUser.

**File**

A File object holds the CID of the file pinned by the IPFS node, the name of the uploaded source file, and the file's storage path in the creator node's persistent storage. Each File is owned by a Track or AudiusUser.

**SessionToken**

A SessionToken object allows creator node clients permissioned access to their own data on that node, and blocks access to other CNodeUser's data. Each SessionToken is owned by a CNodeUser.

*All creator node objects are identified with UUIDs to account for the distributed nature of this data, allowing safe data transfer between nodes.*

# API

**CNodeUser**

- **POST /users**
Authorize a new CNodeUser to use the creator node, and enable all other data creation.
- **POST /users/login**
Given wallet address and valid signature for key associated with wallet, and creates session for future interaction with node.
- **POST /users/logout**
Given token, deletes node session for wallet.

**AudiusUser**

- **POST /audius_users**
Creates a new AudiusUser and makes metadata available on IPFS.
- **POST /audius_users/associate/{audiusUserUUID}**
Given node's audiusUserUUID and user's blockchainId, associates AudiusUser with blockchainId and ends the creation process.
- **PUT /audius_users/{blockchainId}**
Given user's blockchainId and updated user data, updates AudiusUser with new data, pins to IPFS, and returns new CID.

**Track**

- **POST /track_content**
Given uploaded track file, segments it into multiple files, stores each file in persistent storage, pins each file on IPFS node, and creates DB File entry.
- **POST /tracks**
Given track metadata, creates DB Track entry, pins metadata on IPFS assuming each track segment has already been created and pinned via above *POST /track_content*.
- **POST /tracks/associate/{trackUUID}**
Given trackUUID created from above *POST /tracks* and track's blockchainId, associates Track with blockchainId and ends creation process.
- **PUT /tracks/{blockchainId}**
Given track's blockchainId and updated track data, updates Track with new data, pins to IPFS, and returns new CID.
- **GET /tracks**
Given cnodeUserUUID, returns all corresponding Track entries.

**File**

- **POST /image_upload**
Given image file, save in persistent storage and to IPFS, then create DB File entry.
- **POST /metadata**
Given metadata JSON object, pin to IPFS and create DB metadata File entry.
- **GET /ipfs/{CID}**
Given IPFS CID, returns file stream if stored on node.

**NodeSync**

- **GET /export**
Given wallet array, returns all DB data including CNodeUser, AudiusUsers, Tracks, Files.
- **POST /sync**
Given wallet array and target creator node endpoint, fetches data export from endpoint for wallets, then stores all fetched data in DB. Peers to other node's IPFS node and pins to IPFS and stores in persistent storage.

**HealthCheck**

- **GET /health_check**

    Returns 200 if the web server and the db connection are both up

- **GET /version**
Returns creator node version data required for Audius protocol participation.

## Usage Example Flows

**Track Creation Flow**

1. POST /track_content Client uploads track file to creator node
    1. Receives back segment multihash array as proof of storage / availability
2. Client packages returned multihash array into track metadata object
3. POST /tracks Client uploads track metadata object to creator node
    1. Receives back metadata multihash as proof of storage / availability
4. Client uploads track metadata object to Audius blockchain
    1. Receives back blockchain track ID as proof of record
5. [POST /tracks/associate/:id] Client uploads blockchain track ID to creator node to prove blockchain upload of track
    1. Creator node associates blockchain track ID with previously created track
    2. this completes track creation process

**Track Update Flow**

1. Client posts any image files to [POST /image_upload] if image was changed and updates multihash in metadata object
2. [POST /metadata] Client uploads the new metadata to creator node and retrieves multihash
3. Client updates multihash on chain for track
    1. Receives the transaction receipt to confirm success transaction
4. [PUT /track/:id] Client put's the metadata to the track update endpoint, which will update the creator node db and make any associated changes now to mirror the blockchain