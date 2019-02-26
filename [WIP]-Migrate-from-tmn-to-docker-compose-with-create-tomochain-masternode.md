Create-tomochain-masternode is a cli wizard that generates a working docker-compose configuration to run a TomoChain masternode candidate.

You can found its documentation [here](https://docs.tomochain.com/masternode/create-tomochain-masternode).

Most of the current masternode owners use our older tool tmn who has proved to not be flexible to maintain.

This guide will help you make the transition without losing your node data.

## Base scenario

Let's say that we are running a masternode called `hanoi` with tmn on a standard ubuntu machine.

The command to start it would be:

```
tmn start --name hanoi --net mainnet --pkey [private key]
```

And it would create the following:

- Some configuration files over at `$HOME/.config/tmn`
- A docker volume called `hanoi_chaindata`
- A docker network called `hanoi_tmn`
- A docker container called `hanoi_tomochain`

## What should we keep?

Out of all that stuff, what interest us is the volume only. All the rest will be (and can be) recreated easily.

The usual way to remove a node would be to run `tmn remove` but it would also remove the volume. 

What we need to do is clean tmn manually.
Remove everything except the volume.

## Cleaning tmn

Before cleaning, stop your node.

```
tmn stop
```

Then remove tmn configuration.

```
rm -rf $HOME/.config/tmn
```

Remove tmn docker container.

```
docker stop hanoi_tomochain
docker rm hanoi_tomochain
```

Remove the docker network used by tmn.

```
docker network rm hanoi_tmn
```

[WIP]