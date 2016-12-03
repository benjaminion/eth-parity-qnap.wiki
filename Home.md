# Home

## Introduction

By [popular](https://gitter.im/ethcore/parity?at=57fac0fb70fcb5db0c42167b) [demand](https://gitter.im/ethcore/parity?at=57f6c5d6d6251fd1269a659c), I'm documenting my adventures in setting up an Ethereum Parity node on a home NAS box. Planned scope of coverage is,
 * [Using Docker](https://github.com/benjaminion/eth-parity-qnap/wiki/Running-Parity-with-Docker) to run and manage the node
 * [Building your own](https://github.com/benjaminion/eth-parity-qnap/wiki/Building-your-own-Party-Docker-image#building-your-own-parity-docker-image) Docker image
 * [Linking to](https://github.com/benjaminion/eth-parity-qnap/wiki/Linking-to-ethstats.net#linking-to-ethstatsnet) ethstats.net
 * Setting up the Parity UI for access from the LAN
 * Setting up a [local instance](https://github.com/benjaminion/eth-parity-qnap/wiki/Running-MyEtherWallet-Locally#running-myetherwallet-locally) of [MyEtherWallet](https://myetherwallet.com)

Where I'm using Docker it should pretty much translate directly across to other Docker-supporting platforms, at least the command-line bits, but no promises.

There seems to a dearth of straightforward "how-to"s on this kind of stuff, although I did find [this] (https://medium.com/@preitsma/setting-up-a-parity-ethereum-node-in-docker-and-connect-safely-f881faa17686) very helpful in getting started. 

## The Hardware

The basic hardware is a [QNAP TS-253A](https://www.qnap.com/en-uk/product/model.php?II=211&ref=product_overview) NAS with 4GB memory. It has built-in support for Docker which is what makes hosting a node relatively straightforward. The processor is a quad-core Intel Celeron N3160 @ 1.60GHz - not the mightiest of beasts, but seems to be up to the job.

I started playing with all this just ahead of the Great [Ethereum Network Attacks](https://blog.ethereum.org/2016/09/22/ethereum-network-currently-undergoing-dos-attack/). My initial configuration with 2x3TB WD Red HDDs and 4GB memory was difficult to keep synced during that saga. I upgraded one of the disks to an [SSD](http://www.samsung.com/semiconductor/minisite/ssd/product/consumer/750evo.html), and I upgraded the memory to 8GB. Unfortunately, the memory upgrade turned out to be faulty, and this caused a [lot of instability](https://github.com/ethcore/parity/issues/3432) in Parity. I'm now back to the original 4GB memory, though I've kept the SSD, and everything is rock-solid.

As for networking, I'm on 56Kbit/s ADSL (10Kbit/s upload bandwidth). This seems sufficient for about 25 peers, perhaps more when the [state cleaning](https://www.reddit.com/r/ethereum/comments/5es5g4/a_state_clearing_faq/) is finished.

QNAP firmware version is 4.2.2 which offers a basic Linux shell via _busybox_.