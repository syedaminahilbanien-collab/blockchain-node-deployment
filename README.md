# Blockchain Node Deployment on AWS

## Project Overview
Deployed a live Ethereum Sepolia Testnet node on AWS EC2 cloud infrastructure.

## Technologies Used
- AWS EC2 (Ubuntu 24.04 LTS)
- Go-Ethereum (Geth v1.13.14)
- Sepolia Testnet (Chain ID: 11155111)
- PuTTY (SSH Client)

## Node Details
- Network: Ethereum Sepolia Testnet
- Chain ID: 11155111
- P2P Port: 30303
- RPC Port: 8545
- WebSocket Port: 8546
- Sync Mode: Snap

## Steps Performed
1. Created AWS EC2 instance (Ubuntu 24.04 LTS)
2. Configured Security Groups with required ports
3. Connected via SSH using PuTTY
4. Installed Go-Ethereum (Geth) v1.13.14
5. Deployed Ethereum Sepolia Testnet node
6. Verified node connectivity and peer connections

## Installation Commands

```bash
# Update server
sudo apt update && sudo apt upgrade -y

# Install dependencies
sudo apt install -y curl git wget build-essential

# Download Geth
wget https://gethstore.blob.core.windows.net/builds/geth-linux-amd64-1.13.14-2bd6bd01.tar.gz

# Extract and install
tar -xvf geth-linux-amd64-1.13.14-2bd6bd01.tar.gz
sudo mv geth-linux-amd64-1.13.14-2bd6bd01/geth /usr/local/bin/

# Verify installation
geth version

# Start Ethereum Sepolia node
nohup geth --sepolia --http --http.addr 0.0.0.0 \
--http.api eth,net,web3,personal \
--datadir /home/ubuntu/ethereum \
--syncmode snap > /home/ubuntu/geth.log 2>&1 &

# Verify node is running
curl -X POST http://localhost:8545 \
-H "Content-Type: application/json" \
--data '{"jsonrpc":"2.0","method":"net_version","params":[],"id":67}'
```

## Node Status
- Node successfully running on AWS EC2
- Connected to Ethereum Sepolia Testnet
- RPC endpoint active on port 8545
- P2P networking active on port 30303

 ## Author
Syeda Minahil — Cloud & Blockchain Enthusiast
GitHub: syedaminahilbanien-collab


