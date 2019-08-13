Audius is working to create a fully decentralized community of artists, developers, and listeners collaborating to share and defend the world’s music.

This repository has all the pieces that make and support the audius protocol including smart contracts, services and other libraries.

### Audius Services

| Service                                                        | Description                                                                                       
| -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------
| [`creator-node`](Creator-Node-‐-Architecture)                  | Maintains the availability of users' content on IPFS including user metadata, images, and audio content
| [`discovery-provider`](Discovery-Provider--‐-Architecture)      | Indexes and stores the contents of the audius contracts on the ethereum blockchain for clients to query via an API
| [`identity-service`](Identity-Service)          | Stores encrypted auth ciphertexts, does Twitter oauth and relays transactions on behalf of users
| [`content-service`](Content-Service)            | Monitors Audius activity and intelligently caches content to increase availability

### Audius Smart Contracts & Libs

| Lib                                                        | Description                                                                                       
| -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------
| [`libs`](https://github.com/AudiusProject/audius-protocol/tree/master/libs)     | An easy interface to the distributed web and audius services: Identity Service, Discovery Provider, Creator Node
| [`contracts`](https://github.com/AudiusProject/audius-protocol/tree/master/contracts)         | The smart contracts being developed for the audius streaming protocol
| [`eth-contracts`](https://github.com/AudiusProject/audius-protocol/tree/master/eth-contracts) | The ethereum smart contracts being developed for the audius streaming protocol
