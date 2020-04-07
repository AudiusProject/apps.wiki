Below is a list of links and resources to help you get started running Audius services. 

**NOTE** - Kubernetes is the preferred method of running production infrastructure. While docker-compose files are available and are good for gaining familiarity with the service, it's not the recommended method of running on production. To run a simple single-machine Kubernetes cluster, [this simple setup guide](https://github.com/AudiusProject/audius-k8s-manifests/blob/master/cluster-setup.md) may also be helpful.

## Wallet Management
Before running a service, it's important to understand wallet management. Before registering a service the wallet address is validated on chain. At the moment, Audius contracts enforce a 1-1 relationship between wallet funded with tokens and a service. If a wallet address has already been registered on chain, the registration step in the Service Provider Dashboard will error. To get around this, every service should be registered with a unique wallet address. For example, if you want to register a discovery provider and a creator node, you'll have to have two wallets each with test Audius tokens to stake with available via Metamask.

Audius will also expose the option to register a delegate wallet address in the service provider dashboard so the wallet and private key attached to the service have not have to store tokens and the wallet containing tokens is not associated with the running service directly. This protects against the possibility of token loss because your actual wallet private key is not exposed to the service.

## Creator Node

**Prerequisites**: must be running IPFS node. A script is provided for your convenience locally at [https://github.com/AudiusProject/audius-protocol/blob/master/libs/scripts/ipfs.sh](https://github.com/AudiusProject/audius-protocol/blob/master/libs/scripts/ipfs.sh). You can run it with the command `./libs/scripts/ipfs.sh up <container name>` The Kubernetes manifest comes with an IPFS deployment included

Code available at [https://github.com/AudiusProject/audius-protocol/tree/master/creator-node](https://github.com/AudiusProject/audius-protocol/tree/master/creator-node)

**Configs & environment variables**

Full schema and explanation for all environment variables available at [https://github.com/AudiusProject/audius-protocol/blob/master/creator-node/src/config.js](https://github.com/AudiusProject/audius-protocol/blob/master/creator-node/src/config.js)

[https://github.com/AudiusProject/audius-protocol/wiki/Creator-Node-‐-How-to-run#environment-variables](https://github.com/AudiusProject/audius-protocol/wiki/Creator-Node-%E2%80%90-How-to-run#environment-variables)

Default values are set in [https://github.com/AudiusProject/audius-protocol/blob/master/creator-node/default-config.json](https://github.com/AudiusProject/audius-protocol/blob/master/creator-node/default-config.json)

**How to run using docker-compose** [DEVELOPMENT ONLY, NOT RECOMMENDED FOR PRODUCTION]

With IPFS running, you can run docker-compose with the following command from the audius-protocol/creator-node/ directory

`docker-compose -f docker-compose/docker-compose.full.yml up --build`

[https://github.com/AudiusProject/audius-protocol/blob/master/creator-node/docker-compose/docker-compose.full.yml](https://github.com/AudiusProject/audius-protocol/blob/master/creator-node/docker-compose/docker-compose.full.yml)

**How to run using Kubernetes** [PRODUCTION]

Instructions to run the Creator Node on Kubernetes are in the audius-k8s-manifests repo README

[https://github.com/AudiusProject/audius-k8s-manifests#creator-node](https://github.com/AudiusProject/audius-k8s-manifests#creator-node)

[https://github.com/AudiusProject/audius-k8s-manifests/tree/master/audius/creator-node](https://github.com/AudiusProject/audius-k8s-manifests/tree/master/audius/creator-node)

## Discovery Provider

**Prerequisites**: must be running IPFS node. A docker-compose file is provided for your convenience locally at [https://github.com/AudiusProject/audius-protocol/blob/master/discovery-provider/docker-compose.ipfs.yml](https://github.com/AudiusProject/audius-protocol/blob/master/discovery-provider/docker-compose.ipfs.yml). The Kubernetes manifest comes with an IPFS deployment included

Code available at [https://github.com/AudiusProject/audius-protocol/tree/master/discovery-provider](https://github.com/AudiusProject/audius-protocol/tree/master/discovery-provider)

**Configs & environment variables**

**NOTE** - env vars in discovery provider are in the format `audius_<section>_<property>`. See wiki for full scheme and explanation for all variables at [https://github.com/AudiusProject/audius-protocol/wiki/Discovery-Provider-‐-How-to-run#environment-variables](https://github.com/AudiusProject/audius-protocol/wiki/Discovery-Provider-%E2%80%90-How-to-run#environment-variables)

Default values for environment variables available at  [https://github.com/AudiusProject/audius-protocol/blob/master/discovery-provider/default_config.ini](https://github.com/AudiusProject/audius-protocol/blob/master/discovery-provider/default_config.ini)

**How to run using docker-compose**[DEVELOPMENT ONLY, NOT RECOMMENDED FOR PRODUCTION]

With IPFS running, you can run docker-compose with the following command from the `audius-protocol/discovery-provider/` directory

`docker-compose -f docker-compose.base.yml -f docker-compose.dev.yml  up —build`

There are actually two docker-compose files that combine to run a discovery provider

Redis and PG dependency - [https://github.com/AudiusProject/audius-protocol/blob/master/discovery-provider/docker-compose.base.yml](https://github.com/AudiusProject/audius-protocol/blob/master/discovery-provider/docker-compose.base.yml)

Celery beat and worker, web server - [https://github.com/AudiusProject/audius-protocol/blob/master/discovery-provider/docker-compose.dev.yml](https://github.com/AudiusProject/audius-protocol/blob/master/discovery-provider/docker-compose.dev.yml)

**How to run using Kubernetes** [PRODUCTION]

Instructions to run the Discovery Provider on Kubernetes are in the audius-k8s-manifests repo README

[https://github.com/AudiusProject/audius-k8s-manifests#discovery-provider](https://github.com/AudiusProject/audius-k8s-manifests#discovery-provider)

[https://github.com/AudiusProject/audius-k8s-manifests/tree/master/audius/discovery-provider](https://github.com/AudiusProject/audius-k8s-manifests/tree/master/audius/discovery-provider)