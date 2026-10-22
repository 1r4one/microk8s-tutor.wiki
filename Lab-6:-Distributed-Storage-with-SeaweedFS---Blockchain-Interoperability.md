**Audience:** Third-year undergraduate students studying distributed systems  
**Format:** CLI-based practical lab; suitable for a GitHub Wiki  
**Platform:** Ubuntu 24.04 VMs created with Multipass  
**Deployment:** Native SeaweedFS binary on each VM; Docker is not required  
**Estimated time:** 2–3 hours

## 1. Lab overview

This lab deploys a small SeaweedFS distributed-storage cluster on one physical PC or laptop. The cluster uses several virtual machines so students can inspect communication between separate services and stop a storage node during a failure experiment. It then bridges to the preceding blockchain lab: a Solidity contract records the logical path and SHA-256 digest of a shared file, and students verify the downloaded file against the on-chain digest.

SeaweedFS is **not a drop-in IPFS replacement**. IPFS emphasizes content-addressed identifiers and peer-to-peer retrieval. SeaweedFS emphasizes distributed blob/file storage, replication, and APIs. This lab teaches distributed storage, replication placement, service discovery, and node failures—not the IPFS protocol.

### Learning objectives

By the end of the lab, students should be able to:

1. Deploy distributed storage components on separate virtual machines.
2. Explain the roles of a master, volume server, and filer.
3. Upload, list, retrieve, and delete files through an HTTP API.
4. Configure replicas across two rack labels and explain the meaning of replication code `010`.
5. Stop one volume-server VM and test whether a replicated file remains readable.
6. Register a SeaweedFS file path and SHA-256 digest in a Solidity smart contract deployed to the prior lab's local Anvil chain.
7. Retrieve a file, compare its digest with the on-chain value, and detect a content change.
8. Identify the limitations of simulating a distributed system on one physical host.

## 2. Architecture

The recommended low-resource setup uses three VMs. The master and filer share the control VM, while **each volume server has its own VM and data directory**.

```text
                        Student / host CLI
                               |
                         HTTP :8888
                               |
                 +---------------------------+
                 | VM: sw-master             |
                 | SeaweedFS master :9333    |
                 | SeaweedFS filer  :8888    |
                 +-------------+-------------+
                               |
                 master assigns locations and IDs
                         /             \
                        /               \
        +-----------------------+   +-----------------------+
        | VM: sw-volume1        |   | VM: sw-volume2        |
        | Volume server :8080   |<->| Volume server :8080   |
        | DC dc1 / rack1        |   | DC dc1 / rack2        |
        | Own persistent disk   |   | Own persistent disk   |
        +-----------------------+   +-----------------------+
                  Replication placement: 010
```

| VM | Services | vCPU | RAM | Virtual disk |
|---|---|---:|---:|---:|
| `sw-master` | Master + filer | 1 | 2 GB | 6 GB |
| `sw-volume1` | Volume server 1 | 1 | 1 GB | 6 GB |
| `sw-volume2` | Volume server 2 | 1 | 1 GB | 6 GB |
| **Storage cluster total** | | **3** | **4 GB** | **18 GB** |

This storage profile is designed to run alongside a small `ds-lab` blockchain VM configured with 1 vCPU and 4 GB RAM, for a combined target of 4 vCPUs and about 8 GB of assigned RAM. The two volume VMs are small teaching nodes and use 1 GB each; if a volume process is killed by the guest OOM manager, raise that VM to 1.5–2 GB. Multipass virtual disks are limits; actual host-disk usage depends on what the VMs store.

> **Important limitation:** The two volume-server VMs have separate guest filesystems, but both still use the same physical laptop, host operating system, and physical disk. This is a logical failure simulation, not physical fault tolerance.

The lab starts with one master to keep the setup simple. Therefore, the control plane is not highly available: stopping the master can interrupt new assignments and cluster coordination. The failure exercise focuses on loss of one *volume server* while the master and filer remain available.

### Link to the preceding blockchain lab

The integrated experiment uses two existing lab environments at once:

```text
Foundry / Anvil on VM ds-lab
        |  HTTP filer API + JSON-RPC separately
        |  SeaweedFS stores file bytes; Anvil stores path + SHA-256 digest
        v
SeaweedFS filer on sw-master  --->  volume data on sw-volume1 and sw-volume2
```

The file stays in SeaweedFS; the blockchain stores only its label, logical path, SHA-256 digest, timestamp, and registering account. The client—not the smart contract—downloads the file and computes SHA-256. A matching digest provides evidence that the bytes match the registered version; it does not prove file availability, authorize users, or automatically validate uploads inside the contract.

For the smart-contract source and Foundry test, see **Appendix A — Bridge extension** in the preceding `multipass_blockchain_ipfs_lab.md`. The same source is reproduced in the bridge experiment below so that this storage tutorial can also be used independently.

## 3. Prerequisites

Previous [Blockchain Lab experiment](https://github.com/1r4one/microk8s-tutor/wiki/Lab-5:-Distributed-Systems-Blockchain-CLI-and-IPFS).

On the physical host:

- Multipass installed and working.
- A Bash-compatible host terminal. The host commands below use Bash syntax; Windows students can run them in WSL or translate the small host-side parts to PowerShell.
- At least 8 GB of available RAM is recommended, with 16 GB preferred.
- Internet access to download the SeaweedFS release once, or a way to transfer the release archive from another computer.

SeaweedFS can run without Docker. This lab downloads the official release archive once and transfers the same binary to all three VMs.

### DNS/download note

If a VM cannot resolve external hostnames, downloading from inside that VM will fail. Try downloading the release archive on the physical host instead. If neither the host nor the VM can access GitHub, download the archive from the official release page on an Internet-connected computer and transfer the file to the lab host. Changing storage software will not fix a general DNS or network problem.

## 4. Create the three VMs

Run these commands on the **physical host**, not inside an existing VM:

```bash
multipass launch 24.04 --name sw-master  --cpus 1 --memory 2G --disk 6G
multipass launch 24.04 --name sw-volume1 --cpus 1 --memory 1G --disk 6G
multipass launch 24.04 --name sw-volume2 --cpus 1 --memory 1G --disk 6G
```

Check that all instances are running:

```bash
multipass list
multipass info sw-master
multipass info sw-volume1
multipass info sw-volume2
```

If `24.04` is not available in your Multipass installation, check available images with `multipass find` and choose an Ubuntu LTS image supported by your installation.

## 5. Find the VM IP addresses

The commands in this tutorial use IP addresses rather than assuming that VM hostnames resolve across the Multipass network. Create a small environment file on the host:

```bash
MASTER_IP="$(multipass info sw-master | awk '/IPv4:/{print $2; exit}')"
VOL1_IP="$(multipass info sw-volume1 | awk '/IPv4:/{print $2; exit}')"
VOL2_IP="$(multipass info sw-volume2 | awk '/IPv4:/{print $2; exit}')"

cat > "$HOME/seaweedfs-lab.env" <<EOF
export MASTER_IP="$MASTER_IP"
export VOL1_IP="$VOL1_IP"
export VOL2_IP="$VOL2_IP"
export FILER_URL="http://${MASTER_IP}:8888"
EOF

cat "$HOME/seaweedfs-lab.env"
```

Keep the IP addresses private to the lab. If the VMs are recreated or their addresses change, regenerate this file. In each new host terminal, run:

```bash
source "$HOME/seaweedfs-lab.env"
```

## 6. Download and install SeaweedFS on all VMs

This tutorial pins **SeaweedFS 4.48** as the example version so that all three VMs run the same binary. If the course adopts another release later, update the version and asset URL consistently across the lab.

First, identify the guest architecture:

```bash
multipass exec sw-master -- uname -m
```

Use `linux_amd64.tar.gz` for `x86_64`, or `linux_arm64.tar.gz` for `aarch64`/`arm64`. The following example uses the common x86-64 case. Run it on the physical host:

```bash
VERSION="4.48"
ASSET="linux_amd64.tar.gz"
URL="https://github.com/seaweedfs/seaweedfs/releases/download/${VERSION}/${ASSET}"

curl -fL --retry 3 -o "$ASSET" "$URL"
```

For ARM64 guests, set `ASSET="linux_arm64.tar.gz"` before running the download command. The archive must match the **VM architecture**, not merely the host OS name.

Transfer and install the archive on each VM:

```bash
for VM in sw-master sw-volume1 sw-volume2; do
  multipass transfer "$ASSET" "$VM:/home/ubuntu/$ASSET"
  multipass exec "$VM" -- bash -lc \
    "tar -xzf '/home/ubuntu/$ASSET' -C /home/ubuntu weed && \
     sudo install -m 0755 /home/ubuntu/weed /usr/local/bin/weed && \
     /usr/local/bin/weed version"
done
```

Each VM should print a SeaweedFS version. The binary is installed at `/usr/local/bin/weed`.

### If the host cannot download the archive

1. Open the official release page: <https://github.com/seaweedfs/seaweedfs/releases>.
2. Download the matching Linux archive (`linux_amd64.tar.gz` or `linux_arm64.tar.gz`) for version 4.48, or for the version selected by your instructor.
3. Place the archive in the current host directory and run the transfer/install loop above.

If the archive filename differs from the value in `ASSET`, set `ASSET` to the actual filename before running the loop.

## 7. Create persistent data directories

The master metadata, filer metadata, and volume data are stored in each VM's own filesystem. Run these commands on the host:

```bash
multipass exec sw-master -- mkdir -p /home/ubuntu/seaweedfs-data/master
multipass exec sw-master -- mkdir -p /home/ubuntu/seaweedfs-data/filer
multipass exec sw-volume1 -- mkdir -p /home/ubuntu/seaweedfs-data/volume
multipass exec sw-volume2 -- mkdir -p /home/ubuntu/seaweedfs-data/volume
```

The commands run as the default `ubuntu` user, so the directories are writable without changing ownership.

## 8. Start the SeaweedFS master

Open **Terminal 1** on the host and start the master. This is a foreground process; keep the terminal open while the lab is running.

```bash
source "$HOME/seaweedfs-lab.env"

multipass exec sw-master -- bash -lc \
  "/usr/local/bin/weed master \
  -mdir=/home/ubuntu/seaweedfs-data/master \
  -ip=${MASTER_IP} -ip.bind=0.0.0.0 \
  -port=9333 -peers=none \
  -defaultReplication=010 \
  -volumeSizeLimitMB=64 \
  -telemetry=false"
```

Important options:

- `-mdir`: persistent directory for master metadata.
- `-ip`: advertised address that the other services should contact.
- `-ip.bind=0.0.0.0`: listen on the VM's network interfaces.
- `-peers=none`: use a single master for this introductory experiment.
- `-defaultReplication=010`: request one additional replica on another rack in the same data center.
- `-volumeSizeLimitMB=64`: keep the lab's volume sizes modest.

Do not close Terminal 1. Open another terminal for the next service.

## 9. Start volume server 1

In **Terminal 2** on the host:

```bash
source "$HOME/seaweedfs-lab.env"

multipass exec sw-volume1 -- bash -lc \
  "/usr/local/bin/weed volume \
  -dir=/home/ubuntu/seaweedfs-data/volume \
  -max=5 \
  -master=${MASTER_IP}:9333 \
  -ip=${VOL1_IP} -ip.bind=0.0.0.0 \
  -port=8080 \
  -dataCenter=dc1 -rack=rack1"
```

This process stores actual file data on `sw-volume1`. It advertises itself as belonging to data center `dc1`, rack `rack1`.

## 10. Start volume server 2

In **Terminal 3** on the host:

```bash
source "$HOME/seaweedfs-lab.env"

multipass exec sw-volume2 -- bash -lc \
  "/usr/local/bin/weed volume \
  -dir=/home/ubuntu/seaweedfs-data/volume \
  -max=5 \
  -master=${MASTER_IP}:9333 \
  -ip=${VOL2_IP} -ip.bind=0.0.0.0 \
  -port=8080 \
  -dataCenter=dc1 -rack=rack2"
```

Although the volume server listens on port `8080`, it runs on a different VM from volume server 1, so there is no port conflict. The unique rack labels (`rack1` and `rack2`) allow the master to place replicas on different racks.

## 11. Start the filer

The filer provides the path-based HTTP API used by students. It is a separate SeaweedFS process but shares the master VM to keep the lab small.

In **Terminal 4** on the host:

```bash
source "$HOME/seaweedfs-lab.env"

multipass exec sw-master -- bash -lc \
  "/usr/local/bin/weed filer \
  -master=${MASTER_IP}:9333 \
  -ip=${MASTER_IP} -ip.bind=0.0.0.0 \
  -port=8888 \
  -defaultStoreDir=/home/ubuntu/seaweedfs-data/filer"
```

The filer uses an embedded on-disk metadata store under `/home/ubuntu/seaweedfs-data/filer` for this lab. Keep this directory when restarting the filer; deleting it removes the local filer namespace metadata.

At this point, the lab has four foreground processes: master, volume 1, volume 2, and filer. Keep each terminal open. If a process exits, check its terminal output before restarting it.

## 12. Verify the cluster

On the host, open a **fifth terminal** and run:

```bash
source "$HOME/seaweedfs-lab.env"
curl -sS "http://${MASTER_IP}:9333/cluster/status?pretty=y"
```

Review the returned cluster topology for the two volume servers and the rack labels. You can also open the master status page in a browser:

```text
http://MASTER_IP:9333
```

Replace `MASTER_IP` with the actual value printed in `~/seaweedfs-lab.env`.

If a volume server does not appear, confirm that its foreground process is running, that the `-master` value points to the correct master IP, and that the VM network allows traffic between the instances.

## 13. Experiment A — Upload, list, retrieve, and delete a file

Create a small sample file on the host:

```bash
printf 'SeaweedFS distributed storage lab\nFile replicated across two racks.\n' > sample.txt
```

Upload the file to the filer and explicitly request replication placement `010`:

```bash
source "$HOME/seaweedfs-lab.env"
curl -i -T sample.txt "${FILER_URL}/lab/sample.txt?replication=010"
```

A successful request normally returns an HTTP `201 Created` response. The `lab` directory is created automatically if necessary.

List the directory:

```bash
curl -sS "${FILER_URL}/lab/?pretty=y"
```

Download the file and compare it with the original:

```bash
curl -fS "${FILER_URL}/lab/sample.txt" -o sample-downloaded.txt
cmp sample.txt sample-downloaded.txt && echo "PASS: downloaded file matches"
```

Delete the test file after you have completed the remaining experiments:

```bash
curl -i -X DELETE "${FILER_URL}/lab/sample.txt"
```

**Record for your lab report:** the HTTP status codes, file size, and the result of `cmp`.

## 14. Experiment B — Understand the replication code

SeaweedFS uses a three-digit placement code `xyz`:

- `x`: replicas in other data centers.
- `y`: replicas on other racks in the same data center.
- `z`: replicas on other volume servers in the same rack.

For this lab:

- `000` means no extra replica.
- `001` means one extra copy on another volume server in the same rack.
- `010` means one extra copy on another rack in the same data center.

This experiment uses `010` because the two volume servers were deliberately assigned to `dc1/rack1` and `dc1/rack2`. With two copies, the intended placement is one original plus one additional replica. This setting does **not** mean “ten replicas.”

Upload another file with the placement explicitly specified:

```bash
printf 'Replication experiment\n' > replication-test.txt
curl -i -T replication-test.txt "${FILER_URL}/lab/replication-test.txt?replication=010"
```

Inspect the cluster status page and the volume-server logs. In the lab report, explain how the rack labels and replication code work together. Do not infer exact physical durability from two VMs on one laptop.

## 15. Experiment C — Simulate a volume-server failure

This experiment tests availability of a file with a replica on the other rack. First make sure `replication-test.txt` can be downloaded and compared successfully.

### C1. Stop volume server 1's VM

On the host:

```bash
multipass stop sw-volume1
```

Do not stop the master, filer, or volume 2. Try to retrieve the previously uploaded file:

```bash
source "$HOME/seaweedfs-lab.env"
curl -fS "${FILER_URL}/lab/replication-test.txt" -o after-failure.txt
cmp replication-test.txt after-failure.txt && echo "PASS: replicated file remains readable"
```

If the test succeeds, explain why the remaining copy on the other rack can serve the data. If it fails, check that the upload returned success, both volume servers had registered before the upload, and the file was written with `replication=010`.

### C2. Restart volume server 1

Start the VM again:

```bash
multipass start sw-volume1
```

Starting the VM does not automatically restart the manually launched SeaweedFS process. In a new host terminal, run:

```bash
source "$HOME/seaweedfs-lab.env"
multipass exec sw-volume1 -- bash -lc \
  "/usr/local/bin/weed volume \
  -dir=/home/ubuntu/seaweedfs-data/volume \
  -max=5 \
  -master=${MASTER_IP}:9333 \
  -ip=${VOL1_IP} -ip.bind=0.0.0.0 \
  -port=8080 \
  -dataCenter=dc1 -rack=rack1"
```

Wait for the volume server to register again, then refresh the master status page. Repeat the download and comparison test.

> **Expected learning point:** Replication can preserve read availability through one volume-server failure when a healthy replica exists. It does not protect against loss of the master VM, filer metadata, both volume VMs, or the single physical host.

## 16. Cross-lab bridge experiment — register a SeaweedFS file on the blockchain

**Goal:** Upload a shared file to the three-VM SeaweedFS cluster, store its logical path and SHA-256 digest in the Solidity `StorageRegistry` contract, then verify that a downloaded copy matches the on-chain digest.

### 16.1 Confirm both lab environments are running

On the host, check that the blockchain VM and storage VMs are running:

```bash
multipass list
```

Start `ds-lab` if it is stopped:

```bash
multipass start ds-lab
```

The recommended integrated profile is `ds-lab` = 1 vCPU / 4 GB RAM, `sw-master` = 1 vCPU / 2 GB, and each volume VM = 1 vCPU / 1 GB. If you kept the original 2-vCPU / 6-GB blockchain VM or 2-GB volume VMs, the allocated resources are higher; close unnecessary applications and monitor host memory.

Transfer the SeaweedFS address file from the host into `ds-lab`. This file contains only the cluster IPs and endpoint—not a private key:

```bash
source "$HOME/seaweedfs-lab.env"
multipass transfer "$HOME/seaweedfs-lab.env" ds-lab:/home/ubuntu/seaweedfs-lab.env
```

Open a shell into the blockchain VM:

```bash
multipass shell ds-lab
```

Inside `ds-lab`, check that it can reach the SeaweedFS filer over the Multipass network:

```bash
source ~/seaweedfs-lab.env
curl -i "$FILER_URL/healthz"
```

Expected result: HTTP `200 OK`. If this fails, confirm that the three storage VMs are running, the filer process is running, and `MASTER_IP` in the transferred file matches the current IP shown by `multipass info sw-master` on the host. Re-transfer the env file if the IP changed.

### 16.2 Create and upload the shared file

Keep the Anvil chain from the blockchain lab running. If Anvil is not running, open another host terminal, enter `multipass shell ds-lab`, and run `anvil`. Keep that terminal open. In a separate `ds-lab` shell, set `RPC_URL` and the local development private key printed by Anvil:

```bash
export RPC_URL="http://127.0.0.1:8545"
export ANVIL_PRIVATE_KEY='PASTE_A_PRIVATE_KEY_FROM_THIS_ANVIL_SESSION'
```

Use only a default private key printed by the local Anvil development node. Never use it on a public chain or with real funds.

Create a file in the blockchain project directory and upload it to SeaweedFS. Run inside `ds-lab`:

```bash
cd ~/ds-labs/blockchain-lab
source ~/seaweedfs-lab.env

cat > course-note.txt <<'EOF'
Distributed Systems Lab: Blockchain and SeaweedFS bridge.
The blockchain stores this file's path and SHA-256 digest.
The file bytes remain in the distributed storage cluster.
EOF

export STORAGE_PATH="/lab/shared/course-note.txt"
curl -fS -T course-note.txt "${FILER_URL}${STORAGE_PATH}?replication=010"
```

The upload should succeed. The `010` placement requests one additional copy on another rack in the same data center, using the rack labels configured in this lab.

Download the stored file back through the filer and compare the bytes:

```bash
curl -fS "${FILER_URL}${STORAGE_PATH}" -o course-note-from-seaweedfs.txt
cmp course-note.txt course-note-from-seaweedfs.txt \
  && echo "PASS: SeaweedFS download matches local file"
```

Calculate the SHA-256 digest from the downloaded copy:

```bash
export FILE_SHA256="$(sha256sum course-note-from-seaweedfs.txt | awk '{print $1}')"
echo "SHA-256: $FILE_SHA256"
```

Save this digest in the lab report. The exact 64-hex-character digest depends on the file's bytes, so students should calculate it rather than copy a hard-coded example.

### 16.3 Create, compile, and test `StorageRegistry`

The preceding blockchain tutorial includes this contract in its Appendix A. If you did not create it earlier, create the source now:

```bash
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

Create the bridge contract test:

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
```

Compile the Solidity source and run the bridge test:

```bash
forge build
forge test -vv
```

The contract stores a `bytes32` digest. `sha256sum` outputs 64 hexadecimal characters; prefix the digest with `0x` when passing it to `cast` as a `bytes32` argument.

### 16.4 Deploy the bridge contract to Anvil

Deploy to the same local Anvil endpoint that is currently running:

```bash
forge create src/StorageRegistry.sol:StorageRegistry \
  --rpc-url "$RPC_URL" \
  --private-key "$ANVIL_PRIVATE_KEY" \
  --broadcast
```

Copy the `Deployed to` address from the output and set it:

```bash
export STORAGE_REGISTRY_ADDRESS='PASTE_THE_DEPLOYED_CONTRACT_ADDRESS_HERE'
```

This is a different contract from `LabRegistry`. If Anvil was restarted, deploy again: Anvil's default local chain is in-memory, so addresses and state from an earlier session may no longer exist.

### 16.5 Register the file path and digest on-chain

Submit the logical path and locally computed SHA-256 digest:

```bash
cast send "$STORAGE_REGISTRY_ADDRESS" \
  'registerFile(string,string,bytes32)' \
  'course-note-v1' \
  "$STORAGE_PATH" \
  "0x${FILE_SHA256}" \
  --rpc-url "$RPC_URL" \
  --private-key "$ANVIL_PRIVATE_KEY"
```

This `cast send` command is a state-changing blockchain transaction. It stores metadata; it does **not** upload the file because the bytes are already stored in SeaweedFS.

Read the new record and its digest:

```bash
cast call "$STORAGE_REGISTRY_ADDRESS" \
  'getFile(uint256)(string,string,bytes32,uint256,address)' \
  1 --rpc-url "$RPC_URL"

export ONCHAIN_HASH="$(cast call "$STORAGE_REGISTRY_ADDRESS" \
  'getContentHash(uint256)(bytes32)' 1 --rpc-url "$RPC_URL" | tr '[:upper:]' '[:lower:]')"
export LOCAL_HASH="0x${FILE_SHA256}"

echo "On-chain digest: $ONCHAIN_HASH"
echo "Local digest:    $LOCAL_HASH"
test "$ONCHAIN_HASH" = "$LOCAL_HASH" \
  && echo "PASS: downloaded file matches the on-chain digest"
```

If the output says `PASS`, the downloaded SeaweedFS file has the same SHA-256 digest as the one recorded on-chain. This establishes content integrity relative to the registered digest. It does not establish who originally authored the file, whether the storage endpoint is trusted, or whether the file will remain available indefinitely.

### 16.6 Optional tampering experiment

Overwrite the SeaweedFS path with modified bytes. Keep the original file so it can be restored afterwards:

```bash
cp course-note.txt course-note-original.txt
printf '\nTAMPERED COPY FOR THE LAB\n' > tampered-note.txt
curl -fS -T tampered-note.txt "${FILER_URL}${STORAGE_PATH}?replication=010"
curl -fS "${FILER_URL}${STORAGE_PATH}" -o downloaded-after-tamper.txt

TAMPERED_HASH="0x$(sha256sum downloaded-after-tamper.txt | awk '{print $1}')"
ONCHAIN_HASH="$(cast call "$STORAGE_REGISTRY_ADDRESS" \
  'getContentHash(uint256)(bytes32)' 1 --rpc-url "$RPC_URL" | tr '[:upper:]' '[:lower:]')"

echo "On-chain digest: $ONCHAIN_HASH"
echo "New file digest: $TAMPERED_HASH"
if [ "$ONCHAIN_HASH" != "$TAMPERED_HASH" ]; then
  echo "PASS: modified content does not match the registered digest"
else
  echo "ERROR: digest unexpectedly matched; inspect the test files"
fi

# Restore the originally registered content, then verify again.
curl -fS -T course-note-original.txt "${FILER_URL}${STORAGE_PATH}?replication=010"
curl -fS "${FILER_URL}${STORAGE_PATH}" -o restored-note.txt
RESTORED_HASH="0x$(sha256sum restored-note.txt | awk '{print $1}')"
test "$RESTORED_HASH" = "$ONCHAIN_HASH" \
  && echo "PASS: original content restored and verified"
```

Do not continue to the next experiment until the original file has been restored and the final digest check passes.

### 16.7 What this bridge demonstrates—and what it does not

- The storage cluster handles the file bytes; the contract stores a logical reference and a digest.
- The SHA-256 digest allows clients to detect a change in the downloaded bytes.
- The blockchain does not make SeaweedFS itself decentralized, does not copy file bytes on-chain, and does not keep SeaweedFS online.
- The contract stores a path, not a stable network endpoint. If the filer IP changes, update `FILER_URL` off-chain and transfer a refreshed `seaweedfs-lab.env` to `ds-lab`.
- In a production design, use authenticated storage, stable service discovery, access-control rules, and a deliberate strategy for backups and file retention.

**Deliverables for the bridge:** contract source, `forge build` output, `forge test -vv` output, deployed contract address, file path, local SHA-256 digest, on-chain digest, a successful matching comparison, and (if performed) evidence that tampering caused a mismatch before the original file was restored.

## 17. Experiment D — Compare file access with IPFS

Discuss these questions in groups:

1. In this lab, is the file retrieved by a human-readable path or by a content identifier?
2. What component stores the file bytes? What component tracks volume locations?
3. How is `replication=010` different from IPFS content addressing?
4. What happens if `sw-volume1` is stopped before the file is replicated?
5. What is the difference between stopping one VM and losing the physical laptop?
6. Which component would need a replicated/high-availability configuration to avoid the master being a single point of failure?

SeaweedFS and IPFS solve overlapping but different problems. This lab introduces distributed storage fundamentals but should not be presented as an implementation of IPFS semantics.

## 18. Optional extension — Put the filer on a fourth VM

For an advanced group, isolate the filer from the master. This uses a fourth vCPU and additional RAM, so only do it when the laptop has enough headroom.

Launch the VM:

```bash
multipass launch 24.04 --name sw-filer --cpus 1 --memory 1G --disk 6G
```

Find its IP:

```bash
FILER_IP="$(multipass info sw-filer | awk '/IPv4:/{print $2; exit}')"
echo "$FILER_IP"
```

Transfer and install the same release archive as in Section 6. In a new host terminal, set `ASSET` to the archive filename you previously downloaded (`linux_amd64.tar.gz` or `linux_arm64.tar.gz`) and ensure it is still in the current host directory:

```bash
ASSET="linux_amd64.tar.gz"   # change to linux_arm64.tar.gz on ARM64
multipass transfer "$ASSET" "sw-filer:/home/ubuntu/$ASSET"
multipass exec sw-filer -- bash -lc \
  "tar -xzf '/home/ubuntu/$ASSET' -C /home/ubuntu weed && \
   sudo install -m 0755 /home/ubuntu/weed /usr/local/bin/weed && \
   mkdir -p /home/ubuntu/seaweedfs-data/filer && \
   /usr/local/bin/weed version"
```

Stop the filer process running in Terminal 4 with `Ctrl+C`. Then start a filer on the new VM:

```bash
source "$HOME/seaweedfs-lab.env"
multipass exec sw-filer -- bash -lc \
  "/usr/local/bin/weed filer \
  -master=${MASTER_IP}:9333 \
  -ip=${FILER_IP} -ip.bind=0.0.0.0 \
  -port=8888 \
  -defaultStoreDir=/home/ubuntu/seaweedfs-data/filer"
```

Update the host's `FILER_URL` to use the new IP for subsequent commands:

```bash
export FILER_URL="http://${FILER_IP}:8888"
```

**Caution:** This optional variant starts a new filer metadata store on the fourth VM. The namespace created by the original filer is not automatically copied to this new filer. For a clean extension experiment, upload new test files through the new endpoint. Investigating shared or replicated filer metadata is a separate, more advanced lab.

## 19. Troubleshooting

### `curl` cannot resolve or connect to a host

- Run `multipass list` and `multipass info <vm-name>` to check that the VM is running and to obtain its current IP.
- Regenerate `~/seaweedfs-lab.env` if the addresses changed.
- Check host DNS and network access separately from guest networking. The release download requires access to GitHub; internal cluster traffic only requires connectivity between Multipass VMs.

### Volume server does not register

- Verify Terminal 1's master process is running.
- Check that the volume command has the correct `-master=${MASTER_IP}:9333` value.
- Check that each server advertises its own VM address with `-ip` and binds with `-ip.bind=0.0.0.0`.
- Confirm that the volume servers were started after the master.

### Upload fails or replication cannot be placed

- Wait until **both** volume servers have registered before uploading.
- Confirm that the two servers have distinct rack labels and share the same data-center label.
- Confirm the upload URL includes `?replication=010`.
- Check all terminal output before retrying.

### The file is unavailable after a VM failure

- Verify the original upload completed successfully.
- Verify replication was requested and both volume servers were registered at upload time.
- Verify that only one volume VM is stopped; the master and filer must remain running.
- Try uploading a new test file after both volume servers have rejoined, then repeat the test.

### SeaweedFS binary download fails

Use the official release page to download the correct Linux archive on the host or another Internet-connected computer, then transfer it to the VMs with `multipass transfer`. If name resolution fails for all external sites, fix DNS/network configuration or use an approved offline transfer method first.

## 20. Cleanup

Stop the VMs when finished:

```bash
multipass stop sw-master sw-volume1 sw-volume2
```

To remove the lab completely, including all VM data, run:

```bash
multipass delete --purge sw-master sw-volume1 sw-volume2
```

**Warning:** `multipass delete --purge` permanently deletes the lab's virtual machines and the data stored in them. Do not run it before saving required lab outputs.

If you completed the optional fourth-VM extension, also stop/delete `sw-filer`.

## 21. Deliverables and assessment

Submit a short lab report containing:

1. A diagram of the running services and VM IP addresses (do not publish public IPs or private details unnecessarily).
2. The SeaweedFS version and output showing the registered volume servers.
3. Evidence of successful upload, list, download, and file comparison.
4. The bridge contract source, compiler/test output, deployed address, and SHA-256 match between the SeaweedFS download and on-chain record.
5. If the optional tampering experiment was completed, evidence of the digest mismatch and subsequent restoration.
6. A short explanation of how `010`, `dc1`, `rack1`, and `rack2` determine the intended replica placement.
7. The results of the volume-server failure test, including whether the file stayed readable.
8. An explanation of at least two limitations of this single-physical-host simulation.
9. Answers to the comparison questions in Section 17.

### Suggested marking rubric (100 points)

| Criterion | Points |
|---|---:|
| Correct multi-VM deployment and cluster topology | 15 |
| File upload, listing, retrieval, and comparison | 15 |
| Correct explanation of replication placement | 15 |
| Failure experiment and evidence | 15 |
| Blockchain bridge and digest verification | 25 |
| Analysis, limitations, and IPFS comparison | 15 |

## References

- SeaweedFS official repository and release page: <https://github.com/seaweedfs/seaweedfs>
- SeaweedFS official REST API: <https://github.com/seaweedfs/seaweedfs/blob/master/REST_API.md>
- SeaweedFS release 4.48: <https://github.com/seaweedfs/seaweedfs/releases/tag/4.48>
- Foundry, **Installation**: https://getfoundry.sh/introduction/installation/
- Foundry, **Anvil**: https://getfoundry.sh/anvil/overview
- Solidity, **Language documentation**: https://docs.soliditylang.org/en/latest/
- Multipass: create an instance with specific CPU, RAM, and disk limits: <https://canonical.com/multipass/docs/latest/how-to-guides/manage-instances/create-an-instance/>