| name | details | 
|--|--|
| **Oficial installation docs** |  https://docs.avax.network/nodes/build/run-avalanche-node-manually/ |
| **Servers** | url: [emin.tradingstrategy.com](http://emin.tradingstrategy.com/) <br> ip: 168.119.211.163 |
| **Installation Paths** | ~/.avalanchego |
| **Config Files** | ~/.avalanchego/configs/node.json  |
| **Start Service** | sudo systemctl start avalanchego |
| **Stop Service** | sudo systemctl stop avalanchego  |
| **Check Logs** | sudo journalctl -u avalanchego -f  |
| **RPC check**| ```shell curl -X POST --data '{ "jsonrpc":"2.0", "id"     :1, "method" :"info.isBootstrapped", "params": { "chain":"X" }}' -H 'content-type:application/json;' 127.0.0.1:9650/ext/info``` |
| **How to Upgrade** | sudo apt update |
| **Github config check** | https://github.com/tradingstrategy-ai/ethereum-blockchain-docker-compose/tree/master/avalanche  |
| **Other stuff** |  |