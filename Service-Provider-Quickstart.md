Below is a list of links and resources to help you get started running Audius services. 

**NOTE** - Kubernetes is the preferred method of running production infrastructure. While docker-compose files are available and are good for gaining familiarity with the service, it's not the recommended method of running on production. To run a simple single-machine Kubernetes cluster, [this simple setup guide](https://github.com/AudiusProject/audius-k8s-manifests/blob/master/cluster-setup.md) may also be helpful.

## Wallet Management
Before running a service, it's important to understand wallet management. There are two kinds of wallets: "owner wallets" and "delegate wallets". Owner wallets are generally the wallets holding Audius tokens and are the source where token stake for services come from. "Delegate wallets" are wallets that are registered on chain and also exposed to your service via environment variables. A public key and signature is returned from each service based on the delegate wallet. The private key is never returned in responses.

The intention is to be able to verify identity of a service based on the wallet registered on chain. This allows services to self identity as well as verify the identity of other nodes in the system. Having two separate wallets for holding tokens vs establishing identity keeps the separation between a wallet with value vs a functional wallet.

It's recommended that even if you have the same "owner wallet" for all your services, you use a distinct "delegate wallet" for each service.

## Content Node

**Prerequisites**: must be running IPFS node. A script is provided for your convenience locally at [https://github.com/AudiusProject/audius-protocol/blob/master/libs/scripts/ipfs.sh](https://github.com/AudiusProject/audius-protocol/blob/master/libs/scripts/ipfs.sh). You can run it with the command `./libs/scripts/ipfs.sh up <container name>` The Kubernetes manifest comes with an IPFS deployment included

Code available at [https://github.com/AudiusProject/audius-protocol/tree/master/creator-node](https://github.com/AudiusProject/audius-protocol/tree/master/creator-node)

**Configs & environment variables**

Full schema and explanation for all environment variables available at [https://github.com/AudiusProject/audius-protocol/blob/master/creator-node/src/config.js](https://github.com/AudiusProject/audius-protocol/blob/master/creator-node/src/config.js)

[https://github.com/AudiusProject/audius-protocol/wiki/Content-Node-‐-How-to-run#environment-variables](https://github.com/AudiusProject/audius-protocol/wiki/Content-Node-%E2%80%90-How-to-run#environment-variables)

Default values are set in [https://github.com/AudiusProject/audius-protocol/blob/master/creator-node/default-config.json](https://github.com/AudiusProject/audius-protocol/blob/master/creator-node/default-config.json)

**How to run using Kubernetes**

Instructions to run the Content Node on Kubernetes are in the audius-k8s-manifests repo README

[https://github.com/AudiusProject/audius-k8s-manifests#creator-node](https://github.com/AudiusProject/audius-k8s-manifests#creator-node)

[https://github.com/AudiusProject/audius-k8s-manifests/tree/master/audius/creator-node](https://github.com/AudiusProject/audius-k8s-manifests/tree/master/audius/creator-node)

## Discovery Node

Code available at [https://github.com/AudiusProject/audius-protocol/tree/master/discovery-provider](https://github.com/AudiusProject/audius-protocol/tree/master/discovery-provider)

**Configs & environment variables**

**NOTE** - env vars in discovery node are in the format `audius_<section>_<property>`. See wiki for full scheme and explanation for all variables at [https://github.com/AudiusProject/audius-protocol/wiki/Discovery-Node-‐-How-to-run#environment-variables](https://github.com/AudiusProject/audius-protocol/wiki/Discovery-Node-%E2%80%90-How-to-run#environment-variables)

Default values for environment variables available at  [https://github.com/AudiusProject/audius-protocol/blob/master/discovery-provider/default_config.ini](https://github.com/AudiusProject/audius-protocol/blob/master/discovery-provider/default_config.ini)

**How to run using Kubernetes**

Instructions to run the Discovery Node on Kubernetes are in the audius-k8s-manifests repo README

[https://github.com/AudiusProject/audius-k8s-manifests#discovery-provider](https://github.com/AudiusProject/audius-k8s-manifests#discovery-provider)

[https://github.com/AudiusProject/audius-k8s-manifests/tree/master/audius/discovery-provider](https://github.com/AudiusProject/audius-k8s-manifests/tree/master/audius/discovery-provider)