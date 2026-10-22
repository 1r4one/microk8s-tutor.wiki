# Phase 1: CLI Blockchain and Solidity Smart Contracts

**Audience:** Third-year undergraduate students  
**Format:** Individual, hands-on lab on one PC or laptop  
**Estimated time:** 2.5–3 hours for Phase 1; 1.5–2 hours for the Phase 2 IPFS lab  
**Operating environment:** Ubuntu 24.04 LTS running as a Multipass virtual machine  
**Primary tools:** Multipass, Foundry (`forge`, `cast`), and Anvil  
**Network scope:** Local development chain; no public blockchain, real currency, wallet, or external RPC service is required

---

## 1. Lab overview

This lab introduces blockchain concepts through a command-line workflow. Students create a small Solidity smart contract, compile it, test it, deploy it to a local Ethereum-compatible development chain, and interact with it using CLI commands.

The next lab uses IPFS to store and retrieve a file by its content identifier (CID). Students will then store that CID in the smart contract, demonstrating a common design pattern: **IPFS stores content; the blockchain stores a reference and an auditable transaction history**.

> **Important distinction:** Anvil is a local Ethereum development node. This exercise teaches the smart-contract lifecycle and blockchain transactions, but it does not create a production blockchain or demonstrate consensus among independent nodes. A multi-node consensus exercise should be a later lab.

### Learning outcomes

By the end of Phase 1, students should be able to:

1. Explain a block, transaction, blockchain state, smart contract, EVM, RPC endpoint, and contract address.
2. Start and inspect an Ubuntu VM using Multipass.
3. Write a basic Solidity smart contract.
4. Compile a contract and locate its ABI and bytecode artifacts.
5. Run a contract test, deploy the contract to a local chain, and interact with it using `cast`.
6. Distinguish read-only contract calls from state-changing transactions.
7. Explain how an IPFS CID can be recorded on a blockchain without storing the file itself in the contract.

### Suggested timing

| Activity | Approx. time |
|---|---:|
| Introduction and VM setup | 20–30 minutes |
| Install Foundry | 15–25 minutes |
| Create and understand the contract | 25 minutes |
| Compile and test | 20 minutes |
| Start Anvil, deploy, and interact | 30–40 minutes |
| Reflection and assessment | 15 minutes |

---

## 2. Architecture and hardware plan

### Architecture

```text
Student laptop / PC
└── Multipass
    └── Ubuntu 24.04 VM: ds-lab
        ├── Foundry
        │   ├── forge  : compile, test, and deploy contracts
        │   ├── cast   : call contracts and send transactions
        │   └── anvil  : local Ethereum-compatible development node
        └── Lab project
            ├── src/LabRegistry.sol
            ├── test/LabRegistry.t.sol
            └── out/                  (generated compiler artifacts)
```

Only one VM is required for these first labs. Students can open two terminal sessions into the same VM: one to run Anvil and another to compile, deploy, and interact with the contract.

### VM resource allocation

For a laptop with approximately 16 GB RAM and up to 4 CPU threads available, start with:

| Setting | Recommended value | Reason |
|---|---:|---|
| Virtual CPUs | 2 | Leaves host CPU capacity available for the OS and browser |
| RAM | 6 GB | Provides room for the blockchain tools and the planned IPFS lab |
| Disk | 25 GB | Allows Ubuntu, tools, source code, and small lab data sets |
| VM count | 1 | Avoids the overhead of multiple concurrently running VMs |

If a student's host has less memory, a 4 GB VM can be used for the blockchain portion, but IPFS performance may be more constrained. Stop the VM when it is not needed. Avoid running other resource-heavy VMs at the same time.

---

## 3. Prerequisites

Students need:

- A laptop or PC with hardware virtualization enabled.
- Administrator rights to install Multipass on the host OS.
- An internet connection for the initial VM, Foundry, and compiler downloads.
- Basic Linux CLI skills: `cd`, `ls`, `cat`, `mkdir`, and editing a text file.

### Install Multipass on the host

Install Multipass for the host operating system using the official instructions:

- [Multipass documentation and installation](https://canonical.com/multipass/docs/latest)
- [Multipass getting started](https://canonical.com/multipass/docs/latest/tutorial/getting-started/)

Run the following commands **on the host OS**, not inside Ubuntu:

```bash
multipass version
multipass help
```

If these commands work, Multipass is installed and available.

---

## 4. Create the reusable Ubuntu lab VM

### Step 4.1 — Launch Ubuntu

Run on the **host OS**:

```bash
multipass launch 24.04 \
  --name ds-lab \
  --cpus 2 \
  --memory 6G \
  --disk 25G
```

The first launch downloads an Ubuntu image and may take several minutes.

### Step 4.2 — Check the VM

```bash
multipass list
multipass info ds-lab
```

Check that the VM is running and has the intended CPU, RAM, and disk settings.

### Step 4.3 — Open the Ubuntu shell

```bash
multipass shell ds-lab
```

Commands in the remainder of the setup section are run **inside the Ubuntu VM**, unless explicitly marked otherwise.

### Step 4.4 — Install common CLI and networking tools

```bash
sudo apt update
sudo apt install -y \
  build-essential \
  ca-certificates \
  curl \
  dnsutils \
  git \
  jq \
  make \
  net-tools \
  iproute2 \
  python3 \
  python3-pip \
  python3-venv \
  tcpdump \
  wget
```

Verify the environment:

```bash
lsb_release -a
ip address
python3 --version
git --version
curl --version
```

These tools are useful beyond the blockchain lab and can be reused in later RPC, gRPC, IPFS, and distributed-systems exercises.

---

## 5. Install Foundry

Foundry is a command-line development toolkit for Ethereum-compatible smart contracts. This lab uses:

- **`forge`** to compile and test Solidity contracts, and to deploy them.
- **`anvil`** to run a local development blockchain node.
- **`cast`** to read contract state and submit transactions through the node's JSON-RPC interface.

Official references:

- [Foundry installation](https://getfoundry.sh/introduction/installation/)
- [Foundry documentation](https://getfoundry.sh/)
- [Anvil documentation](https://getfoundry.sh/anvil/overview)

### Step 5.1 — Install the Foundry toolchain

Run inside the Ubuntu VM:

```bash
multipass shell ds-lab
curl -L https://foundry.paradigm.xyz | bash
```

After finish downloading the Foundry source, continue to open with available editor, such as `pico` or `vi` and insert the following line to the `.bashrc` file:
```bash
pico ~/.bashrc
export PATH="$PATH:/home/ubuntu/.foundry/bin" <--insert this line to the final line at the .bashrc file
```
Save your edited `.bashrc` file and continue with following command:
```bash
source ~/.bashrc
foundryup
```

The installer adds Foundry to the current user's home directory. `foundryup` downloads the Foundry CLI tools.

### Step 5.2 — Verify the installation

```bash
forge --version
cast --version
anvil --version
```

All three commands should print version information. If the shell cannot find the commands, close and reopen the VM shell, or run:

```bash
source ~/.bashrc
```

---

## 6. Create a Solidity smart contract

### What will the contract do?

Students will implement `LabRegistry`, a tiny registry of records. Each record contains:

- a human-readable label;
- a content reference (a placeholder in Phase 1 and an IPFS CID in Phase 2);
- a timestamp assigned by the local chain;
- the address that submitted the record.

The contract stores records on the development chain. The `addRecord` function changes contract state, while `getRecord` reads a record without changing state.

### Step 6.1 — Create the project directories

Inside the Ubuntu VM:

```bash
mkdir -p ~/ds-labs/blockchain-lab/src
mkdir -p ~/ds-labs/blockchain-lab/test
cd ~/ds-labs/blockchain-lab
```

Create the Foundry project configuration:

```bash
cat > foundry.toml <<'EOF'
[profile.default]
src = "src"
out = "out"
test = "test"
libs = ["lib"]
solc_version = "0.8.24"
optimizer = true
optimizer_runs = 200
EOF
```

This configuration tells Foundry where source and test files are located and selects Solidity compiler version `0.8.24` for reproducible classroom results.

### Step 6.2 — Write the smart contract

Create `src/LabRegistry.sol`:

```bash
cat > src/LabRegistry.sol <<'EOF'
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

contract LabRegistry {
    struct Record {
        string label;
        string contentRef;
        uint256 timestamp;
        address submittedBy;
    }

    uint256 public recordCount;
    mapping(uint256 => Record) private records;

    event RecordAdded(
        uint256 indexed id,
        string label,
        string contentRef,
        address indexed submittedBy,
        uint256 timestamp
    );

    function addRecord(
        string calldata label,
        string calldata contentRef
    ) external {
        require(bytes(label).length > 0, "label required");
        require(bytes(contentRef).length > 0, "content reference required");

        uint256 id = ++recordCount;
        records[id] = Record({
            label: label,
            contentRef: contentRef,
            timestamp: block.timestamp,
            submittedBy: msg.sender
        });

        emit RecordAdded(id, label, contentRef, msg.sender, block.timestamp);
    }

    function getRecord(
        uint256 id
    ) external view returns (
        string memory label,
        string memory contentRef,
        uint256 timestamp,
        address submittedBy
    ) {
        require(id > 0 && id <= recordCount, "record does not exist");

        Record storage record = records[id];
        return (
            record.label,
            record.contentRef,
            record.timestamp,
            record.submittedBy
        );
    }
}
EOF
```

Inspect the file:

```bash
cat src/LabRegistry.sol
```

### Step 6.3 — Understand the Solidity code

| Code element | Purpose |
|---|---|
| `pragma solidity 0.8.24;` | Requires the specified compiler version |
| `struct Record` | Groups the fields that make up one record |
| `uint256 public recordCount` | Stores the number of records; Solidity automatically generates a getter for this public variable |
| `mapping(uint256 => Record) private records` | Maps each record ID to its data; the mapping is not exposed directly as a public getter |
| `msg.sender` | Address that sent the transaction calling the function |
| `block.timestamp` | Timestamp associated with the block executing the transaction |
| `require(...)` | Rejects invalid input or a nonexistent record |
| `external` | Function is intended to be called from outside the contract |
| `view` | Function reads contract state but does not modify it |
| `event RecordAdded(...)` | Writes an event log that clients can use to discover record submissions |
| `emit` | Emits the event into the transaction receipt/logs |

The contract's `contentRef` field is a string. Phase 1 uses a demonstration value such as `demo-cid-001`; it is **not** a real IPFS CID. Phase 2 will replace it with a CID returned by `ipfs add`.

---

## 7. Compile the smart contract

### Step 7.1 — Build

From `~/ds-labs/blockchain-lab`, run:

```bash
forge build
```

Foundry should compile `LabRegistry.sol` and report success. If compilation fails, read the first compiler error carefully; common causes are typos, missing braces, or a compiler-version mismatch.

### Step 7.2 — Inspect the generated artifacts

```bash
find out -maxdepth 3 -type f
```

The output directory should contain an artifact for `LabRegistry`, typically at:

```text
out/LabRegistry.sol/LabRegistry.json

or 

out/build-info/aa77c801e1761a6b.json
out/LabRegistry.sol/LabRegistry.json
```

The artifact contains metadata including the contract ABI and compiled bytecode. The two concepts are different:

- **ABI (Application Binary Interface):** describes how a client encodes calls and decodes responses for a contract.
- **Bytecode:** compiled EVM instructions used when deploying or executing the contract.

Compilation does not deploy the contract. The bytecode is an output of the compiler; deployment is a separate transaction in the next steps.

Optional inspection:

```bash
jq '.abi' out/LabRegistry.sol/LabRegistry.json
jq -r '.bytecode.object' out/LabRegistry.sol/LabRegistry.json | head -c 120
printf '\n'
```

### Step 7.3 — Correct a deliberate compile error (optional)

Ask students to change `uint256` to an invalid type or remove a semicolon, run `forge build`, note the error, then restore the correct code and build successfully. This teaches the difference between a source-code error and a runtime transaction failure.

---

## 8. Write and run a contract test

A test checks contract behavior before deployment. This test uses Solidity's built-in `require` and does not need an external testing library.

### Step 8.1 — Create the test

```bash
cat > test/LabRegistry.t.sol <<'EOF'
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import {LabRegistry} from "../src/LabRegistry.sol";

contract LabRegistryTest {
    function testAddAndReadRecord() public {
        LabRegistry registry = new LabRegistry();
        registry.addRecord("week-1", "demo-cid-001");

        require(registry.recordCount() == 1, "record count should be one");

        (
            string memory label,
            string memory contentRef,
            uint256 timestamp,
            address submittedBy
        ) = registry.getRecord(1);

        require(
            keccak256(bytes(label)) == keccak256(bytes("week-1")),
            "label mismatch"
        );
        require(
            keccak256(bytes(contentRef)) == keccak256(bytes("demo-cid-001")),
            "content reference mismatch"
        );
        require(timestamp > 0, "timestamp should be set");
        require(submittedBy == address(this), "submitter mismatch");
    }
}
EOF
```

### Step 8.2 — Run the test

```bash
forge test -vv
```

Expected result: Foundry discovers and passes `testAddAndReadRecord`.

```text
[⠊] Compiling...
[⠢] Compiling 2 files with Solc 0.8.24
[⠰] Solc 0.8.24 finished in 181.32ms
Compiler run successful!

Ran 1 test for test/LabRegistry.t.sol:LabRegistryTest
[PASS] testAddAndReadRecord() (gas: 162032)
Suite result: ok. 1 passed; 0 failed; 0 skipped; finished in 634.08µs (437.75µs CPU time)

Ran 1 test suite in 14.03ms (634.08µs CPU time): 1 tests passed, 0 failed, 0 skipped (1 total tests)
```

**Discussion:** The test deploys a fresh instance of `LabRegistry` in the test environment. It is separate from the Anvil chain that students will start in the next section.

---

## 9. Start the local blockchain with Anvil

Anvil runs a local Ethereum-compatible development node and exposes a JSON-RPC endpoint. For this lab, students use the node entirely from inside the Ubuntu VM.

### Step 9.1 — Open a second terminal

Keep the current Ubuntu terminal available for project commands. Open a second terminal on the host and run:

```bash
multipass shell ds-lab
```

Both shells connect to the same VM.

### Step 9.2 — Run Anvil

In the **second VM shell**, run:

```bash
anvil
```

Leave this command running. Anvil prints an RPC endpoint, several development accounts, and their private keys. The endpoint is normally `http://127.0.0.1:8545` from inside the VM.

> **Security warning:** Anvil's default accounts and private keys are for local development and are publicly known. Use them only against the local Anvil instance. Never use these keys on a public network, with real funds, or for personal wallets. Do not expose the local RPC endpoint to an untrusted network.

### Step 9.3 — Verify the node from the project shell

Return to the first VM shell. Set the RPC URL:

```bash
export RPC_URL="http://127.0.0.1:8545"
```

Check that Anvil responds:

```bash
cast chain-id --rpc-url "$RPC_URL"
cast block-number --rpc-url "$RPC_URL"
```

Anvil normally uses chain ID `31337`. Record the initial block number for the lab report.

---

## 10. Deploy the contract to Anvil

Deployment sends the compiled contract bytecode to the local chain. The chain executes a deployment transaction and returns a contract address.

### Step 10.1 — Set a development private key

Copy the **first private key shown in the Anvil terminal**. In the project shell, set it as an environment variable, replacing the example text with the key from your own Anvil session:

```bash
export ANVIL_PRIVATE_KEY='PASTE_THE_LOCAL_ANVIL_PRIVATE_KEY_HERE'
```

Do not include explanatory words in the value. Do not save this key in a source-code file or commit it to Git.

### Step 10.2 — Deploy using `forge create`

Make sure you are in the project directory:

```bash
cd ~/ds-labs/blockchain-lab
forge create src/LabRegistry.sol:LabRegistry \
  --rpc-url "$RPC_URL" \
  --private-key "$ANVIL_PRIVATE_KEY" \
  --broadcast
```

The `--broadcast` flag sends the deployment transaction to Anvil; without it, `forge create` performs a dry run. The command should print the deployer address, a **Deployed to** contract address, and a transaction hash.

If it successfully created, it will returned with similar output:
```text
  --rpc-url "$RPC_URL" \
  --private-key "$ANVIL_PRIVATE_KEY" \
  --broadcast
[⠊] Compiling...
[⠢] Compiling 1 files with Solc 0.8.24
[⠆] Solc 0.8.24 finished in 111.19ms
Compiler run successful!
Deployer: 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266
Deployed to: 0x5FbDB2315678afecb367f032d93F642f64180aa3
Transaction hash: 0x90afcf3fb9e2ea64fad6475462ae47de3841ca5624db1122b21fedf1f922abac
```

Copy the deployed address and set it in the shell. Replace the placeholder below:

```bash
export CONTRACT_ADDRESS='PASTE_THE_DEPLOYED_CONTRACT_ADDRESS_HERE'
export CONTRACT_ADDRESS='0x5FbDB2315678afecb367f032d93F642f64180aa3'
```

Confirm the value:

```bash
echo "$CONTRACT_ADDRESS"
```

### Step 10.3 — Check the deployment transaction

```bash
cast block-number --rpc-url "$RPC_URL"
```

The block number should normally be greater than it was before deployment because Anvil mines the deployment transaction.

**Concept check:** A contract's address is not the source-code filename. It is the address assigned to the deployed contract on the particular chain. If Anvil is restarted, its default in-memory chain and the address/state from this session are not preserved.

---

## 11. Interact with the deployed contract using `cast`

### Step 11.1 — Read the record count

```bash
cast call "$CONTRACT_ADDRESS" \
  'recordCount()(uint256)' \
  --rpc-url "$RPC_URL"
```

Expected result before any record is submitted: `0`.

This is a read-only call. It does not create a transaction or change blockchain state.

### Step 11.2 — Submit a record

```bash
cast send "$CONTRACT_ADDRESS" \
  'addRecord(string,string)' \
  'week-1' \
  'demo-cid-001' \
  --rpc-url "$RPC_URL" \
  --private-key "$ANVIL_PRIVATE_KEY"
```

This is a state-changing transaction. The command should return transaction details, including a transaction hash, similar to this:

```text
blockNumber          2
contractAddress      
cumulativeGasUsed    138568
effectiveGasPrice    878890418
from                 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266
gasUsed              138568
logs                 [{"address":"0x5fbdb2315678afecb367f032d93f642f64180aa3","topics":["0xf755fae179d056de2b417fd1fbe466ef179902cda18bbfaf44f5c35767017b76","0x0000000000000000000000000000000000000000000000000000000000000001","0x000000000000000000000000f39fd6e51aad88f6f4ce6ab8827279cfffb92266"],"data":"0x000000000000000000000000000000000000000000000000000000000000006000000000000000000000000000000000000000000000000000000000000000a0000000000000000000000000000000000000000000000000000000006ad9715b00000000000000000000000000000000000000000000000000000000000000067765656b2d310000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000c64656d6f2d6369642d3030310000000000000000000000000000000000000000","blockHash":"0x1751f5eca170d84d83df8eeefd0dfa51795d54f76761421fbadf4f97f57018c4","blockNumber":"0x2","blockTimestamp":"0x6ad9715b","transactionHash":"0x98556d9ddf3d7a970b766ef96ea02bb030149c05ed8fa3d69e5ad6ceee1c722b","transactionIndex":"0x0","logIndex":"0x0","removed":false}]
logsBloom            0x00000000000000000000000000800000000000000000000020000000000000000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000040000000000000000000000000040000000000000000100000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000200000000000000000000000000000000000000000000000000000000000000000000000000000040000000200000000000000000000000002000000000000000000040000000000000000000000000000000000000000000000000000000000000000000
root                 
status               1 (success)
transactionHash      0x98556d9ddf3d7a970b766ef96ea02bb030149c05ed8fa3d69e5ad6ceee1c722b
transactionIndex     0
type                 2
blobGasPrice         
blobGasUsed          
to                   0x5FbDB2315678afecb367f032d93F642f64180aa3
```

### Step 11.3 — Read the count again

```bash
cast call "$CONTRACT_ADDRESS" \
  'recordCount()(uint256)' \
  --rpc-url "$RPC_URL"
```

Expected result: `1`.

### Step 11.4 — Read record 1

```bash
cast call "$CONTRACT_ADDRESS" \
  'getRecord(uint256)(string,string,uint256,address)' \
  1 \
  --rpc-url "$RPC_URL"
```

The decoded output should include:

- `week-1` as the label;
- `demo-cid-001` as the content reference;
- a timestamp;
- the submitting account address.

### Step 11.5 — Submit a second record

```bash
cast send "$CONTRACT_ADDRESS" \
  'addRecord(string,string)' \
  'week-2' \
  'demo-cid-002' \
  --rpc-url "$RPC_URL" \
  --private-key "$ANVIL_PRIVATE_KEY"

cast call "$CONTRACT_ADDRESS" \
  'recordCount()(uint256)' \
  --rpc-url "$RPC_URL"
```

Expected count: `2`. Read record 2 by calling `getRecord` with argument `2`.

### Step 11.6 — Observe a rejected call (optional)

Call `getRecord` for an ID that does not exist:

```bash
cast call "$CONTRACT_ADDRESS" \
  'getRecord(uint256)(string,string,uint256,address)' \
  99 \
  --rpc-url "$RPC_URL"
```

The call should revert with `record does not exist`. Discuss how `require` guards contract state and rejects invalid input.

### CLI command summary

| Command | Role | Changes chain state? |
|---|---|---|
| `forge build` | Compile Solidity | No |
| `forge test` | Run tests in an isolated test environment | No change to the Anvil chain |
| `anvil` | Start a local EVM development node | Creates/runs a local chain process |
| `forge create` | Deploy compiled contract | Yes: deployment transaction |
| `cast call` | Read contract data | No, for these read-only functions |
| `cast send` | Submit a transaction to a function that changes state | Yes |

---

## 12. How this relates to distributed systems

Discuss these points with students:

1. **State:** `recordCount` and `records` are contract state stored by the EVM chain.
2. **Transactions:** `addRecord` changes state through a submitted transaction. In Anvil's default development configuration, transactions are mined automatically.
3. **Addressing:** The contract address identifies one deployed contract on one chain.
4. **RPC:** `cast` communicates with Anvil through the node's JSON-RPC interface.
5. **Events:** `RecordAdded` creates an event log in the transaction receipt; an application could monitor those logs.
6. **Trust boundaries:** A local chain is controlled by the local development process. It does not provide the decentralization, independent validators, or adversarial fault tolerance of a public or properly configured permissioned network.
7. **Persistence:** Anvil's default mode is intended for development and keeps its chain state in memory. Restarting it normally resets the chain unless state persistence options are configured.

### Mini whiteboard exercise

Ask students to trace this sequence:

```text
Solidity source
    │ forge build
    ▼
ABI + bytecode
    │ forge create (deployment transaction)
    ▼
Contract address on Anvil
    │ cast send addRecord(...)
    ▼
Transaction mined → contract state changes → event emitted
    │ cast call getRecord(1)
    ▼
Client reads state through JSON-RPC
```

---

## 13. Assessment tasks

Students should submit their answers and terminal outputs in a short lab report.

### Task A — Modify the contract

Add a new function named `getSubmitter(uint256 id)` that returns the submitter address for a valid record. It must reject nonexistent IDs. Rebuild and rerun the tests.

### Task B — Extend the test

Add a test that submits two records and checks that `recordCount()` equals `2` and that the second record has the correct label.

### Task C — Compare calls and transactions

Explain why `cast call` can read a record without submitting a transaction, whereas `cast send` is needed to add one. Identify which command produces a transaction hash.

### Task D — Blockchain versus IPFS

Explain why it is inefficient to store a large file directly in a smart contract. Describe how the next lab can store the file in IPFS and put its CID in `contentRef` instead. State why keeping a CID on-chain does not, by itself, guarantee that an IPFS node will keep providing the content forever.

### Lab report checklist

- [ ] Multipass and Ubuntu VM successfully started.
- [ ] Foundry command versions recorded.
- [ ] Solidity contract source included.
- [ ] `forge build` output captured.
- [ ] `forge test -vv` output captured.
- [ ] Contract deployment address and deployment transaction hash recorded.
- [ ] Output of `recordCount()` recorded before and after submissions.
- [ ] Output of `getRecord(1)` recorded.
- [ ] Short explanation of state, transaction, address, event, and RPC included.
- [ ] Answers to assessment Tasks A–D included.

Do not include private keys in the report.

---

## 14. Troubleshooting

### `multipass` is not recognized

Multipass is not installed or its executable is not on the host OS path. Revisit the official installation instructions, restart the terminal, and retry `multipass version`.

### VM launch fails

Check whether hardware virtualization is enabled and whether another hypervisor configuration is conflicting with Multipass. Check host free disk space and RAM. Reduce VM resources if needed, but keep only one lab VM active.

### `forge`, `cast`, or `anvil` is not found

Run `source ~/.bashrc`, then check the installation again. If it still fails, restart the VM shell and follow the current Foundry installation instructions.

### `forge build` cannot download Solidity compiler

The first build may need to download `solc` version `0.8.24`. Check internet access and any campus proxy/firewall restrictions. Verify the configured version in `foundry.toml` matches the pragma in the source file.

### `Connection refused` from `cast`

Confirm that `anvil` is still running in the second terminal. From inside the VM, check that `RPC_URL` is `http://127.0.0.1:8545`. Do not use the host's browser or host address for commands running inside the VM.

### Contract address or private key is incorrect

Copy the deployed contract address from the current `forge create` output. Copy a private key only from the current local Anvil output. Make sure both variables were set in the terminal where commands are being run.

### The count unexpectedly returned to zero

The local Anvil process may have been stopped and restarted, resetting its default in-memory chain. Redeploy the contract and submit the records again. Source files and compiler outputs remain in the VM, but default chain state should not be assumed to persist.

### A contract call reverts

Check the record ID and arguments. `getRecord` rejects IDs less than `1` or greater than `recordCount`, and `addRecord` rejects an empty label or content reference.

---


## Phase 2: IPFS Content-Addressed Storage (follow-up lab)

## 15. Phase 2 preview: IPFS CLI lab

The IPFS lab follows Phase 1 and reuses the same VM. It teaches content addressing and demonstrates how a real CID can be placed into the `LabRegistry` contract.

Official references:

- [Install IPFS Kubo from the command line](https://docs.ipfs.tech/install/command-line/)
- [Kubo basic CLI operations](https://docs.ipfs.tech/how-to/kubo-basic-cli/)
- [Initialize a Kubo node and interact with IPFS](https://docs.ipfs.tech/how-to/command-line-quick-start/)

> Check the official installation page before teaching the follow-up lab because Kubo versions and platform-specific binary names can change. The example below is for a Linux x86-64 VM; select the correct package for the student's VM architecture.

### Step 15.1 — Install Kubo

Follow the current official Linux instructions to download the Kubo binary, extract it, and install the `ipfs` executable. Do the following instruction to each VM node:

```bash
wget https://github.com/ipfs/kubo/releases/download/v0.43.1/kubo_v0.43.1_linux-amd64.tar.gz
tar -zxvf kubo_v0.43.1_linux-amd64.tar.gz
cd kubo
sudo bash install.sh
> Moved ./ipfs to /usr/local/bin
```

Verify:

```bash
ipfs --version
```


### Step 15.2 — Initialize the node

```bash
ipfs init
```

For this introductory local lab, the default profile is sufficient. Do not expose the API port to untrusted networks.

### Step 15.3 — Start the IPFS daemon

In one VM shell, run:

```bash
ipfs daemon
```

Leave the daemon running. Open another VM shell for the following commands.

### Step 15.4 — Add a file

```bash
mkdir -p ~/ds-labs/ipfs-lab
cd ~/ds-labs/ipfs-lab
printf 'Distributed Systems Lab: content-addressed storage.\n' > sample.txt
ipfs add sample.txt
```

Record the CID printed by `ipfs add`. The CID identifies the content in IPFS; it is not simply a filename. If file content changes, the resulting CID will normally change too.

### Step 15.5 — Retrieve the file by CID

Replace `PASTE_CID_HERE` with the CID shown in the previous command:

```bash
ipfs cat PASTE_CID_HERE
```

Expected result: the original text appears in the terminal.

### Step 15.6 — Register the CID on the local chain

If the Anvil node is still running and the contract is deployed in the current Anvil session, return to the blockchain project shell and set `CID` to the actual CID returned by IPFS:

```bash
export CID='PASTE_CID_HERE'
cast send "$CONTRACT_ADDRESS" \
  'addRecord(string,string)' \
  'ipfs-week-1' \
  "$CID" \
  --rpc-url "$RPC_URL" \
  --private-key "$ANVIL_PRIVATE_KEY"
```

Then read the new record using `getRecord` with the new record ID. This shows how the blockchain can record a content reference while IPFS handles file retrieval.

### Phase 2 learning points

- IPFS is content-addressed: the identifier is derived from the content's representation, rather than being a conventional server path.
- The blockchain record and the IPFS file have separate roles and separate lifecycle concerns.
- Writing a CID to a blockchain does not make IPFS content permanently available; persistence and pinning/provider availability must be considered separately.
- The single local IPFS node is a starting point. A later extension can run multiple peers and measure retrieval behavior between them.

---

## 16. Stop, restart, and clean up

### Stop the VM but keep its files

Exit the VM shell, then run on the host OS:

```bash
multipass stop ds-lab
```

Start it again later:

```bash
multipass start ds-lab
multipass shell ds-lab
```

The VM's filesystem persists across a stop/start cycle. Anvil's default in-memory chain state does not necessarily persist after the Anvil process exits.

### Delete the VM (destructive)

Only do this after backing up any work that needs to be kept:

```bash
multipass delete ds-lab
multipass purge ds-lab
```

These commands remove the VM. Students should commit project files to their course Git repository or otherwise copy them out before deleting the VM.

---

## 17. Instructor notes and possible extensions

1. **Keep the first lesson single-node and CLI-based.** The purpose is to reduce setup complexity and focus on contract compilation, deployment, state, and RPC interactions.
2. **Avoid real funds and public networks.** All transactions in the lesson should target the local Anvil endpoint.
3. **Link the phases intentionally.** In Phase 1, `contentRef` is a placeholder. In Phase 2, students replace it with a real IPFS CID.
4. **Later multi-node experiment:** Use multiple local peers or additional VMs only after students understand the single-node workflow. A separate lab should define node identities, networking, synchronization, and what is meant by consensus.
5. **Possible next modules:** IPFS, RPC, gRPC, OpenMPI, then a comparison of communication patterns and failure modes across these systems.

### Optional research questions

- What data is stored on-chain and what data is stored off-chain?
- What changes if a transaction is submitted by a different account?
- Which contract properties are checked by the test, and which properties are not yet tested?
- What happens when the same file is added to IPFS twice without changing its content?
- How would students design an experiment that measures retrieval latency across two IPFS peers?

---

## References

- Canonical, **Multipass documentation**: https://canonical.com/multipass/docs/latest
- Canonical, **Getting started with Multipass**: https://canonical.com/multipass/docs/latest/tutorial/getting-started/
- Foundry, **Installation**: https://getfoundry.sh/introduction/installation/
- Foundry, **Anvil**: https://getfoundry.sh/anvil/overview
- Solidity, **Using the Compiler**: https://docs.solidity.org/en/latest/using-the-compiler.html
- IPFS Docs, **Install IPFS Kubo**: https://docs.ipfs.tech/install/command-line/
- IPFS Docs, **Basic CLI operations with Kubo**: https://docs.ipfs.tech/how-to/kubo-basic-cli/

---

## Appendix A — Bridge extension: register an off-chain file proof

Use this extension with the subsequent SeaweedFS distributed-storage lab. It does not replace `LabRegistry`; it introduces a second contract designed specifically for shared files.

### A.1 Design

- **SeaweedFS** stores the file bytes under a logical path such as `/lab/shared/course-note.txt`.
- **`StorageRegistry`** stores the file label, logical storage path, SHA-256 digest, timestamp, and registering account on the local Anvil chain.
- A client downloads the file through the SeaweedFS filer HTTP endpoint and recomputes SHA-256. The local digest must equal the on-chain digest.

The contract does not fetch the file, authenticate SeaweedFS, or guarantee file availability. It records a digest supplied by the registering client. The client-side comparison is what detects content that no longer matches the registered digest. The SeaweedFS endpoint is configured off-chain because Multipass VM IP addresses may change; the on-chain path is meaningful together with the course cluster endpoint.

### A.2 Create the bridge contract

Run inside `ds-lab`:

```bash
cd ~/ds-labs/blockchain-lab
cat > src/StorageRegistry.sol <<'EOF'
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

contract StorageRegistry {
    struct SharedFile {
        string label;
        string storagePath;
        bytes32 sha256Digest;
        uint256 registeredAt;
        address registeredBy;
    }

    uint256 public fileCount;
    mapping(uint256 => SharedFile) private files;

    event FileRegistered(
        uint256 indexed id,
        string label,
        string storagePath,
        bytes32 sha256Digest,
        address indexed registeredBy,
        uint256 registeredAt
    );

    function registerFile(
        string calldata label,
        string calldata storagePath,
        bytes32 sha256Digest
    ) external {
        require(bytes(label).length > 0, "label required");
        require(bytes(storagePath).length > 0, "storage path required");
        require(sha256Digest != bytes32(0), "SHA-256 digest required");

        uint256 id = ++fileCount;
        files[id] = SharedFile({
            label: label,
            storagePath: storagePath,
            sha256Digest: sha256Digest,
            registeredAt: block.timestamp,
            registeredBy: msg.sender
        });

        emit FileRegistered(
            id, label, storagePath, sha256Digest, msg.sender, block.timestamp
        );
    }

    function getFile(
        uint256 id
    ) external view returns (
        string memory label,
        string memory storagePath,
        bytes32 sha256Digest,
        uint256 registeredAt,
        address registeredBy
    ) {
        require(id > 0 && id <= fileCount, "file record does not exist");
        SharedFile storage file = files[id];
        return (
            file.label,
            file.storagePath,
            file.sha256Digest,
            file.registeredAt,
            file.registeredBy
        );
    }

    function getContentHash(uint256 id) external view returns (bytes32) {
        require(id > 0 && id <= fileCount, "file record does not exist");
        return files[id].sha256Digest;
    }
}
EOF
```

### A.3 Compile and test

```bash
forge build
```

Create a small test so the bridge contract is checked before it is deployed:

```bash
cat > test/StorageRegistry.t.sol <<'EOF'
// SPDX-License-Identifier: MIT
pragma solidity 0.8.24;

import {StorageRegistry} from "../src/StorageRegistry.sol";

contract StorageRegistryTest {
    function testRegisterFileAndReadDigest() public {
        StorageRegistry registry = new StorageRegistry();
        bytes32 expectedDigest = sha256(bytes("distributed systems lab"));

        registry.registerFile(
            "week-3-note",
            "/lab/shared/week-3-note.txt",
            expectedDigest
        );

        require(registry.fileCount() == 1, "file count should be one");
        require(
            registry.getContentHash(1) == expectedDigest,
            "SHA-256 digest mismatch"
        );

        (
            string memory label,
            string memory storagePath,
            bytes32 digest,
            uint256 registeredAt,
            address registeredBy
        ) = registry.getFile(1);

        require(
            keccak256(bytes(label)) == keccak256(bytes("week-3-note")),
            "label mismatch"
        );
        require(
            keccak256(bytes(storagePath)) ==
                keccak256(bytes("/lab/shared/week-3-note.txt")),
            "path mismatch"
        );
        require(digest == expectedDigest, "full record digest mismatch");
        require(registeredAt > 0, "timestamp should be set");
        require(registeredBy == address(this), "submitter mismatch");
    }
}
EOF
forge test -vv
```

Expected result: both the original `LabRegistry` test and the new `StorageRegistry` test pass. `forge build` compiles the new Solidity source; `forge test -vv` runs the tests in Foundry's isolated test environment.

### A.4 Connect this contract to the SeaweedFS lab

When the storage cluster is running and the file has been uploaded, the storage tutorial will ask you to:

1. Transfer `~/seaweedfs-lab.env` from the host to `ds-lab`, so `FILER_URL` points to the current SeaweedFS filer IP.
2. Download a stored file from SeaweedFS and calculate its hash with `sha256sum`.
3. Deploy `StorageRegistry` to the local Anvil chain using `forge create`.
4. Submit the file path and digest with `cast send registerFile(...)`.
5. Read the digest back with `cast call getContentHash(...)` and compare it with the downloaded file's hash.
6. Optionally overwrite the stored file with modified bytes and demonstrate that the digest no longer matches; restore the original file afterwards.

If Anvil is restarted, its in-memory chain state and deployed contract addresses are lost. Start Anvil again, redeploy `StorageRegistry`, and register the file again. Never use Anvil's default private keys with public networks or real funds.

### Go to [Lab 6: Distributed Storage with SeaweedFS Blockchain Interoperability](https://github.com/1r4one/microk8s-tutor/wiki/Lab-6:-Distributed-Storage-with-SeaweedFS---Blockchain-Interoperability) 
