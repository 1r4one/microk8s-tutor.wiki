**Course:** Distributed Systems  
**Audience:** 3rd-year university students  
**Primary lab platform:** Multipass + Ubuntu Server 24.04 LTS  
**Host target:** Student laptop with up to 16 GB RAM and 4 vCPU / CPU cores  
**Lab edition:** 2026-10-02

---

## 1. Purpose

This laboratory creates a small, reusable distributed-systems environment on **one physical student laptop**. The same virtual nodes are reused in later laboratories for:

- RPC and gRPC
- distributed databases
- OpenMPI
- blockchain
- IPFS

The central design principle is to separate the **infrastructure layer** from the **application layer**.

The infrastructure layer provides:

1. Ubuntu 24.04 LTS virtual nodes.
2. A private network for VM-to-VM communication.
3. Internet access for package installation.
4. Stable node names such as `ds-node01` and `ds-node02`.
5. Optional SSH access between nodes for later MPI/distributed experiments.
6. Common command-line and Python tooling.
7. A clean recovery point using Multipass snapshots where the selected Multipass backend supports snapshots.

The application layer is installed only when a particular experiment begins. This prevents the RPC, database, MPI, blockchain, and IPFS exercises from contaminating one another.

> **Design decision:** Multipass is the **primary student platform** for this course. VirtualBox may be used as an alternative by students or instructors who specifically need a traditional desktop VM manager, but the canonical commands and topology in this wiki use Multipass.

---

## 2. Why Multipass for this course?

For a laptop-limited laboratory, the main problem is not whether a hypervisor can technically run four Ubuntu VMs. The problem is keeping the environment simple enough and light enough that students can actually complete the distributed-systems work.

Multipass is a good fit because it creates and manages Ubuntu instances from a command line and allows CPU, RAM, disk, cloud-init, networking, and snapshots to be managed as part of the same workflow. Canonical documents the default instance as a small Ubuntu instance and provides explicit `--cpus`, `--memory`, and `--disk` controls. ([Multipass documentation](https://canonical.com/multipass/docs/latest/how-to-guides/manage-instances/create-an-instance/))

Multipass also provides a private virtual network for its instances. Instances can communicate with one another and with the host through that private network, while outbound Internet access is available by default. The private IP address is normally assigned by DHCP, so this tutorial deliberately uses **hostnames as the logical identity** and treats IP addresses as implementation details. ([Multipass reference architecture](https://canonical.com/multipass/docs/latest/explanation/reference-architecture/))

This is preferable to making students manually install four operating systems, configure four virtual network adapters, and maintain a fixed IP plan before they have written their first RPC program.

---

## 3. Laptop resource model

The course is designed around the **minimum common student machine** rather than a powerful workstation.

### 3.1 Baseline machine

| Resource | Course baseline | Recommended |
|---|---:|---:|
| RAM | 16 GB | 16 GB or more |
| CPU | 4 logical/physical cores | 6+ cores |
| Free disk | 40 GB | 60 GB+ |
| Virtualization | Hardware virtualization enabled | Hardware virtualization enabled |
| Host OS | Windows 10/11, macOS, or Linux | Same |

Current Multipass documentation supports Windows, macOS, and Linux; current platform documentation lists Windows 10/11, macOS 14 Sonoma or later, and Linux, with platform-specific virtualization backends. ([Install Multipass](https://canonical.com/multipass/docs/latest/how-to-guides/install-multipass/), [Platform](https://canonical.com/multipass/docs/latest/explanation/platform/))

### 3.2 CPU budget

Do **not** configure every node with 2 vCPU on a 4-core laptop.

The standard course profile is:

```text
1 vCPU per active node
1 GB RAM per active node
8 GB virtual disk per node
```

Therefore:

```text
2 active nodes  -> about 2 vCPU + 2 GB RAM
3 active nodes  -> about 3 vCPU + 3 GB RAM
4 active nodes  -> about 4 vCPU + 4 GB RAM
```

The four-node configuration is a **laboratory topology**, not the requirement that four nodes must always be running.

### 3.3 Important teaching rule

> **Start only the number of nodes required by the experiment.**

Examples:

| Experiment | Active nodes |
|---|---:|
| Infrastructure verification | 2, then 4 | 
| XML-RPC | 2 |
| gRPC | 2 |
| Distributed database | 3 |
| OpenMPI | 3–4 |
| Blockchain | 3 |
| IPFS | 3 |
| Integrated final exercise | 4 |

This keeps CPU contention manageable while still allowing students to work with a four-node distributed topology.

---

## 4. Target architecture

### 4.1 Logical topology

```text
                         Student Laptop
                    +----------------------+
                    | Host operating system |
                    | Browser / IDE / etc. |
                    +----------+-----------+
                               |
                           Multipass
                               |
                +--------------+--------------+
                |      private VM network      |
                |      DHCP-managed IPs         |
                +--------------+--------------+
                       |      |      |      |
                    +--+--+ +--+--+ +--+--+ +--+--+
                    |node01| |node02| |node03| |node04|
                    |1 CPU | |1 CPU | |1 CPU | |1 CPU |
                    |1 GB  | |1 GB  | |1 GB  | |1 GB  |
                    +------+ +------+ +------+ +------+
```

The logical names remain fixed:

```text
ds-node01
ds-node02
ds-node03
ds-node04
```

The IP addresses may change after instances are restarted. The setup procedure therefore regenerates `/etc/hosts` from the current Multipass-assigned addresses.

### 4.2 Node roles

The nodes do not have permanent application roles.

```text
ds-node01  control / client / MPI launcher
nds-node02  server / worker / database member
nds-node03  worker / database member / peer
ds-node04  worker / peer / optional fourth node
```

A later laboratory may redefine these roles.

---

## 5. Software baseline

Use **Ubuntu 24.04 LTS (Noble)** for every student node. Ubuntu 24.04.5 LTS was released in September 2026 and is the current 24.04 point release for this lab edition. ([Ubuntu release announcement](https://lists.ubuntu.com/archives/ubuntu-announce/2026-September/000327.html), [Ubuntu release page](https://releases.ubuntu.com/releases/24.04/))

Use the Multipass image alias `24.04` rather than hard-coding a point-release image name:

```bash
multipass launch 24.04 ...
```

This keeps the tutorial on the 24.04 LTS family while allowing Multipass to obtain the current image metadata. Canonical's documentation shows `multipass launch 24.04` for the Ubuntu 24.04 image. ([Create an instance](https://canonical.com/multipass/docs/latest/how-to-guides/manage-instances/create-an-instance/))

### Application software used in this first laboratory

| Software | Purpose |
|---|---|
| Python 3 | RPC examples |
| `xmlrpc.client` / `xmlrpc.server` | Classical XML-RPC exercise |
| gRPC Python | RPC framework |
| Protocol Buffers | gRPC service contract |
| `grpcio-tools` | Generate Python gRPC bindings |
| OpenSSH | Optional inter-node remote execution / future MPI work |
| `curl` | Simple network verification |
| `tcpdump` | Observe RPC traffic |
| `netcat-openbsd` | Port/connectivity diagnostics |

The gRPC Python quick start documents installation of `grpcio` and `grpcio-tools`. This tutorial uses version **1.84.0** for reproducibility with this lab edition. PyPI currently lists 1.84.0, released on September 14, 2026. ([gRPC Python quick start](https://grpc.io/docs/languages/python/quickstart/), [grpcio-tools on PyPI](https://pypi.org/project/grpcio-tools/))

---

# Part A — Initial Infrastructure

## 6. Install Multipass on the host laptop

Install Multipass using the official instructions for your host operating system:

<https://canonical.com/multipass/docs/latest/how-to-guides/install-multipass/>

### Linux

Canonical distributes Multipass for Linux as a snap package. Ubuntu includes `snapd` by default. Follow the current installation instructions for your Linux distribution. ([Install Multipass](https://canonical.com/multipass/docs/latest/how-to-guides/install-multipass/))

### macOS

Current Multipass documentation supports Intel and Apple Silicon Macs running macOS 14 Sonoma or later. The default backend on current macOS installations is QEMU. ([Install Multipass](https://canonical.com/multipass/docs/latest/how-to-guides/install-multipass/), [Driver](https://canonical.com/multipass/docs/latest/explanation/driver/))

### Windows

Current Multipass documentation supports Windows 10/11. Virtual Machine Platform is required for the supported Windows configuration. ([Install Multipass](https://canonical.com/multipass/docs/latest/how-to-guides/install-multipass/))

> **Instructor recommendation:** Have students install Multipass before the first lab session. Do not spend class time diagnosing host virtualization settings unless the course explicitly includes that topic.

---

## 7. Verify Multipass

Open a terminal or PowerShell window on the host.

Run:

```bash
multipass version
multipass find
```

You should see an available Ubuntu 24.04 image, commonly shown with the alias `24.04` or `noble`.

You can also inspect the default configuration with:

```bash
multipass get local.driver
```

The exact driver depends on the host platform. Current Multipass documentation lists QEMU as the default driver on Linux and macOS, and the Hyper-V API driver as the default on Windows. ([Driver](https://canonical.com/multipass/docs/latest/explanation/driver/))

---

## 8. Create the laboratory directory on the host

Create a directory on the host for the lab scripts:

```bash
mkdir -p ds-lab-multipass
cd ds-lab-multipass
```

On Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force ds-lab-multipass
Set-Location ds-lab-multipass
```

All host-side helper scripts in this tutorial can be stored here.

---

## 9. Create the first two nodes

Start with **two nodes**, because that is the normal profile for RPC and gRPC.

On Linux/macOS:

```bash
multipass launch 24.04 \
  --name ds-node01 \
  --cpus 1 \
  --memory 1G \
  --disk 8G

multipass launch 24.04 \
  --name ds-node02 \
  --cpus 1 \
  --memory 1G \
  --disk 8G
```

On PowerShell, the same commands can be entered as individual commands:

```powershell
multipass launch 24.04 --name ds-node01 --cpus 1 --memory 1G --disk 8G
multipass launch 24.04 --name ds-node02 --cpus 1 --memory 1G --disk 8G
```

Multipass supports these CPU, memory, disk, and name options directly on `launch`. ([Create an instance](https://canonical.com/multipass/docs/latest/how-to-guides/manage-instances/create-an-instance/))

Check the result:

```bash
multipass list
multipass info ds-node01
multipass info ds-node02
```

Record the IPv4 address shown for each node.

---

## 10. Create nodes 03 and 04 only when needed

When an exercise requires the full four-node topology, create:

```bash
multipass launch 24.04 \
  --name ds-node03 \
  --cpus 1 \
  --memory 1G \
  --disk 8G

multipass launch 24.04 \
  --nameds-node04 \
  --cpus 1 \
  --memory 1G \
  --disk 8G
```

For an ordinary RPC lesson, **do not create or start all four nodes just because the topology contains four possible nodes**.

Check:

```bash
multipass list
```

To stop unused nodes:

```bash
multipass stop ds-node03 ds-node04
```

To start them later:

```bash
multipass start ds-node03 ds-node04
```

Multipass supports starting and stopping named instances and can start multiple instances together. ([Start](https://canonical.com/multipass/docs/latest/reference/command-line-interface/start/))

---

## 11. Update the Ubuntu nodes

Run the update on every active node.

For node01:

```bash
multipass exec ds-node01 -- bash -c \
  'sudo apt update && sudo DEBIAN_FRONTEND=noninteractive apt upgrade -y'
```

For node02:

```bash
multipass exec ds-node02 -- bash -c \
  'sudo apt update && sudo DEBIAN_FRONTEND=noninteractive apt upgrade -y'
```

For nodes 03 and 04, repeat when they are created.

> **Note:** The exact number of packages upgraded will vary with the image timestamp.

---

## 12. Install the common lab tools

Install the shared tools on each node:

```bash
sudo apt install -y \
  openssh-server \
  python3 \
  python3-venv \
  python3-pip \
  curl \
  wget \
  git \
  net-tools \
  iproute2 \
  dnsutils \
  netcat-openbsd \
  tcpdump \
  traceroute \
  jq
```

Because this command is run inside each instance, one practical approach is:

```bash
for node in ds-node01 ds-node02; do
  multipass exec "$node" -- bash -c '
    sudo apt update &&
    sudo DEBIAN_FRONTEND=noninteractive apt install -y \
      openssh-server python3 python3-venv python3-pip \
      curl wget git net-tools iproute2 dnsutils \
      netcat-openbsd tcpdump traceroute jq
  '
done
```
If the above command failed, can also consider to install the application by each node
```bash
  multipass exec ds-node01 -- bash -c '
    sudo apt update &&
    sudo DEBIAN_FRONTEND=noninteractive apt install -y \
      openssh-server python3 python3-venv python3-pip \
      curl wget git net-tools iproute2 dnsutils \
      netcat-openbsd tcpdump traceroute jq'
```

For PowerShell, install the same packages using one `multipass exec` command per node.

---

## 13. Verify the node operating system

Run:

```bash
multipass exec ds-node01 -- bash -c 'hostname; hostnamectl; python3 --version'
multipass exec ds-node02 -- bash -c 'hostname; hostnamectl; python3 --version'
```

The node names should be:

```text
ds-node01
 Static hostname: ds-node01
       Icon name: computer-vm
         Chassis: vm 🖴
      Machine ID: 7b13ab56d89431c0a62ca7d547b2781d
         Boot ID: 43c2b53df0824993b8f530615071f0f0
  Virtualization: kvm
Operating System: Ubuntu 24.04.5 LTS               
          Kernel: Linux 6.8.0-142-generic
    Architecture: x86-64
 Hardware Vendor: QEMU
  Hardware Model: Standard PC _i440FX + PIIX, 1996_
Firmware Version: 0.0.0
   Firmware Date: Fri 2015-02-06
    Firmware Age: 11y 8month 1w 1d                 
Python 3.12.3
```

The OS should report Ubuntu 24.04 LTS.

---

## 14. Inspect the Multipass private network

Run on the host:

```bash
multipass networks
```

Then inspect the nodes:

```bash
multipass info ds-node01
multipass info ds-node02
```

Inside node01:

```bash
multipass exec ds-node01 ip -br addr
multipass exec ds-node02 ip -br addr

multipass exec ds-node01 ip route
multipass exec ds-node02 ip route

```


Multipass provides a private network in which instances receive private IP addresses via DHCP and can communicate with other instances and the host. This is the network used for the distributed application traffic in this tutorial. ([Reference architecture](https://canonical.com/multipass/docs/latest/explanation/reference-architecture/))

> **Do not assume a fixed subnet such as `192.168.56.0/24`.** That assumption belongs to the earlier VirtualBox design. The Multipass network is deliberately treated as an implementation detail.

It will look like this:
```bash
@srv-test:~/ds-lab-multipass$ multipass exec ds-node01 -- ip -br addr
lo               UNKNOWN        127.0.0.1/8 ::1/128 
ens3             UP             10.242.67.83/24 metric 100 fe80::5054:ff:fe94:1460/64

@srv-test:~/ds-lab-multipass$ multipass exec ds-node01 -- ip route 
default via 10.242.67.1 dev ens3 proto dhcp src 10.242.67.83 metric 100 
10.242.67.0/24 dev ens3 proto kernel scope link src 10.242.67.83 metric 100 
10.242.67.1 dev ens3 proto dhcp scope link src 10.242.67.83 metric 100 
```
---

## 15. Build a current hostname map

Because Multipass may assign different private IP addresses after a restart, use the node **name** as the stable identity and rebuild `/etc/hosts` from the current IP addresses.

### 15.1 Get the addresses

Run:

```bash
multipass info --all
```

or, when supported by the installed Multipass version:

```bash
multipass info ds-node01 ds-node02

Name:           ds-node01
State:          Running
Snapshots:      0
IPv4:           10.242.67.83
Release:        Ubuntu 24.04.5 LTS
Image hash:     6a81c37564db (Ubuntu 24.04 LTS)
CPU(s):         1
Load:           0.00 0.01 0.00
Disk usage:     2.5GiB out of 7.7GiB
Memory usage:   334.4MiB out of 955.9MiB
Mounts:         --
```

Record the IPv4 values.

An example might look like:

```text
ds-node01 -> 10.x.x.x
ds-node02 -> 10.x.x.y
```

The exact addresses are expected to differ between laptops and over time.

### 15.2 Test connectivity by IP first

From node01, insert the node02 address you observed:

```bash
multipass exec ds-node01 -- ping -c 3 <NODE02_IP>
```

For example:

```bash
multipass exec ds-node01 -- ping -c 3 10.242.67.84
PING 10.242.67.84 (10.242.67.84) 56(84) bytes of data.
64 bytes from 10.242.67.84: icmp_seq=1 ttl=64 time=0.835 ms
64 bytes from 10.242.67.84: icmp_seq=2 ttl=64 time=1.23 ms
64 bytes from 10.242.67.84: icmp_seq=3 ttl=64 time=1.25 ms

--- 10.242.67.84 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2044ms
rtt min/avg/max/mdev = 0.835/1.104/1.251/0.190 ms
``

A successful response confirms basic IP connectivity.

### 15.3 Write `/etc/hosts` manually (diagnostic method)

The following pattern can be used for troubleshooting. Replace the placeholder addresses with the **current** addresses shown by `multipass info`. For normal course use, prefer the automated `refresh-hosts.sh` script in Section 16:

```bash
NODE01_IP="<NODE01_IP>"
NODE02_IP="<NODE02_IP>"

multipass exec ds-node01 -- bash -c "
  printf '%s\\n' \
    '$NODE01_IP ds-node01' \
    '$NODE02_IP ds-node02' \
    | sudo tee -a /etc/hosts >/dev/null
"

multipass exec ds-node02 -- bash -c "
  printf '%s\\n' \
    '$NODE01_IP ds-node01' \
    '$NODE02_IP ds-node02' \
    | sudo tee -a /etc/hosts >/dev/null
"
```

For the four-node configuration, add node03 and node04 to the same map.

> **Important:** Do not repeatedly append duplicate entries. For a polished course version, use the automated `refresh-hosts` script in the next section, which replaces a marked block rather than appending new lines.

---

## 16. Create a reusable `refresh-hosts` script

Create `refresh-hosts.sh` on the host:

```bash
#!/usr/bin/env bash
set -euo pipefail

NODES=(ds-node01 ds-node02 ds-node03 ds-node04)

get_ip() {
  multipass info "$1" | awk '/IPv4:/ {print $2; exit}'
}

HOSTS_BLOCK=""
for node in "${NODES[@]}"; do
  if multipass info "$node" >/dev/null 2>&1; then
    ip="$(get_ip "$node")"
    HOSTS_BLOCK+="${ip} ${node}\n"
  fi
done

for node in "${NODES[@]}"; do
  if multipass info "$node" >/dev/null 2>&1; then
    payload=$(printf '%b' "$HOSTS_BLOCK")
    multipass exec "$node" -- bash -s <<EOF
set -e
sudo sed -i '/# BEGIN DS-LAB HOSTS/,/# END DS-LAB HOSTS/d' /etc/hosts
printf '%s\n' '# BEGIN DS-LAB HOSTS' | sudo tee -a /etc/hosts >/dev/null
printf '%s' "$payload" | sudo tee -a /etc/hosts >/dev/null
printf '%s\n' '# END DS-LAB HOSTS' | sudo tee -a /etc/hosts >/dev/null
EOF
  fi
done

echo 'Updated DS-LAB /etc/hosts entries.'
```

Make it executable:

```bash
chmod +x refresh-hosts.sh
```

Run:

```bash
./refresh-hosts.sh
```

### Windows PowerShell equivalent

On Windows, use this PowerShell version. It avoids requiring Python on the host.

```powershell
$nodes = @("ds-node01", "ds-node02", "ds-node03", "ds-node04")
$lines = @()

foreach ($node in $nodes) {
    $info = multipass info $node 2>$null | Out-String
    if ($LASTEXITCODE -eq 0 -and $info -match 'IPv4:\s*([^\r\n]+)') {
        $ip = $matches[1].Trim()
        $lines += "$ip $node"
    }
}

$payload = $lines -join "`n"

foreach ($node in $nodes) {
    $exists = multipass info $node 2>$null | Out-String
    if ($LASTEXITCODE -eq 0) {
        $remote = @"
set -e
sudo sed -i '/# BEGIN DS-LAB HOSTS/,/# END DS-LAB HOSTS/d' /etc/hosts
printf '%s\n' '# BEGIN DS-LAB HOSTS' | sudo tee -a /etc/hosts >/dev/null
printf '%s\n' '$payload' | sudo tee -a /etc/hosts >/dev/null
printf '%s\n' '# END DS-LAB HOSTS' | sudo tee -a /etc/hosts >/dev/null
"@
        $remote | multipass exec $node -- bash -s
    }
}

Write-Host 'Updated DS-LAB /etc/hosts entries.'
```

Then verify from node01:

```bash
multipass exec ds-node01 -- getent hosts ds-node02
```

And:

```bash
multipass exec ds-node01 -- ping -c 3 ds-node02
```

### Why this approach?

The **hostname** is the laboratory abstraction:

```text
ds-node02
```

The IP address is an implementation detail:

```text
10.x.x.y
```

This is more robust for a course because students learn to separate **service identity** from **current addressing**. It also allows the same tutorial to work across different host operating systems and different Multipass network assignments.

> The current Multipass documentation also provides a procedure for creating additional interfaces and a separate internal network with static IPs, but that requires host-side bridge configuration. For this student lab, dynamic private networking plus generated hostname mapping is intentionally simpler. ([Custom networking](https://canonical.com/multipass/docs/latest/how-to-guides/manage-instances/set-up-custom-networking/), [Static IPs](https://canonical.com/multipass/docs/latest/how-to-guides/manage-instances/configure-static-ips/))

---

## 17. Configure SSH between nodes

SSH is not required for XML-RPC or gRPC, but it is valuable for later labs such as OpenMPI, distributed process launch, and multi-node administration.

First verify that the SSH service exists on node02:

```bash
multipass exec ds-node02 -- sudo systemctl enable --now ssh
```

From node01, generate an SSH key if one does not already exist:

```bash
multipass exec ds-node01 -- bash -c \
  'mkdir -p ~/.ssh && chmod 700 ~/.ssh && \
   test -f ~/.ssh/id_ed25519 || ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519'
```

Get the public key:

```bash
multipass exec ds-node01 -- cat /home/ubuntu/.ssh/id_ed25519.pub
```

For a classroom installation, the simplest approach is to copy the key to node02 using `ssh-copy-id`. You may also use `multipass transfer` or a controlled cloud-init key distribution method.

First check the name resolution from node01:

```bash
multipass exec ds-node01 -- getent hosts ds-node02
```

Then, from a shell inside node01:

```bash
multipass shell ds-node01
```

Run:

```bash
ssh-copy-id ubuntu@ds-node02
```

Accept the host key when prompted and enter the Ubuntu user's password if requested.

Then test:

```bash
ssh ubuntu@ds-node02 hostname
```

Expected result:

```text
ds-node02
```

Repeat for nodes 03 and 04 when they exist.

> **Pedagogical note:** SSH is a management mechanism, not the RPC mechanism being studied in this lab. Later experiments can explicitly compare SSH-based process launch with application-level RPC.

---

## 18. Verify the infrastructure from inside the nodes

For node01:

```bash
multipass shell ds-node01
```

Then:

```bash
hostname
getent hosts ds-node02
ping -c 3 ds-node02
curl -I https://example.com
python3 --version
ss -lnt
```

Exit with:

```bash
exit
```

Repeat the basic connectivity tests from node02.

The infrastructure is considered ready when:

```text
node01 resolves node02
node01 can reach node02
node02 can reach the Internet
Python is available
SSH is available
```

---

## 19. Create the common lab directory inside each node

Create:

```bash
mkdir -p ~/ds-lab/src
mkdir -p ~/ds-lab/data
mkdir -p ~/ds-lab/results
```

From the host, this can be automated:

```bash
for node in ds-node01 ds-node02; do
  multipass exec "$node" -- bash -c \
    'mkdir -p ~/ds-lab/src ~/ds-lab/data ~/ds-lab/results'
done
```

For four nodes, include `ds-node03 ds-node04`.

The convention used throughout the course is:

```text
~/ds-lab/src      source code
~/ds-lab/data     experiment input
~/ds-lab/results  measured output
```

---

## 20. Create the infrastructure recovery point

Multipass snapshots capture the state of an individual instance and can later restore that instance. Current Multipass documentation states that snapshots must be taken while the instance is stopped. Snapshot support has backend-specific limitations; verify the selected backend on the host before making snapshots part of the student workflow. ([Snapshot](https://canonical.com/multipass/docs/latest/reference/command-line-interface/snapshot/), [Driver](https://canonical.com/multipass/docs/latest/explanation/driver/))

Stop the active nodes:

```bash
multipass stop ds-node01 ds-node02
```

Take the infrastructure snapshot on each node:

```bash
multipass snapshot ds-node01 --name INFRA-READY
multipass snapshot ds-node02 --name INFRA-READY
```

If nodes 03 and 04 exist:

```bash
multipass stop ds-node03 ds-node04
multipass snapshot ds-node03 --name INFRA-READY
multipass snapshot ds-node04 --name INFRA-READY
```

Check:

```bash
multipass list --snapshots
```

A snapshot is an instance-level recovery mechanism, not a single atomic four-node cluster snapshot. Therefore the course should treat `INFRA-READY` as a **synchronized naming convention** for the four individual snapshots rather than pretending that Multipass provides a transactional cluster snapshot. ([Snapshot explanation](https://canonical.com/multipass/docs/latest/explanation/snapshot/))

---

## 21. Start the normal RPC profile

For the RPC and gRPC sections, start only node01 and node02:

```bash
multipass start ds-node01 ds-node02
```

Refresh the hostname map:

```bash
./refresh-hosts.sh
```

Verify:

```bash
multipass exec ds-node01 -- getent hosts ds-node02
multipass exec ds-node01 -- ping -c 3 ds-node02
```

The expected logical arrangement is:

```text
               private Multipass network
                         |
             +-----------+-----------+
             |                       |
        ds-node01               ds-node02
          client                   server
             |                       |
             +------ RPC/gRPC ------+
```

---

## 22. Infrastructure checkpoint

Before starting the application layer, students should be able to demonstrate all of the following:

```text
[ ] Multipass installed
[ ] Ubuntu 24.04 node01 created
[ ] Ubuntu 24.04 node02 created
[ ] Optional node03/node04 created when required
[ ] CPU/RAM remain within the laptop budget
[ ] Node-to-node IP connectivity works
[ ] Hostnames resolve through /etc/hosts
[ ] SSH works from node01 to node02
[ ] Python works
[ ] Common diagnostic tools are installed
[ ] INFRA-READY snapshots exist where supported
[ ] Unused nodes are stopped
```

At this point, the underlying infrastructure is complete.

**Do not install database, MPI, blockchain, or IPFS software yet.** Each later laboratory should add only its application-specific dependencies.

---

# Part B — RPC Laboratory

## 23. RPC concepts used in this lab

RPC is a programming abstraction in which a client invokes an operation implemented by a remote process.

The basic flow is:

```text
Client process
    |
    | request: method + parameters
    v
Network
    |
    v
Server process
    |
    | execute method
    v
Network
    |
    v
Client receives result
```

In this first exercise, the concrete RPC mechanism is **XML-RPC**. Python provides `xmlrpc.client` and `xmlrpc.server` in its standard library.

XML-RPC represents calls as XML transferred over HTTP(S). This makes it useful for teaching the basic mechanics of remote invocation, serialization, transport, and return values before introducing the code generation model used by gRPC.

---

## 24. RPC exercise topology

Use:

```text
RPC server:  ds-node02
RPC client:  ds-node01
TCP port:    8000
Endpoint:    http://ds-node02:8000/
```

The other nodes are not required for the first exercise.

---

## 25. Create the XML-RPC server

Log in to `ds-node02`.

Create a source directory:

```bash
mkdir -p ~/ds-lab/src/xmlrpc-lab
cd ~/ds-lab/src/xmlrpc-lab
```

Create the server:

```bash
nano server.py
```

Paste:

```python
from xmlrpc.server import SimpleXMLRPCServer

HOST = "0.0.0.0"
PORT = 8000


def add(a, b):
    return a + b


def multiply(a, b):
    return a * b


def get_server_info():
    return {
        "server": "ds-node02",
        "service": "xmlrpc-demo",
        "port": PORT,
    }


server = SimpleXMLRPCServer(
    (HOST, PORT),
    allow_none=True,
    logRequests=True,
)

server.register_function(add, "add")
server.register_function(multiply, "multiply")
server.register_function(get_server_info, "get_server_info")

print(f"XML-RPC server listening on {HOST}:{PORT}")
server.serve_forever()
```

Start the server:

```bash
python3 server.py
```

Leave this terminal running.

---

## 26. Inspect the RPC server socket

Open a second terminal on `ds-node02`.

Run:

```bash
ss -lntp | grep ':8000'
```

You should see a listening socket similar to:

```text
LISTEN ... 0.0.0.0:8000 ... python3
```

The server process has now moved from ordinary Python execution to a network service.

---

## 27. Create the XML-RPC client

Log in to `ds-node01`.

Create the client directory:

```bash
mkdir -p ~/ds-lab/src/xmlrpc-lab
cd ~/ds-lab/src/xmlrpc-lab
```

Create:

```bash
nano client.py
```

Paste:

```python
from xmlrpc.client import ServerProxy

SERVER = "http://ds-node02:8000/"


def main():
    with ServerProxy(SERVER, allow_none=True) as proxy:
        print("3 + 5 =", proxy.add(3, 5))
        print("6 * 7 =", proxy.multiply(6, 7))
        print("server info =", proxy.get_server_info())


if __name__ == "__main__":
    main()
```

Run:

```bash
python3 client.py
```

Expected output is similar to:

```text
3 + 5 = 8
6 * 7 = 42
server info = {'server': 'ds-node02', 'service': 'xmlrpc-demo', 'port': 8000}
```

The exact dictionary formatting can vary.

---

## 28. Explain what happened

The client appears to call ordinary Python methods:

```python
proxy.add(3, 5)
```

But `proxy` is not the server object. It is a client-side proxy that converts the method invocation into a remote request.

Conceptually:

```text
proxy.add(3, 5)
      |
      v
serialize method + parameters
      |
      v
HTTP request to ds-node02:8000
      |
      v
XML-RPC server decodes request
      |
      v
add(3, 5)
      |
      v
serialize result
      |
      v
HTTP response
      |
      v
Python client receives 8
```

This is one of the central abstractions in distributed systems: the program makes a remote interaction look similar to a local procedure call even though network communication and serialization are occurring underneath.

---

## 29. Observe the network traffic

On `ds-node02`, while the client is running, execute:

```bash
sudo tcpdump -i any -nn -A tcp port 8000
```

Run the client again from node01.

Stop `tcpdump` with `Ctrl+C`.

Students should identify evidence of:

- source and destination IP addresses;
- TCP port 8000;
- an HTTP request;
- serialized RPC content;
- an HTTP response.

Do not treat `tcpdump` output as a substitute for understanding the RPC API. The exercise is intended to connect three layers:

```text
Application call
      -> RPC serialization
      -> TCP/IP communication
```

---

## 30. RPC failure experiment

### Experiment A — stop the server

Stop `server.py` with `Ctrl+C`.

From node01 run:

```bash
python3 client.py
```

Record the error.

### Experiment B — wrong port

Edit the client temporarily:

```python
SERVER = "http://ds-node02:8001/"
```

Run again.

### Experiment C — restore the correct port

Change it back to:

```python
SERVER = "http://ds-node02:8000/"
```

Restart the server.

### Questions

1. What happens when the server process disappears?
2. Why is an RPC failure not the same as a Python function returning an exception locally?
3. Which layer detects the failure first: application code, RPC library, TCP connection, or a timeout?
4. What additional information would a production RPC system need in order to distinguish a slow server from a crashed server?

---

# Part C — gRPC Laboratory

## 31. Why introduce gRPC after XML-RPC?

The XML-RPC exercise demonstrates the core remote-call abstraction.

The gRPC exercise adds a different development model:

1. define a service contract in a `.proto` file;
2. define structured request and response messages;
3. generate client/server code;
4. implement the server method;
5. invoke the generated client stub.

The gRPC documentation describes services in terms of methods, request types, and response types, with Protocol Buffers used by default for the interface definition and message format. gRPC supports unary RPCs as well as server streaming, client streaming, and bidirectional streaming.

For this first lab we use **unary RPC only**: one request produces one response.

---

## 32. gRPC software environment

The official gRPC Python quick start installs the runtime with `grpcio` and the code-generation tools with `grpcio-tools`.

For this laboratory edition, create the following isolated environment on the nodes that will run gRPC code:

```text
grpcio       1.84.0
grpcio-tools 1.84.0
```

The current PyPI release at the time of writing is 1.84.0, and the package provides CPython 3.12 wheels for Linux x86-64.

---

## 33. Create the Python virtual environment

On **ds-node01** and **ds-node02**:

```bash
mkdir -p ~/ds-lab/src/grpc-lab
cd ~/ds-lab/src/grpc-lab
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

Install the laboratory versions:

```bash
python -m pip install \
  grpcio==1.84.0 \
  grpcio-tools==1.84.0
```

Verify:

```bash
python -c "import grpc; print('grpcio', grpc.__version__)"
```

Expected result:

```text
grpcio 1.84.0
```

Whenever a new shell is opened for this exercise, reactivate the environment:

```bash
source ~/ds-lab/src/grpc-lab/.venv/bin/activate
```

---

## 34. Define the gRPC service

On `ds-node01`, create:

```bash
cd ~/ds-lab/src/grpc-lab
nano calculator.proto
```

Use:

```proto
syntax = "proto3";

package calculator;

message AddRequest {
  double a = 1;
  double b = 2;
}

message AddReply {
  double result = 1;
  string server = 2;
}

service Calculator {
  rpc Add(AddRequest) returns (AddReply);
}
```

This `.proto` file is the service contract.

### Important idea

The numbers after the fields are **field numbers**, not array indexes or priorities:

```proto
double a = 1;
double b = 2;
```

Once a protocol is shared by deployed clients and servers, changing or reusing field numbers carelessly can break compatibility. Treat the `.proto` file as a versioned API contract.

---

## 35. Generate Python code

Run on node01:

```bash
python -m grpc_tools.protoc \
  -I. \
  --python_out=. \
  --grpc_python_out=. \
  calculator.proto
```

List the generated files:

```bash
ls -l
```

You should now have approximately:

```text
calculator.proto
calculator_pb2.py
calculator_pb2_grpc.py
```

The generated files contain the Python representations of the message classes and the gRPC service stub/servicer classes.

Do not manually edit generated files.

---

## 36. Copy the gRPC service definition to node02

The server needs the same `.proto` definition and generated Python files.

A simple teaching-lab method is:

```bash
scp calculator.proto calculator_pb2.py calculator_pb2_grpc.py \
  ds-node02:~/ds-lab/src/grpc-lab/
```

On node02 verify:

```bash
ls -l ~/ds-lab/src/grpc-lab
```

For a larger software project, students should use Git rather than copying generated files manually. The direct `scp` step is intentionally visible for this first experiment because it makes the file dependencies obvious.

---

## 37. Implement the gRPC server

On `ds-node02`:

```bash
cd ~/ds-lab/src/grpc-lab
source .venv/bin/activate
nano server.py
```

Paste:

```python
from concurrent import futures

import grpc

import calculator_pb2
import calculator_pb2_grpc


PORT = 50051


class CalculatorService(calculator_pb2_grpc.CalculatorServicer):
    def Add(self, request, context):
        return calculator_pb2.AddReply(
            result=request.a + request.b,
            server="ds-node02",
        )


def serve():
    server = grpc.server(futures.ThreadPoolExecutor(max_workers=4))
    calculator_pb2_grpc.add_CalculatorServicer_to_server(
        CalculatorService(),
        server,
    )
    server.add_insecure_port(f"[::]:{PORT}")
    server.start()
    print(f"gRPC server listening on {PORT}")
    server.wait_for_termination()


if __name__ == "__main__":
    serve()
```

Run:

```bash
python server.py
```

Leave the server running.

Open another terminal and verify the socket:

```bash
ss -lntp | grep ':50051'
```

---

## 38. Implement the gRPC client

On `ds-node01`:

```bash
cd ~/ds-lab/src/grpc-lab
source .venv/bin/activate
nano client.py
```

Paste:

```python
import grpc

import calculator_pb2
import calculator_pb2_grpc


SERVER = "ds-node02:50051"


def main():
    with grpc.insecure_channel(SERVER) as channel:
        stub = calculator_pb2_grpc.CalculatorStub(channel)
        response = stub.Add(
            calculator_pb2.AddRequest(a=3, b=5),
            timeout=2.0,
        )

    print("result =", response.result)
    print("server =", response.server)


if __name__ == "__main__":
    main()
```

Run:

```bash
python client.py
```

Expected output:

```text
result = 8.0
server = ds-node02
```

---

## 39. Trace the gRPC call path

Students should be able to explain the call at several levels.

### Application level

```python
stub.Add(request)
```

### Service contract

```proto
rpc Add(AddRequest) returns (AddReply);
```

### Generated client API

`calculator_pb2_grpc.py` provides the client-side stub class.

### Serialization layer

`calculator_pb2.py` provides the generated Protocol Buffer message classes.

### Network endpoint

```text
ds-node02:50051
```

### Transport/application protocol

The gRPC framework uses HTTP/2-based transport and Protocol Buffers by default.

The essential lesson is that the student writes the service contract once and uses generated bindings instead of manually defining the wire format for every method.

---

## 40. gRPC failure and timeout experiment

The client already uses:

```python
timeout=2.0
```

Stop the server on node02:

```text
Ctrl+C
```

Run the client:

```bash
python client.py
```

Observe the exception.

Now change the endpoint temporarily:

```python
SERVER = "ds-node02:50052"
```

Run again.

Restore:

```python
SERVER = "ds-node02:50051"
```

Restart the server.

### Questions

1. Why is a timeout important in a distributed system?
2. What is different about a network failure compared with an arithmetic error?
3. What should a client application do when an RPC exceeds its deadline?
4. Why does a distributed call require explicit failure handling even though the API looks like an ordinary method call?

---

# Part D — Compare XML-RPC and gRPC

## 41. Conceptual comparison

| Characteristic | XML-RPC exercise | gRPC exercise |
|---|---|---|
| Service definition | Python methods registered with server | `.proto` service definition |
| Request representation | XML-RPC data | Protocol Buffers message by default |
| Client API | `ServerProxy` | generated gRPC stub |
| Server API | registered Python functions | generated servicer interface |
| Port in this lab | 8000 | 50051 |
| Streaming | not used here | supported by gRPC; not used yet |
| Code generation | no | yes |
| Deadline/timeout example | not emphasized | explicit client timeout |
| Main teaching point | mechanics of remote invocation | contract-first RPC and generated bindings |

Do not interpret this table as saying that one mechanism is universally better. The laboratory is designed to expose students to two different RPC design approaches.

---

## 42. Controlled latency experiment

The goal is not to publish a benchmark for the Internet. The goal is to teach students how to **design a controlled measurement**.

Use the same logical operation for both implementations:

```text
add(3, 5)
```

Use one persistent XML-RPC client connection and one persistent gRPC channel.

Measure:

1. warm-up calls;
2. 1,000 sequential operations;
3. total elapsed time;
4. mean time per operation.

### Example measurement method

Use Python's `time.perf_counter()`:

```python
from time import perf_counter

start = perf_counter()

# perform 1000 RPC calls here

elapsed = perf_counter() - start
print("total seconds:", elapsed)
print("average milliseconds:", elapsed / 1000 * 1000)
```

Repeat each experiment at least three times.

Record:

| Experiment | Run 1 | Run 2 | Run 3 | Mean |
|---|---:|---:|---:|---:|
| XML-RPC | | | | |
| gRPC | | | | |

### Interpretation rules

Students should report the actual measurements obtained on their PC. Do not generalize from one run to all computers or all networks.

Possible sources of variation include:

- host CPU load;
- VM scheduling;
- Python interpreter overhead;
- connection establishment;
- background system activity;
- serialization cost;
- Multipass network processing.

---

# Part E — Extensions for the Assignment

## 43. XML-RPC extension

Add a method:

```text
sum_list(values)
```

It should accept a list of numbers and return:

```text
{
  "count": ...,
  "sum": ...,
  "average": ...
}
```

Students should:

1. update the server;
2. restart it;
3. update the client;
4. test a list with positive and negative values;
5. explain how the structured result is serialized and reconstructed.

---

## 44. gRPC extension: second unary method

Extend the `.proto` file:

```proto
message MultiplyRequest {
  double a = 1;
  double b = 2;
}

message MultiplyReply {
  double result = 1;
  string server = 2;
}

service Calculator {
  rpc Add(AddRequest) returns (AddReply);
  rpc Multiply(MultiplyRequest) returns (MultiplyReply);
}
```

Regenerate the Python code:

```bash
python -m grpc_tools.protoc \
  -I. \
  --python_out=. \
  --grpc_python_out=. \
  calculator.proto
```

Implement `Multiply` on the server and invoke it from the client.

This demonstrates an important workflow:

```text
change contract
      -> regenerate code
      -> implement method
      -> deploy server
      -> update client
```

---

## 45. gRPC extension: server streaming

After unary RPC is understood, change the service to include a server-streaming method.

Example concept:

```proto
rpc Count(CountRequest) returns (stream CountReply);
```

The server can then send one response at a time:

```text
client ---- request ----> server
client <---- item 1 ----- server
client <---- item 2 ----- server
client <---- item 3 ----- server
client <---- item 4 ----- server
```

This is a useful bridge to later distributed-systems topics such as data streams, event processing, and long-lived service connections.

---

# Part F — Troubleshooting

## 46. `ping ds-node02` fails

Check:

```bash
ip -br addr
ip route
cat /etc/hosts
```

Confirm that:

```text
the current IP address of ds-node02  ds-node02
```

exists in `/etc/hosts`.

Then check the Multipass private network configuration and the current IP addresses with:

```bash
multipass networks
multipass info ds-node01
multipass info ds-node02
```

---

## 47. Internet works but node-to-node communication fails

The Multipass private network may not be functioning correctly, or the `/etc/hosts` map may contain stale IP addresses.

Check from the host:

```bash
multipass networks
multipass info --all
```

Then inside the affected node:

```bash
ip -br addr
ip route
getent hosts ds-node01 ds-node02
```

If the node IP changed after a restart, run the course `refresh-hosts` script again.

---

## 48. Node-to-node ping works but RPC fails

Check the service process:

```bash
ss -lntp | grep ':8000'
```

or:

```bash
ss -lntp | grep ':50051'
```

Check the endpoint in the client:

```text
ds-node02:8000
```

or:

```text
ds-node02:50051
```

Check the server is listening on a non-loopback address:

```text
0.0.0.0:8000
```

or:

```text
[::]:50051
```

If a server is listening only on `127.0.0.1`, another VM cannot connect to it.

---

## 49. `ModuleNotFoundError: No module named 'grpc'`

Activate the virtual environment:

```bash
source ~/ds-lab/src/grpc-lab/.venv/bin/activate
```

Check:

```bash
which python
python -c "import grpc; print(grpc.__version__)"
```

The first command should point to the `.venv` directory.

---

## 50. Generated gRPC files are missing

Regenerate them from the directory containing `calculator.proto`:

```bash
python -m grpc_tools.protoc \
  -I. \
  --python_out=. \
  --grpc_python_out=. \
  calculator.proto
```

Then verify:

```bash
ls calculator*_pb2*.py
```

---

## 51. SSH asks for a password every time

Check that the key was installed:

```bash
ssh ds-node02 'ls -la ~/.ssh/authorized_keys'
```

Check permissions on node02:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Then test:

```bash
ssh ds-node02 hostname
```

---

# Part G — Resetting the Laboratory

## 52. Reset an application experiment

If an application experiment becomes inconsistent, restore the node to the appropriate snapshot.

Recommended sequence:

```text
Stop application
   -> stop the Multipass instance
   -> restore the instance snapshot
   -> start the Multipass instance
   -> refresh hostname mappings
   -> verify networking
```

Do not repeatedly repair a broken teaching instance by installing random packages. The purpose of snapshots is to make recovery deterministic. For example, after stopping the instance:

```bash
multipass restore ds-node02.INFRA-READY
```

For a non-interactive restore that deliberately discards the current instance state:

```bash
multipass restore --destructive ds-node02.INFRA-READY
```

Multipass documents `restore` using the `<instance>.<snapshot>` form. ([Restore](https://canonical.com/multipass/docs/latest/reference/command-line-interface/restore/))

---

## 53. Snapshot layers for the whole course

Use the following snapshot hierarchy conceptually:

```text
BASE-CLEAN
    |
    +-- infrastructure configuration
            |
            +-- INFRA-READY
                    |
                    +-- RPC LAB
                    |
                    +-- gRPC LAB
                    |
                    +-- Distributed DB LAB
                    |
                    +-- OpenMPI LAB
                    |
                    +-- Blockchain LAB
                    |
                    +-- IPFS LAB
```

An individual experiment may require additional snapshots, but `INFRA-READY` should remain unchanged as the common recovery point.

---

# Part H — Instructor Preparation Notes

## 54. Recommended teaching sequence

A 3rd-year class can use the following sequence:

### Session 1

- build the virtual environment;
- understand the Multipass private network and outbound Internet connectivity;
- configure hostnames and dynamic IP mappings;
- use `ping`, `ip`, `ss`, and `ssh`;
- create `INFRA-READY` snapshot.

### Session 2

- implement XML-RPC server;
- implement XML-RPC client;
- inspect TCP traffic;
- inject failures;
- discuss remote invocation semantics.

### Session 3

- define `.proto` service;
- generate Python code;
- implement gRPC server;
- implement gRPC client;
- use timeout/deadline;
- compare XML-RPC and gRPC.

### Session 4 or assignment extension

- perform the controlled benchmark;
- implement one additional RPC method;
- implement streaming RPC;
- submit a short technical report.

---

## 55. Suggested student deliverables

A laboratory submission should contain:

```text
1. Network topology diagram
2. Node IP/hostname table
3. XML-RPC source code
4. gRPC .proto file
5. Generated-code command used
6. gRPC server and client source code
7. Terminal evidence showing successful calls
8. Failure-experiment observations
9. Performance measurement table
10. Answers to the discussion questions
```

The student should explain the **communication path**, not merely provide screenshots.

---

# Part I — Quick Verification Checklist

## 56. Infrastructure checklist

On node01:

```bash
hostname
ip -br addr
ping -c 2 ds-node02
ping -c 2 ds-node03
ping -c 2ds-node04
ssh ds-node02 hostname
ssh ds-node03 hostname
sshds-node04 hostname
```

Expected hostname results:

```text
ds-node02
ds-node03
ds-node04
```

## 57. XML-RPC checklist

On node02:

```bash
cd ~/ds-lab/src/xmlrpc-lab
python3 server.py
```

On node01:

```bash
cd ~/ds-lab/src/xmlrpc-lab
python3 client.py
```

Expected:

```text
3 + 5 = 8
6 * 7 = 42
```

## 58. gRPC checklist

On node02:

```bash
cd ~/ds-lab/src/grpc-lab
source .venv/bin/activate
python server.py
```

On node01:

```bash
cd ~/ds-lab/src/grpc-lab
source .venv/bin/activate
python client.py
```

Expected:

```text
result = 8.0
server = ds-node02
```

---

# 59. References

1. Ubuntu 24.04 releases: <https://releases.ubuntu.com/24.04/>
2. Multipass documentation: <https://www.virtualbox.org/manual/>
3. Python XML-RPC client/server documentation: <https://docs.python.org/3/library/xmlrpc.html>
4. Python virtual environments: <https://docs.python.org/3/library/venv.html>
5. gRPC Python quick start: <https://grpc.io/docs/languages/python/quickstart/>
6. gRPC Python basics: <https://grpc.io/docs/languages/python/basics/>
7. gRPC introduction and Protocol Buffers: <https://grpc.io/docs/what-is-grpc/introduction/>

---

# 60. End of Laboratory 01

At the end of this laboratory, the physical PC contains a reusable four-node virtual distributed system:

```text
                +-----------------------------+
                |       Physical PC           |
                |                             |
                |        Multipass           |
                |             |               |
                |      DS-LAB the Multipass private subnet |
                |        |  |  |  |           |
                |       n1 n2 n3 n4           |
                |       |  |  |  |            |
                |       +--+--+--+            |
                |          RPC/gRPC            |
                +-----------------------------+
```

The infrastructure is now ready to support the next laboratories without rebuilding the operating-system layer.


---

# Appendix — Course Architecture and Resource Policy

## A.1 Canonical workflow for every later laboratory

Every later laboratory should follow the same pattern:

```text
1. Start only the required nodes
2. Refresh hostname mappings
3. Verify connectivity
4. Install application-specific software
5. Run the experiment
6. Record measurements and observations
7. Stop unused nodes
8. Restore the application-specific snapshot when necessary
9. Return to INFRA-READY before the next unrelated lab
```

This workflow deliberately keeps **infrastructure configuration** separate from **application state**.

## A.2 Recommended resource profiles for later labs

| Profile | Active nodes | CPU/node | RAM/node | Use |
|---|---:|---:|---:|---|
| Tiny | 1 | 1 | 768 MB–1 GB | single-node preparation |
| Small | 2 | 1 | 1 GB | RPC/gRPC |
| Medium | 3 | 1 | 1 GB | replicated services / database / blockchain |
| Full | 4 | 1 | 1 GB | MPI / integrated distributed experiment |

Use the larger profile only when the learning objective genuinely requires additional nodes.

## A.3 What students should *not* be asked to benchmark

A 4-core student laptop running four virtual nodes is appropriate for **functional distributed-systems experiments**. It is not a sound platform for claims about production throughput, cloud-scale latency, or HPC performance.

Therefore:

- use timing exercises to compare implementation behavior within the same laptop;
- do not present results as general hardware benchmarks;
- repeat measurements and report the host configuration;
- clearly distinguish network overhead from virtualization and CPU contention.

## A.4 VirtualBox as an alternative

VirtualBox remains a valid alternative for students who cannot use Multipass or for instructor demonstrations involving explicit VM adapters, cloning, or GUI-managed snapshots.

However, the course should maintain **one canonical application topology** regardless of the hypervisor:

```text
ds-node01
    |
    +---- ds-node02
    +---- ds-node03
    +----ds-node04
```

Only the virtualization and network-management commands should differ.

## A.5 Useful official documentation

- Multipass documentation: <https://canonical.com/multipass/docs/latest/>
- Install Multipass: <https://canonical.com/multipass/docs/latest/how-to-guides/install-multipass/>
- Create instances: <https://canonical.com/multipass/docs/latest/how-to-guides/manage-instances/create-an-instance/>
- Custom instances and cloud-init: <https://canonical.com/multipass/docs/stable/how-to-guides/manage-instances/launch-customized-instances-with-multipass-and-cloud-init/>
- Multipass networking: <https://canonical.com/multipass/docs/latest/explanation/reference-architecture/>
- Custom networking: <https://canonical.com/multipass/docs/latest/how-to-guides/manage-instances/set-up-custom-networking/>
- Static IPs: <https://canonical.com/multipass/docs/latest/how-to-guides/manage-instances/configure-static-ips/>
- Snapshots: <https://canonical.com/multipass/docs/latest/explanation/snapshot/>
- Ubuntu 24.04 releases: <https://releases.ubuntu.com/releases/24.04/>
- gRPC Python quick start: <https://grpc.io/docs/languages/python/quickstart/>
- `grpcio-tools` PyPI: <https://pypi.org/project/grpcio-tools/>
