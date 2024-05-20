Before, we saw that we could connect to various Ethereum networks using the MetaMask light wallet. This can also be done using the Go Ethereum client.

But the only thing you need to keep in mind is that when you are actually synching with Mainnet or test networks, if you want to run a full node, remember to have a good net connection and space.

As we know after the merge update, we now need to run two clients a consensus client and an execution client.

For the experiment, we are going to choose Go Ethereum as the Execution Client and Lighthouse as the Concensus client.

To learn more about the usage of other clients visit: https://clientdiversity.org/

# Besu & Teku

Any combination of execution client and consensus client can be used. Here we will use Hyperledger besu as execution client and Teku as consensus client.

## Install Java

Since Besu and Teku are based on Java, the system should have java installed. Make sure you update and install java

```sh
sudo apt update
sudo apt install openjdk-17-jdk
```

Ensure that java has been installed successfully by doing a version check.

```sh
java --version
```

## JWT Token Generation

The execution client and consensus client authenticate each other using a shared secret called JSON Web Token (JWT secret). This can be generated using below command.

```sh
openssl rand -hex 32 | tr -d "\n" > jwtsecret.hex
```

The code will be available in the file '**jwtsecret.hex**'.

## Execution Client - Hyperledger Besu

[video]

Now create a '**config.toml**' file and add the below content to it. This includes instructions to connect Besu to Goerli test network using its genesis configuration, sync with the network and configure the JWT secret and Engine API for communication with a consensus client.

```sh
network="GOERLI"            
data-path="/path to data directory to store networkdata"
rpc-http-enabled=true     
rpc-http-host="0.0.0.0"     
rpc-http-cors-origins=["*"]
rpc-ws-enabled=true       
rpc-ws-host="0.0.0.0"       
host-allowlist=["*"]        
engine-host-allowlist=["*"]
engine-rpc-enabled=true  
engine-jwt-secret= "/path to jwtsecret.hex"
```

Open a terminal in the folder location of '**config.toml**' and give the below command to start Besu.

```sh
besu --Xlauncher
```

## Consensus Client - Teku

Teku is an Ethereum consensus client written in Java. Teku contains a full beacon node implementation and a validator client for participating in proof of stake consensus.

### Installing Teku

Download the Teku packaged [binaries](https://github.com/ConsenSys/teku/releases).

Unpack the downloaded files and change into the teku-<release> directory.

Check if teku has been installed correctly by using the below command.

```sh
./bin/teku  --version
```

[video]

_**Note**: To change the command to `teku`, copy the entire path of teku’s bin folder and append it to the environment file._

Now create a new file '**config.yaml**' an copy the below contents into it.

```sh
network: "goerli"  
ee-endpoint: "http://localhost:8551"
ee-jwt-secret-file: "/path to jwtsecret.hex"
metrics-enabled: true  
rest-api-enabled: true
```

Open a terminal in the folder location of '**config.yaml**' and give the below command to start teku.

```sh
teku --config-file config.yaml
```