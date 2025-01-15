1. Build Chain Project 

## Environment Setup 

### Install Go 
First of all, you need to install Go to run a node using following commands. 
 ```shell
  wget https://go.dev/dl/go1.21.1.linux-amd64.tar.gz 
  rm -rf /usr/local/go && tar -C /usr/local -xzf go1.21.1.linux-amd64.tar.gz 
  export PATH=$PATH:/usr/local/go/bin:/root/go/bin 
```

### Install other packages  
```shell
apt-get install make build-essential gcc git jq chrony -y 
```

### Configuration 
Set Maintenance and Vault 1~Vault 5 wallet addresses in `nxqconfig.json` and `nxqconfig.go` files in `nxqconfig` package. 
```go
// nxconfig.go 
package nxqconfig 

// NexQloud Config 

const ( 
    MaintenanceWallet = "nxq1f76z635pq0l0avtqac4uu8tll0vedx8g28h2kc" 
    Vault1Wallet = "nxq1y62xfyv7e2rhpevx8xgdfw535u5axuzyfzxjez" 
    Vault2Wallet = "nxq1a2sspecr5hh5q70t9j6putc57f37k5s9gdk9tt" 
    Vault3Wallet = "nxq15g3patvhxzl0yzhtjyfpyzzuwkje2y0583pjma" 
    Vault4Wallet = "nxq1t4p2upwxqdhxlk96qdvqyk8z0fu024n4z4v6dl" 
    Vault5Wallet = "nxq17lrmazk8ek7fx8etcgl06kc0sppfv4yvnvspm0" 
    GasCollector = "nxq1usgzaq4gmgm3wwmlhw7lhwfkcpqr59zp5xmmd4" 
    ContractAddress = "0xE9ca1aD76E72b33088C1284C4398F950f69899b8" 
    MinValidatorToken = 1 
    MinValidatorNFTBalance = 5 
) 
```
 

```json
// nxconfig.json 

{ 

  "MaintenanceWallet": "nxq1f76z635pq0l0avtqac4uu8tll0vedx8g28h2kc", 

  "ContractAddress": "0xE9ca1aD76E72b33088C1284C4398F950f69899b8", 

  "MinValidatorToken": 1, 

  "MinValidatorNFTBalance": 5 

} 
```
- Run Blockchain 
- Run Seed Node 

### Compile and install chain project of seed node

```shell
cd /root/chain 
make install 
/root/chain/run_seed.sh init 
```
 
To register a service for this node, create a file (`/etc/systemd/system/chain.service`) with following content 

```
[Unit] 
Description=NexQloud 
After=network.target 

[Service] 
Type=Simple 
User=root 
ExecStart=/root/chain/run_seed.sh 
Restart=always 
RestartSec=3 
LimitNOFILE=4096 

[Install] 
WantedBy=multi-user.target 
```
 
### Should enable and start service using following commands 

```shell 
systemctl enable chain 
systemctl daemon-reload 
systemctl start chain 
```
 
### Check if node is running using following command. 

```shell
systemctl status chain 
```

If output says "active (running)", the node is running properly. 

Run Peer Node 

Update seed node address in “run_peer.sh” file. 

### Compile and install chain project. 
```shell
cd /root/chain 
make install 
/root/chain/run_peer.sh init 
```
 
To register a service for this node, create a file (`/etc/systemd/system/chain.service`) with following content 
```
[Unit] 
Description=NexQloud 
After=network.target 

[Service] 
Type=Simple 
User=root 
ExecStart=/root/chain/run_peer.sh 
Restart=always 
RestartSec=3 
LimitNOFILE=4096  

[Install] 
WantedBy=multi-user.target 
```

### Should enable and start service using following commands 

```shell
systemctl enable chain 
systemctl daemon-reload 
systemctl start chain 
```

### Check if node is running using following command.  
```
systemctl status chain 
```

If output says "active (running)", the node is running properly. 


## Becoming a validator 
Check wallet address & balanc

### Check wallet address in keyring. 
```shell
nxqd keys show mykey -a 
``` 
### Check the balance of this wallet. 
```shell
nxqd q bank balances <your_nxq_address>
```

If balance is "0", you should transfer tokens to this wallet address. 
If not, you can see the balances of it. 


### Stake to become validator 

Once this wallet has some tokens enough, run this command to become a validator. 
```shell
nxqd tx staking create-validator \ 
        --amount=1000000000000000000unxq \ 
        --pubkey=`nxqd tendermint show-validator` \ 
        --moniker="NexQloudPeer" \ 
        --commission-rate="0.10" \ 
        --commission-max-rate="0.20" \ 
        --commission-max-change-rate="0.01" \ 
        --min-self-delegation="1" \ 
        --gas="auto" \ 
        --gas-adjustment="1.2" \ 
        --gas-prices="1000000unxq" \ 
        --from="mykey" 
```
 
## Check voting power 

We can check if we have become the validator with voting power value using the following command. 
```shell
curl -s localhost:26657/status | jq .result.validator_info.voting_power 
```

After running the command we can check the voting power


## Query validators 

We can query information about staking validators using the following command. 
```shell
nxqd query staking validators --limit 1000 -o json | jq -r '.validators[] | select(.status=="BOND_STATUS_BONDED") | [.operator_address, .status, (.tokens|tonumber / pow(10; 18)), .description.moniker] | @csv' | column -t -s"," | sort -k3 -n -r | nl 
``` 

The command produces a table of active validators (BOND_STATUS_BONDED) sorted by their staked tokens in descending order. 
The result might be like this: 

1  "nxqvaloper1zd6fysa6n6eypl32x8xtxzqlun53wgwm30jg9f"  "BOND_STATUS_BONDED"  100  "NexQCloud" 

2  "nxqvaloper1agdds2hjehc85q2uymka9d2tm8rpzsvzt4q8c5"  "BOND_STATUS_BONDED"  1    "NexQloudPeer" 

 

 
