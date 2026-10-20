*Target audience: 3rd‑year university students – Distributed Systems course*  

The lab builds on the **Ubuntu 22.04** VM template created in Lab 1.  
All commands are meant to be run **inside each VM** (you can open several terminal windows or use SSH from the host).  
The network topology is the same **internal‑network (`intnet`)** used before, so the nodes can talk to each other but are isolated from the Internet.

---

### 1. Overview of the experiment  

| Component | Purpose | Tools (single‑desktop simulation) |
|-----------|---------|-----------------------------------|
| **Blockchain** | Create a private Ethereum network, deploy a very simple Solidity contract, and send transactions from multiple nodes. | `geth` (Go‑Ethereum), `solc` (Solidity compiler), `abigen` (Go contract bindings) |
| **IPFS** | Run two IPFS peers that exchange files, pin content, and demonstrate content‑addressable storage across the virtual cluster. | `go‑ipfs` (official binary) |
| **Multipass** | Lightweight VM manager (Canonical) that lets you spin up *multipass* containers in seconds; useful as an alternative to VirtualBox for “node‑per‑process” style labs. | `multipass` (installed on the host Ubuntu) |

Both the blockchain and IPFS clusters will be **fully contained** inside the virtual machines, so no external network access is required.

---

### 2. Prepare the host for Multipass (optional but handy)

```bash
# On the host (the Ubuntu desktop where VirtualBox runs)
sudo snap install multipass   # installs latest stable multipass
multipass version            # should show something like 1.12.0
```

> **Why Multipass?**  
> Multipass creates lightweight LXD containers that start in <10 s and behave like full Ubuntu VMs. For this lab you can spin up *five* containers (3 blockchain nodes + 2 IPFS peers) without the overhead of separate VirtualBox VMs.

If you prefer to stay with the VirtualBox VMs created earlier, just skip the Multipass section and use the `bc‑node‑X` and `ipfs‑node‑X` VMs.

---

### 3. Deploy the private Ethereum network  

#### 3.1. Create a shared genesis file (on **bc‑node‑1**)

```bash
cat > genesis.json <<'EOF'
{
  "config": {
    "chainId": 1337,
    "homesteadBlock": 0,
    "eip150Block": 0,
    "eip155Block": 0,
    "eip158Block": 0,
    "byzantiumBlock": 0,
    "constantinopleBlock": 0,
    "petersburgBlock": 0,
    "istanbulBlock": 0,
    "berlinBlock": 0,
    "londonBlock": 0
  },
  "difficulty": "1",
  "gasLimit": "8000000",
  "alloc": {
    "0xaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa": { "balance": "1000000000000000000000" },
    "0xbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb": { "balance": "1000000000000000000000" }
  }
}
EOF
```

- The two pre‑funded accounts will be used by the three blockchain nodes.

#### 3.2. Initialise the chain on each node  

```bash
# On bc-node-1, bc-node-2, bc-node-3 (repeat)
geth init /home/ubuntu/genesis.json   # adjust path if you placed the file elsewhere
```

#### 3.3. Start the three geth peers  

Pick static‑node enode URLs (first start each node with `--nodiscover` and `--port` to fetch the enode). Example for **bc‑node‑1**:

```bash
# bc-node-1
geth --networkid 1337 \
      --nodiscover \
      --http --http.addr 0.0.0.0 --http.port 8545 --http.api personal,eth,net,web3,txpool \
      --port 30303 \
      --datadir /home/ubuntu/.ethereum \
      --rpcvhosts "*" \
      --allow-insecure-unlock \
      --mine --miner.threads=1 \
      --unlock "0xaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa" \
      --password <(echo -n "test") &
```

*Replace the unlock address with one of the pre‑funded accounts (see genesis).*

Run similar commands on **bc‑node‑2** and **bc‑node‑3**, changing:

- `--port` to `30304` / `30305`
- `--http.port` to `8546` / `8547`
- `--unlock` to the other pre‑funded address

Collect each node’s enode URL (printed on startup, looks like `enode://…@10.0.0.X:30303`). Then add the peers to each node’s static‑node list:

```bash
# Example on bc-node-2
mkdir -p /home/ubuntu/.ethereum/geth
cat > /home/ubuntu/.ethereum/geth/static-nodes.json <<EOF
[
  "enode://<enode_of_bc-node-1>@10.0.0.2:30303",
  "enode://<enode_of_bc-node-3>@10.0.0.4:30305"
]
EOF
```

Restart the geth process (or send `admin.addPeer(...)` from the console).

#### 3.4. Deploy a simple Solidity contract  

Create `SimpleStore.sol` on **bc‑node‑1**:

```solidity
pragma solidity ^0.8.0;

contract SimpleStore {
    uint256 public value;

    function set(uint256 _v) public {
        value = _v;
    }
}
```

Compile and generate Go bindings:

```bash
# Install solc (Solidity compiler) and abigen
sudo add-apt-repository -y ppa:ethereum/ethereum
sudo apt update && sudo apt install -y solc

# Compile
solc --optimize --bin --abi SimpleStore.sol -o build

# Generate Go bindings (requires go)
abigen --bin=build/SimpleStore.bin --abi=build/SimpleStore.abi \
       --pkg=store --out=store/simple_store.go
```

#### 3.5. Write a tiny Go program that deploys the contract and sends a transaction (run on **bc‑node‑2**)

```go
package main

import (
    "context"
    "crypto/ecdsa"
    "fmt"
    "log"
    "math/big"

    "github.com/ethereum/go-ethereum/accounts/keystore"
    "github.com/ethereum/go-ethereum/common"
    "github.com/ethereum/go-ethereum/ethclient"
    "github.com/youruser/store" // path to generated bindings
)

func main() {
    client, err := ethclient.Dial("http://10.0.0.2:8545") // bc-node-1 RPC endpoint
    if err != nil { log.Fatal(err) }

    // Load the pre‑funded key (the keystore file created by geth)
    ks := keystore.NewKeyStore("/home/ubuntu/.ethereum/keystore", keystore.StandardScryptN, keystore.StandardScryptP)
    account := ks.Accounts()[0] // first account
    err = ks.Unlock(account, "test")
    if err != nil { log.Fatal(err) }

    // Deploy contract
    auth, err := bind.NewKeyStoreTransactorWithChainID(ks, account, big.NewInt(1337))
    if err != nil { log.Fatal(err) }
    address, tx, _, err := store.DeploySimpleStore(auth, client)
    if err != nil { log.Fatal(err) }
    fmt.Println("Deploy tx:", tx.Hash().Hex())
    fmt.Println("Contract address:", address.Hex())

    // Wait for receipt (quick demo)
    receipt, err := bind.WaitMined(context.Background(), client, tx)
    if err != nil { log.Fatal(err) }
    fmt.Println("Contract mined in block:", receipt.BlockNumber.Uint64())

    // Call set(42)
    auth.Nonce = nil // let client manage nonce
    tx2, err := store.NewSimpleStore(address, client).Set(auth, big.NewInt(42))
    if err != nil { log.Fatal(err) }
    fmt.Println("set(42) tx:", tx2.Hash().Hex())
}
```

Compile & run:

```bash
go mod init demo
go get github.com/ethereum/go-ethereum
go get ./...
go run main.go
```

Observe the transaction hashes printed on all three blockchain nodes (`geth console` → `eth.getTransactionReceipt(hash)`).

**Learning points**

- Private chain configuration (genesis, static‑node list).  
- How multiple peers achieve consensus (proof‑of‑authority via `--mine`).  
- Deploying a contract, ABI‑based interaction, and cross‑node transaction propagation.  

---

### 4. Set up the IPFS cluster  

#### 4.1. Install IPFS (already done in the base VM; repeat if you used fresh VMs)

```bash
wget https://dist.ipfs.io/go-ipfs/v0.22.0/go-ipfs_v0.22.0_linux-amd64.tar.gz
tar -xzf go-ipfs_v0.22.0_linux-amd64.tar.gz
sudo mv go-ipfs/ipfs /usr/local/bin/
ipfs init
```

#### 4.2. Configure two peers (`ipfs‑node‑1` & `ipfs‑node‑2`)

```bash
# On ipfs-node-1
ipfs init
# Edit the config to allow the internal network
ipfs config Addresses.Swarm '[ "/ip4/0.0.0.0/tcp/4001" ]'
ipfs config Addresses.API '/ip4/0.0.0.0/tcp/5001'
ipfs daemon &   # runs in background
```

```bash
# On ipfs-node-2 (same steps)
ipfs init
ipfs config Addresses.Swarm '[ "/ip4/0.0.0.0/tcp/4002" ]'
ipfs config Addresses.API '/ip4/0.0.0.0/tcp/5002'
ipfs daemon &
```

#### 4.3. Connect the peers  

From **ipfs‑node‑2**, add the swarm address of node‑1:

```bash
# Get node‑1’s multiaddress
ipfs id
# Example output: /ip4/10.0.0.5/tcp/4001/p2p/QmX…
# Then connect:
ipfs swarm connect /ip4/10.0.0.5/tcp/4001/p2p/QmX...
```

The connection should be successful (`connect <peer> success`). Verify with `ipfs swarm peers`.

#### 4.4. Add and retrieve a file  

1. **Add** a file on node‑1:

   ```bash
   echo "Distributed Systems Lab – IPFS demo" > hello.txt
   CID=$(ipfs add -q hello.txt)
   echo "CID = $CID"
   ```

2. **Pin** the content on node‑2 (so it stays locally):

   ```bash
   ipfs pin add $CID
   ```

3. **Retrieve** the file from node‑2 (no central server involved):

   ```bash
   ipfs cat $CID
   ```

You should see the original string printed. This demonstrates **content‑addressability** and **automatic data propagation** across peers.

#### 4.5. Optional: IPFS PubSub chat (real‑time messaging)

```bash
# In two separate terminals on ipfs‑node‑1 and ipfs‑node‑2
ipfs pubsub sub mylab
# In the other terminal:
ipfs pubsub pub mylab "Hello from $(hostname)"
```

All subscribers receive the message instantly, illustrating a lightweight distributed messaging system.

**Learning points**

- Peer discovery and swarm management via static IPs.  
- Immutable addressing (CID) vs. mutable (IPNS) – you can extend the lab to re‑publish a mutable name.  
- How pinning controls data persistence in a distributed storage network.

---

### 5. Bringing it all together  

| Task | Command (run on host) | What the students see |
|------|-----------------------|-----------------------|
| **Start all nodes** | `multipass launch -n bc1 -c 2 -m 2G` … (or power on the VirtualBox VMs) | Every node’s daemon prints its logs; students can `tail -f` the log files. |
| **Verify network** | `ping 10.0.0.<node>` from any VM | All nodes reachable. |
| **Blockchain** | Run the Go deployment program on `bc-node-2`. | Transaction hash appears on all three `geth` consoles; `eth.blockNumber` grows. |
| **IPFS** | Add a file on `ipfs-node-1`, fetch on `ipfs-node-2`. | File content appears without any HTTP server. |
| **Cross‑technology** (optional) | Store the contract’s bytecode CID on IPFS, then retrieve it from another VM to redeploy. | Shows how a blockchain artifact can be distributed via IPFS. |

---

### 6. Expected deliverables (what students turn in)

1. **A short report** (≈ 500 words) covering:
   * How the genesis file defines the private chain.  
   * Steps to add a peer and why static‑node lists are needed in a closed lab.  
   * The Solidity contract’s purpose and a screenshot of the transaction receipt.  
   * IPFS CID flow – from `add` to `cat`.  
   * One observation about performance or reliability (e.g., latency of a transaction vs. IPFS retrieval).

2. **Source code** (a GitHub or zip archive) containing:
   * `genesis.json`, `SimpleStore.sol`, Go source files.  
   * Any small Bash scripts you wrote to start/stop the services.  
   * `README.md` with a one‑line command to reproduce the whole experiment on a fresh Ubuntu system.

3. **Optional bonus** – a script that automatically:
   * Starts the three geth nodes, deploys the contract, and prints the stored value.  
   * Starts the two IPFS daemons, adds a file, and verifies its presence on the second node.

---

### 7. Troubleshooting checklist  

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `geth: unknown flag: --allow-insecure-unlock` | Using an older geth version. | Update via `sudo add-apt-repository -y ppa:ethereum/ethereum && sudo apt update && sudo apt install -y ethereum`. |
| Peers do not see each other (`admin.peers` empty) | Wrong enode address or firewall. | Verify each VM’s internal IP (`ip a`) and that `iptables` is disabled (`sudo ufw disable`). |
| `ipfs swarm connect` times out | Swarm address typo or mismatched ports. | Run `ipfs id` again on the target node, copy the full multiaddress. |
| Contract deployment fails with “nonce too low” | Two transactions sent with the same nonce. | Use `--allow-insecure-unlock` only for demo; otherwise let `geth` manage nonces (remove manual nonce setting). |
| File not found when `ipfs cat $CID` | CID not pinned on the second node yet. | Run `ipfs pin add $CID` or wait a few seconds for the block to propagate. |

---

### 8. Extending the lab (next sessions)

* **Smart‑contract upgrade** – store the contract’s source code on IPFS, retrieve it, and redeploy a new version.  
* **Distributed ledger analytics** – run a simple Python script that connects to each node’s RPC endpoint, reads the block height, and plots the consensus lag.  
* **IPFS clustering** – add a third IPFS node, enable the experimental `IPFS_CLUSTER` daemon, and observe automatic pin replication.

With the infrastructure already in place, students can experiment freely without worrying about hardware constraints; the whole blockchain + IPFS stack runs comfortably on a single laptop or desktop.


## Additional to the Ganache CLI tools

### Using Ganache CLI on the same single‑desktop/laptop

| Why choose Ganache CLI? | What you need | Expected resource usage |
|--------------------------|---------------|------------------------|
| Very fast, in‑memory Ethereum dev chain; no mining required. | `node` (>= 14) and the `ganache-cli` npm package. | < 200 MB RAM, < 1 CPU core. It runs comfortably alongside the VirtualBox/Multipass VMs you already have. |
| Allows instant reset (`Ctrl‑C` → `ganache-cli` again). | Same Ubuntu base image you built for the other labs. | No persistent disk I/O beyond the small `~/.ganache` folder (optional). |

#### 1. Install Ganache CLI inside **one** of the existing VMs (e.g., `bc-node-1`)

```bash
# Inside the VM
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install Ganache globally
sudo npm install -g ganache-cli
```

#### 2. Start a private chain that Metamask can reach

```bash
# Run on bc-node-1 (or any VM you prefer)
ganache-cli \
  --host 0.0.0.0 \
  --port 8545 \
  --deterministic \
  --networkId 1337 \
  --wallet.accounts 0xaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa \
  --wallet.accountKeys 0xaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa \
  --gasLimit 8000000 &
```

* `--deterministic` gives the same set of pre‑funded accounts on every start (10 accounts with 100 ETH each).  
* `--host 0.0.0.0` makes the RPC endpoint reachable from other VMs **and from the host OS** (the host’s network sees the VM’s internal IP, e.g., `10.0.0.2`).  

You can verify it from the host:

```bash
curl http://10.0.0.2:8545 -X POST -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}'
```

You should get a JSON response like `{"jsonrpc":"2.0","id":1,"result":"0x0"}`.

#### 3. Connect Metamask (in Brave) to the Ganache network

1. **Open Brave → Metamask extension** (install from the Chrome Web Store if you haven’t already).  
2. Click the network selector (top‑center) → **“Custom RPC”**.  
3. Fill in the fields:

| Field | Value |
|-------|-------|
| **Network Name** | `Ganache‑Lab` |
| **New RPC URL** | `http://10.0.0.2:8545` (replace with the IP of the VM running Ganache) |
| **Chain ID** | `1337` |
| **Currency Symbol** | `ETH` |
| **Block Explorer URL** | _(leave blank)_ |

4. Click **Save**. Metamask will now show the 10 pre‑funded accounts (each with 100 ETH).  

You can now **send transactions** from Metamask (e.g., to a simple Solidity contract deployed via Remix or Truffle) and the transaction will be processed instantly by Ganache (no mining delay).

#### 4. Deploy a contract from the host (optional)

Use **Remix IDE** in the browser (https://remix.ethereum.org) with the Metamask‑connected Ganache network:

1. Write a tiny contract, e.g.:

   ```solidity
   pragma solidity ^0.8.0;
   contract Counter {
       uint256 public count;
       function inc() public { count += 1; }
   }
   ```

2. Compile with the Solidity compiler in Remix.  
3. Deploy – Metamask will pop up asking to confirm; accept.  
4. After deployment, you can call `inc()` from the Remix UI; each call will show a transaction hash instantly.

#### 5. Resource impact and limitations

| Aspect | Ganache CLI | Full `geth` private network |
|--------|-------------|------------------------------|
| **CPU** | Negligible (no PoW mining). | Needs at least one mining thread per node. |
| **RAM** | ~150 MB (node + Ganache). | ~300‑500 MB per geth node (with mining). |
| **Persistence** | In‑memory by default; you can add `--db` to write to disk if you need state across restarts. | Persistent chain data stored on disk automatically. |
| **Network topology** | Single RPC endpoint; you can still spin up additional VMs that use the same endpoint as a remote node, but they won’t be *peers*—they’re just clients. | Multiple peers discover each other, replicate blocks, and can test consensus. |
| **Best‑fit use case for this lab** | Quick contract‑development demos, Metamask interaction, teaching transaction flow without the overhead of mining. | Full‑node consensus experiments, block‑propagation, mining‑difficulty tuning. |

Because the lab already reserves a few VMs for OpenMPI, IPFS, etc., you can **run Ganache** on *one* of the blockchain VMs and still have enough headroom for the other components. A typical laptop (8 GB RAM, dual‑core) will comfortably handle:

- 1 × Ganache CLI (≈ 150 MB)  
- 2 × IPFS daemons (≈ 150 MB each)  
- 2 × OpenMPI workers (≈ 100 MB each)  

Leaving > 2 GB free for the host OS and the Brave browser.

#### 6. Summary checklist for the instructor

1. **Install** `node`, `ganache-cli` on one blockchain VM.  
2. **Start** Ganache with `--host 0.0.0.0` and a fixed `--networkId` (e.g., 1337).  
3. **Expose** the VM’s internal IP to the host (VirtualBox internal network already does this).  
4. **Add** a Metamask “Custom RPC” entry pointing to that IP/port.  
5. **Deploy** contracts via Remix or Truffle – Metamask will sign and send them to Ganache.  
6. **Optional** – write a small Node‑JS script (`web3.js` or `ethers.js`) that interacts with the same RPC endpoint, so students can compare browser‑based vs. command‑line interactions.

With Ganache CLI you get a **lightweight, instantaneous** blockchain environment that fits perfectly on the same tiny desktop/laptop used for the rest of the distributed‑systems labs, while still allowing the host browser (Brave + Metamask) to act as a full‑featured wallet and dApp front‑end.