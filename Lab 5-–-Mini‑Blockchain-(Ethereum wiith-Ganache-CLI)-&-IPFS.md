**Lab Overview**

The lab is built around a single Ubuntu PC that runs Multipass virtual machines (VMs). Each student will spin‑up a small cluster of VMs that represent separate nodes. All exercises are performed inside the VMs so the host system stays clean and the environment can be reset with a single command.

If you have already VMs installed from previous lab experiment, you still can use it and follow the subsequent tutorial command. 

---

## 1. Initial Infrastructure – Multipass Cluster

| VM name | CPU | RAM | Disk | Purpose |
|--------|-----|-----|------|---------|
| `ds-node01` | 1 | 1 GB | 5 GB | Leader / client node |
| `ds-node02` | 1 | 1 GB | 5 GB | Worker node |
| `ds-node03` | 1 | 1 GB | 5 GB | Worker node |

### 1.1 Install Multipass (host)

```bash
# Ubuntu host – install Multipass
sudo snap install multipass
```

### 1.2 Create the VMs

```bash
# Create three identical VMs
for i in 1 2 3; do
  multipass launch --name ds-node0$i --cpus 1 --memory 1G --disk 5G
done
```

### 1.3 Basic networking

Multipass creates a private network (`multipass` bridge). Verify that each VM can ping the others:

```bash
multipass exec ds-node01 -- ping -c 2 ds-node02 
multipass exec ds-node01 -- ping -c 2 ds-node03
```

*All nodes should respond – this is the foundation for RPC, gRPC, MPI, and the distributed storage experiments.*

### 1.4 Common setup (run once)

```bash
# Install common tools on all VMs
for vm in ds-node01 ds-node02 ds-node03; do
  multipass exec $vm -- sudo apt update
  multipass exec $vm -- sudo DEBIAN_FRONTEND=noninteractive apt install -y build-essential git curl wget python3-pip
done
```

---

## 2. Blockchain Lab – Ganache CLI **+ Solidity Smart Contract**

### 2.1 Install Node.js & npm on `node‑1`

```bash
multipass exec ds-node01 -- curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
multipass exec ds-node01 -- sudo apt install -y nodejs npm 
```

### 2.2 Install Ganache CLI (global)

```bash
multipass exec ds-node01 -- sudo npm install -g ganache-cli
```

### 2.3 Start a deterministic local blockchain

```bash
multipass exec ds-node01 -- bash -c "
  ganache-cli \
    --networkId 5777 \
    --deterministic \
    --host 0.0.0.0 \
    --port 8545 \
    > ganache.log 2>&1 &
"
```

To verify the ganache-cli current installation status:

```bash 
multipass exec ds-node01 -- ganache-cli instances list
```

It should be something similar with the following output:
```bash
@srv-test:~/ds-lab-multipass$ multipass exec ds-node01 -- ganache-cli instances list
Ganache CLI v6.12.2 (ganache-core: 2.13.2)

Available Accounts
==================
(0) 0x5B71CC5266635318c1b179Bd705D1FA773e952A3 (100 ETH)
(1) 0x4fdF27D094c40737368b8096e4d4baBdf8982F95 (100 ETH)
(2) 0xd3eFFfFb002E350C2E04c12a67925148463298Fd (100 ETH)
(3) 0xe9D285B660323Aa9926b4a199eA0920D246aa791 (100 ETH)
(4) 0x82A6E92265B0f30682BDecD1D758a214Ebc1516f (100 ETH)
(5) 0xcE2861AbB12B17e4E8B35943CBb43dF9DFC3e6aF (100 ETH)
(6) 0xf30096AE705826Be6d2981C5301B162922242Bb2 (100 ETH)
(7) 0xE09f3D8c5388774280035593962DD43067047770 (100 ETH)
(8) 0x194AB98bC8c31dDfd88b184E79672A369251cfe0 (100 ETH)
(9) 0xF939d5f72B9694567D263bc2A1783Db34a7FCe28 (100 ETH)

Private Keys
==================
(0) 0x87e935bee514ccb83809888a26660555c2577c1105153f0f4f8a63313f6ce3ae
(1) 0x03b0a4eef3359f487dd421cf8ffdbb019cf56c0bc3dfb3cef67974525ef1c6d2
(2) 0x2df83a917adf14283ad10f089dc837d0dfd2207cf0ba0090d3ab1bc205560977
(3) 0x8fb76420c86c491a5626fb7dd2ca10fef1056580f2ded863a86c19d6c5f6beff
(4) 0x8c9ca820f881069886432fe5ec931a8cdeb363e958adf17d02346050aa1ac445
(5) 0xd34250184527f180e7191eb1dfe044ef7b68930466496a20d1c35759f9f4fe9c
(6) 0x2b3f10ca1e059fb2e74b157ca136bc3c6f4fcc2c6a2aecfb69dc2b685d1f404b
(7) 0xa19377bd64dc71c592dd069cb5128be7352bcdbaf06bebe174c4565f51defb7b
(8) 0xf30fe74f26064f4f36401b7fa5c70f7d2131b499eff41b33d1879c68f1a36c08
(9) 0xd4e6ee217fe761cfed3ec147fc3dca548d543bab058418c8204d6bf5dfad2fc8

HD Wallet
==================
Mnemonic:      breeze clip unhappy nerve evil argue erase helmet dragon inch quarter trash
Base HD Path:  m/44'/60'/0'/0/{account_index}

Gas Price
==================
20000000000

Gas Limit
==================
6721975

Call Gas Limit
==================
9007199254740991

Listening on 127.0.0.1:8545
```
The above result is ensure that you ganache-cli running without any issue.
Press Ctrl + C to intterupt.

You can also verify your running ganache-cli by opening a new terminal tab, leave the previous tab running, and execute the following command:
```bash
multipass exec ds-node01 -- curl -s -X POST http://localhost:8545 \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}'  
```

It will returned with something similar to this:
```bash
{"id":1,"jsonrpc":"2.0","result":"0x0"}
```

Or 
```bash
multipass exec ds-node01 -- netstat -tanp | grep 8545
(Not all processes could be identified, non-owned process info
 will not be shown, you would have to be root to see it all.)
tcp        0      0 127.0.0.1:8545          0.0.0.0:*               LISTEN      20644/node 
```

*Deterministic mode gives the same 10 funded accounts each time, making the private keys easy to copy.*

### 2.4 Open the RPC port to the host (so Metamask can reach it)

```bash
multipass exec ds-node01 -- sudo iptables -I INPUT -p tcp --dport 8545 -j ACCEPT
```

Now the RPC endpoint is reachable at:

```
http://<node‑1‑IP>:8545
```

### 2.5 Install Solidity compiler (`solc`) and Truffle (optional but beginner‑friendly)

```bash
# inside node‑1
multipass exec ds-node01 -- sudo npm install -g solc
multipass exec ds-node01 -- sudo npm install -g truffle
```

### 2.6 Create the smart‑contract source file

```bash
multipass exec ds-node01 -- bash -c "
cat > SimplePayment.sol <<'EOF'
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract SimplePayment {
    // Owner of the contract – first account that deploys it
    address public owner;
    // Total Ether received
    uint256 public totalReceived;

    // Event emitted on each payment
    event Paid(address indexed from, uint256 amount);

    constructor() {
        owner = msg.sender;
    }

    // Fallback function – accepts plain Ether transfers
    receive() external payable {
        totalReceived += msg.value;
        emit Paid(msg.sender, msg.value);
    }

    // Simple getter (already public, but kept for illustration)
    function getBalance() external view returns (uint256) {
        return address(this).balance;
    }
}
EOF
"
```

### 2.7 Compile the contract

```bash
multipass exec ds-node01 -- solcjs --optimize --bin --abi SimplePayment.sol -o build
```

This creates two files in `build/`:

* `SimplePayment_sol_SimplePayment.bin` – bytecode  
* `SimplePayment_sol_SimplePayment.abi` – ABI (Application Binary Interface)

### 2.8 Deploy the contract from the host (using **Truffle** – fastest for beginners)

1. **Initialize a Truffle project** (run on the host, not inside the VM, because Metamask will call the RPC endpoint directly).

```bash
mkdir truffle-project && cd truffle-project
npm init -y
npm install truffle @truffle/hdwallet-provider
npx truffle init
```

2. **Copy ABI & bytecode** into the project:

```bash
# From the host, pull the compiled files out of the VM
multipass exec ds-node01 -- cat /home/ubuntu/build/SimplePayment.abi > contracts/SimplePayment.abi
multipass exec ds-node01 -- cat /home/ubuntu/build/SimplePayment.bin > contracts/SimplePayment.bin
```

3. **Create a migration script** (`migrations/2_deploy_simplepayment.js`):

```javascript
const fs = require('fs');
const path = require('path');

const abi = JSON.parse(fs.readFileSync(path.join(__dirname, '..', 'contracts', 'SimplePayment.abi')));
const bytecode = '0x' + fs.readFileSync(path.join(__dirname, '..', 'contracts', 'SimplePayment.bin')).toString().trim();

module.exports = function (deployer) {
  deployer.deploy({ data: bytecode, abi: abi });
};
```

4. **Configure the network** in `truffle-config.js` (add after the default `development` block):

```javascript
const HDWalletProvider = require('@truffle/hdwallet-provider');

// Private key of the first deterministic Ganache account (found in ganache.log)
// Example (replace with the actual key you see):
const PRIVATE_KEY = '0x4f3edf983ac...';

module.exports = {
  // existing config …
  networks: {
    ganache: {
      provider: () => new HDWalletProvider({
        privateKeys: [PRIVATE_KEY],
        providerOrUrl: 'http://<node-1-IP>:8545',
        chainId: 5777
      }),
      network_id: 5777,
      timeoutBlocks: 200,
      gas: 6721975,
      gasPrice: 20000000000
    }
  },
  // compilers …
};
```

5. **Deploy**

```bash
npx truffle migrate --network ganache
```

The output ends with the **contract address**, e.g.:

```
> contract address: 0x5B38Da6a701c568545dCfcB03FcB875f56beddC4
```

### 2.9 Connect Metamask (Brave) to the local Ganache node

1. Open Brave → **Extensions → Metamask**.  
2. Add a **Custom RPC** network:

| Field | Value |
|-------|-------|
| Network name | Local Ganache |
| RPC URL | `http://<node‑1‑IP>:8545` |
| Chain ID | `5777` |
| Symbol | ETH |
| Explorer URL | *(optional – leave blank)* |

3. **Import** one of the deterministic accounts (copy the private key from `ganache.log`). You will see ~100 ETH in the account.

### 2.10 Interact with the contract via Metamask

*Use any Ethereum‑compatible UI (e.g., Remix IDE, MyEtherWallet, or a simple web page). Below is a quick Remix‑based workflow.*

1. Open **Remix** (`https://remix.ethereum.org`) in Brave.  
2. Create a new file `SimplePayment.sol` and paste the same Solidity source from step 2.6.  
3. Compile with **Solidity Compiler** (select version 0.8.x).  
4. In **Deploy & Run Transactions**, set **Environment** to **Injected Web3** – Remix will detect Metamask’s current network (Local Ganache).  
5. Deploy the contract (no constructor arguments). Metamask will pop up a transaction confirmation; approve it.  
6. After deployment, you’ll see the contract address (should match the one from Truffle).  

**Test a simple payment**

```js
// In the Remix console (or via a web page)
// Send 0.1 ETH to the contract address
await ethereum.request({
  method: 'eth_sendTransaction',
  params: [{
    from: ethereum.selectedAddress,
    to: '<contract‑address>',
    value: '0x16345785D8A0000' // 0.1 ETH in hex
  }]
});
```

7. Verify the contract’s state:

   * Call `totalReceived()` – it should show `100000000000000000` (0.1 ETH in wei).  
   * Call `getBalance()` – same amount, confirming the contract holds the Ether.

You have now **written**, **compiled**, **deployed**, and **interacted** with a Solidity contract on a locally‑hosted Ganache blockchain, using Metamask as the user wallet.


---

## 3. IPFS Lab – Distributed File Upload

### 3.1 Install IPFS on each node

```bash
for vm in ds-node01 ds-node02 ds-node03; do
  multipass exec $vm -- curl -LO https://dist.ipfs.tech/kubo/v0.27.0/kubo_v0.27.0_linux-amd64.tar.gz
  multipass exec $vm -- tar -xzf kubo_v0.27.0_linux-amd64.tar.gz
  multipass exec $vm -- sudo mv kubo/ipfs /usr/local/bin/
  multipass exec $vm -- ipfs init
done
```

### 3.2 Form a private IPFS swarm

Pick `node-1` as the bootstrap peer.

```bash
# Get node‑1’s PeerID and multiaddr
multipass exec ds-node01 -- ipfs id -f "<id>\n<addresses>"
```

Copy the output (e.g., `QmABC... /ip4/<ds-node01‑IP>/tcp/4001/p2p/QmABC...`).

On `ds-node02` and `ds-node03`:

```bash
multipass exec $vm -- ipfs bootstrap add <ds-node01‑multiaddr>
```

Start the daemon on every node:

```bash
multipass exec $vm -- ipfs daemon &
```

### 3.3 Upload a file from ds-node02

```bash
multipass exec ds-node02 -- echo "Distributed Systems Lab – IPFS test" > lab.txt
multipass exec ds-node03 -- ipfs add lab.txt
```

The command returns a CID (e.g., `QmXYZ...`).  

### 3.4 Retrieve the file from node‑3

```bash
multipass exec ds-node03 -- ipfs cat QmXYZ...
```

The output should match the original text, demonstrating that the file propagated across the private swarm without a central server.

### 3.5 Lab exercise

*Students modify the file (add a line) on `node‑2`, re‑add it, and fetch it from `node‑3`. They record the new CID and discuss why the CID changes – because IPFS is content‑addressed.*

---

## 4. Clean‑up / Reset

```bash
multipass delete --purge ds-node01 ds-node02 ds-node03
```

Re‑run the **Initial Infrastructure** section to start a fresh lab for the next class.

---

### What Students Experience

| Step | Concept demonstrated |
|------|----------------------|
| **Ganache deterministic accounts** | JSON‑RPC endpoint, same private keys every run |
| **Solidity contract creation** | Source code, compilation (`solc`), bytecode |
| **Truffle deployment** | Transaction signing with a private key, gas cost, receipt |
| **Metamask interaction** | Wallet UI, signing, sending Ether, reading contract state |
| **IPFS swarm** | Decentralized file storage, content‑addressed CIDs, peer‑to‑peer transfer |

All activities run inside a **single physical PC** using Multipass, keeping the environment isolated, reproducible, and easy to reset for each lab cohort.