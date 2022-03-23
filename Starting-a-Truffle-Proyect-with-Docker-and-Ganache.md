Setup `docker-compose.yml` file with necessary services

setup `connect_to_docker.sh` file to connect to different docker containers

create folders:
- ganache
- contracts

## Start Ganache
Start node project
```
yarn init
```

install ganache
```
yarn add ganache
```

setup `package.json` to expose ganache in order to connect to truffle project, add: 
```
"ganache": "npx ganache-cli -v -h 0.0.0.0 -i='1337' -d -e 1000000000000 --gasLimit 0x7a1200"
```
or 
```
"ganache": "npx ganache-cli -v --db='./build/data/save/' -h 0.0.0.0 -i='1337' -d --mnemonic=\"${GANACHE_SEED_PHRASE}\" -e 1000000000000 --gasLimit 0x7a1200",
```
to `scripts`

## Start truffle project
For an easy start, we will use the Moonbeam truffle box
install truffle
```
yarn add truffle
```
unbox the Moonbeam truffle box
```
truffle unbox PureStake/moonbeam-truffle-box
```
accept everything (it will overwrite some stuff, but there is no problem
Reconfigure truffle-config: For me, I like:
```
network_id: 1337
```
and the ganache RPC should be
```
http://ganache:8545/
````


## Interesting links
[Eattheblocks: It has a Fork Mainnet tutorial](https://eattheblocks.com/getting-started-with-ganache-v7/) 

[Ganache-cli API reference](https://github.com/trufflesuite/ganache-cli-archive/blob/master/README.md)

[TofuNFT verifier](https://tofunft.com/tools/validator)

[MerkleTree Proof Generator](https://github.com/miguelmota/merkletreejs[merkletreejs])