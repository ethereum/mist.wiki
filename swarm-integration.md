## Simple way to run an isolated testnode or local cluster

Make sure you have `GOPATH` variable set. For example, on my system it is set to `~/dev/go/GOPATH`.

First checkout the swarm branch of the main go-ethereum repo and compile. 

```shell
$GOPATH/src/github.com/ethereum$ git clone https://github.com/ethereum/go-ethereum.git
$GOPATH/src/github.com/ethereum$ cd go-ethereum
$GOPATH/src/github.com/ethereum/go-ethereum$ git checkout swarm 
$GOPATH/src/github.com/ethereum/go-ethereum$ godep go build -v ./cmd/geth
```

The environment variables below are relevant and set to the following defaults:

```
export GETH_DIR=$GOPATH/src/github.com/ethereum/go-ethereum
export GETH=$GETH_DIR/geth
export SWARM_DIR=~/bzz
export SWARM_NETWORK_ID=322
```

* `GETH_DIR` points to your git working copy (given `GOPATH` its standardly under `$GOPATH/src/github.com/ethereum/go-ethereum`)
* `GETH` points to the `geth` executable compiled from the swarm branch. If you have systemwide install or use multiple geths you may need to change this, otherwise it is assumed you compile to the working copy of the repo.
* `SWARM_DIR` is the root directory for all swarm related stuff, logs, configs, as well as geth datadirs, make sure this dir is on a device with sufficient disk space
* `SWARM_NETWORK_ID`: this is by default the network id of the swarm testnet. If you run your own swarm, you need to change it, choose a number that is not likely chosen by others to avoid others joining you.

Make sure you are happy with them, otherwise change them, in which case best to put these lines in your `~/.profile`.

The cluster is controlled by the `swarm` command in `$GETH_DIR/swarm/cmd/swarm/swarm`. 
make sure this is in your PATH (e.g., `sudo ln -sf $GETH_DIR/swarm/cmd/swarm/swarm /usr/local/bin/swarm`)

To bootstrap a local swarm node: 

```shell
swarm init 1
```

putting 20 instead of 1 brings up a local cluster of 20 nodes and connect them appropriately.
`swarm init` will wipe all databases.

To stop and restart nodes:

```
swarm stop all
swarm stop 00
swarm restart all
swarm restart 00
```



## Resources




* [swarm public site via gateway](http://swarm-gateways.net/bzz:/swarm/) links to papers, talks, slides, resources
* [roadmap, POC series tentative schedule](https://github.com/ethereum/go-ethereum/wiki/swarm---POC-series)
* [roadmap TODO by topic](https://github.com/ethereum/go-ethereum/wiki/swarm-roadmap)
* [source code in swarm branch](http://web3.download/bzz:/swarm/)
* [testnet on azure cluster: network monitor](http://stats.ens.domains/)
* [swarm issues on github](https://github.com/ethereum/go-ethereum/issues?q=is%3Aopen+is%3Aissue+label%3Aswarm)
* [detailed install](https://gist.github.com/zelig/ebe6b907d6483ef69d19)

