# Distributed Systems Laboratory 01: Single-PC Virtual Lab, RPC, and gRPC

**Course:** Distributed Systems

**Audience:** 3rd-year university students

**Lab platform:** One x86-64 PC running Oracle VirtualBox with Ubuntu Server virtual machines

**Lab edition:** 2026-10-02

---

## 1. Purpose

This laboratory creates a small but reusable distributed-systems environment on a **single physical PC**. The same virtual machines will be reused in later laboratories for:

- RPC and gRPC
- distributed databases
- OpenMPI
- blockchain
- IPFS

The important design principle is to separate the **infrastructure layer** from the **application layer**.

The infrastructure layer provides:

1. Four Ubuntu Server nodes.
2. A private virtual network between the nodes.
3. Internet access for package installation.
4. Stable hostnames and IP addresses.
5. SSH access between nodes.
6. Common command-line and Python tooling.
7. A clean VirtualBox snapshot from which application experiments can be reset.

The application layer is installed only after the infrastructure snapshot is complete. This prevents one experiment from contaminating another.

> **Safety note:** The RPC example in this laboratory uses Python's XML-RPC modules only inside the isolated teaching network. Python's documentation warns that the XML-RPC implementation is not safe against maliciously constructed input. Do not expose the example server to an untrusted network.

---

## 2. Learning outcomes

After completing this laboratory, students should be able to:

- explain how a distributed application can use a remote procedure call;
- distinguish a client process from a server process;
- configure communication between virtual machines on a private network;
- verify network connectivity and listening TCP ports using Linux tools;
- implement a basic XML-RPC service and client;
- define a gRPC service using Protocol Buffers;
- generate Python client/server stubs from a `.proto` file;
- implement and invoke a unary gRPC call;
- observe the difference between application-level RPC and transport-level networking;
- perform a simple controlled comparison of two RPC approaches.

---

## 3. Target architecture

The laboratory uses four virtual machines. The nodes are intentionally generic so that their roles can be reassigned in later experiments.

### 3.1 Logical topology

```text
                         Physical PC
                 +--------------------------+
                 | VirtualBox 7.2.x         |
                 |                          |
                 |   NAT network            |
                 |   (Internet access)      |
                 |        |                 |
                 |   +----+----+            |
                 |   |           |           |
                 |   | Host-only |           |
                 |   | 192.168.56.0/24       |
                 |   |           |           |
                 |   +--+--+--+--+           |
                 |      |  |  |  |            |
                 |   .101 .102 .103 .104     |
                 |    |    |    |    |        |
                 |  node1 node2 node3 node4 |
                 +--------------------------+
```

### 3.2 Node plan

| Node | Hostname | Host-only IP | Initial role in this lab | Typical future role |
|---|---|---:|---|---|
| 1 | `ds-node01` | `192.168.56.101` | client / control node | MPI launcher, database client, test client |
| 2 | `ds-node02` | `192.168.56.102` | RPC/gRPC server | service node / database node |
| 3 | `ds-node03` | `192.168.56.103` | reserve | service node / database node |
| 4 | `ds-node04` | `192.168.56.104` | reserve | service node / database node |

### 3.3 Network design

Each VM receives **two virtual network adapters**:

| Adapter | VirtualBox mode | Purpose |
|---|---|---|
| Adapter 1 | NAT | Internet access for `apt`, `git`, `pip`, etc. |
| Adapter 2 | Host-only | Private distributed-systems network |

VirtualBox host-only networking is designed for communication between the host and guest systems and between guest systems on the host-only network, without providing direct external network access through that interface. NAT is therefore used separately for Internet access.

---

## 4. Hardware requirements

### Recommended physical PC

| Resource | Recommended | Minimum practical target |
|---|---:|---:|
| CPU | 4+ logical cores | 4 logical cores |
| RAM | 16 GB | 12 GB |
| Free SSD space | 100 GB | 70 GB |
| CPU virtualization | Intel VT-x / AMD-V enabled | Required |
| Host architecture | x86-64 | x86-64 |

The four VMs are intentionally small. A later distributed-database or blockchain laboratory may require temporarily assigning more memory to fewer nodes.

### Suggested VM allocation

| Setting | `ds-node01` | `ds-node02` | `ds-node03` | `ds-node04` |
|---|---:|---:|---:|---:|
| vCPU | 2 | 2 | 2 | 2 |
| RAM | 2 GB | 2 GB | 2 GB | 2 GB |
| Disk | 20 GB | 20 GB | 20 GB | 20 GB |
| Video memory | 16 MB | 16 MB | 16 MB | 16 MB |
| Graphics controller | VMSVGA / default | VMSVGA / default | VMSVGA / default | VMSVGA / default |

On a host with only 8 GB RAM, power on three nodes at a time and shut down unused nodes between experiments.

---

## 5. Software versions for this edition

This edition targets:

- **Ubuntu Server 24.04.5 LTS (Noble Numbat)**
- **Oracle VirtualBox 7.2.x**; the current 7.2 release available at the time this tutorial was written is 7.2.20
- **Python 3.12** from Ubuntu 24.04
- **grpcio 1.84.0**
- **grpcio-tools 1.84.0**

The exact package versions are recorded here so that an instructor can reproduce the laboratory. The application examples should not depend on any VirtualBox-specific feature beyond ordinary NAT and host-only networking.

Official references:

- Ubuntu releases: <https://releases.ubuntu.com/24.04/>
- VirtualBox downloads: <https://www.virtualbox.org/wiki/Downloads>
- VirtualBox networking manual: <https://www.virtualbox.org/manual/topics/networkingdetails.html>
- Python XML-RPC documentation: <https://docs.python.org/3/library/xmlrpc.html>
- Python virtual environments: <https://docs.python.org/3/library/venv.html>
- gRPC Python quick start: <https://grpc.io/docs/languages/python/quickstart/>
- gRPC basics: <https://grpc.io/docs/languages/python/basics/>

---

# Part A — Initial Infrastructure

## 6. Install VirtualBox on the physical PC

Install a current **VirtualBox 7.2.x** release supported by the physical PC's host operating system.

During installation, accept the default networking components. The exact installer screens vary between Windows, Linux, and macOS hosts.

After installation, start **VirtualBox Manager**.

### Verify installation

In a terminal on the host, verify the version if the `VBoxManage` command is available:

```bash
VBoxManage --version
```

A 7.2.x version is appropriate for this laboratory.

---

## 7. Download Ubuntu Server

Download the **Ubuntu Server 24.04.5 LTS AMD64** installation image.

Official download page:

<https://releases.ubuntu.com/24.04/>

Use the Server image rather than Desktop. The current Server image for this laboratory is:

```text
ubuntu-24.04.5-live-server-amd64.iso
```

Store the ISO somewhere convenient because it will be reused for creating the template VM.

---

## 8. Create the VirtualBox host-only network

Open VirtualBox Manager.

Depending on the VirtualBox 7.2 UI on the host operating system, open **Tools / Network Manager** and create a **Host-only Network**.

Use the following values:

```text
Network name:        DS-LAB
IPv4 address:       192.168.56.1
IPv4 network mask:  255.255.255.0
DHCP server:        Enabled
DHCP lower address: 192.168.56.200
DHCP upper address: 192.168.56.254
```

Why keep DHCP away from `.101`–`.104`?

Those addresses are reserved for the four laboratory nodes. DHCP remains useful for the template VM before static configuration is applied.

### Host-only network check

The host should now have an interface associated with the `192.168.56.0/24` network.

Do not configure a default gateway on this host-only network. Internet access will come from the NAT adapter.

---

## 9. Create the base VM

Create one VM called:

```text
DS-BASE
```

Use these settings:

```text
Type:              Linux
Version:           Ubuntu (64-bit)
Memory:            2048 MB
Processors:        2
Virtual disk:      20 GB dynamically allocated
Disk controller:   default SATA controller
```

Mount the Ubuntu Server ISO as the virtual optical disk.

### 9.1 Network adapters

Configure **two** adapters:

#### Adapter 1

```text
Enable Network Adapter: Yes
Attached to:            NAT
```

#### Adapter 2

```text
Enable Network Adapter: Yes
Attached to:            Host-only Adapter / Host-only Network
Name:                   DS-LAB
```

Do not use Bridged Networking for the distributed-systems traffic in this tutorial. The host-only network gives the class a predictable private topology and avoids placing experimental services directly on the physical LAN.

---

## 10. Install Ubuntu Server on DS-BASE

Start the VM and boot from the Ubuntu Server ISO.

Use the normal guided installation unless your instructor has a separate institutional standard.

Recommended installation choices:

```text
Language:                 English
Keyboard:                 appropriate to your PC
Network:                  automatic configuration
Storage:                  use entire virtual disk
OpenSSH Server:           install
Additional packages:      none for now
```

Create one local laboratory account. The examples below use the placeholder username:

```text
labuser
```

Replace `labuser` with the username selected during installation.

Choose a real password and keep it private. Do not copy a password into this tutorial or into GitHub.

After installation, reboot the VM and log in.

---

## 11. Update the base operating system

Run:

```bash
sudo apt update
sudo apt full-upgrade -y
sudo reboot
```

Log in again after reboot.

Verify the operating system:

```bash
cat /etc/os-release
```

Verify the kernel:

```bash
uname -a
```

Verify Python:

```bash
python3 --version
```

Ubuntu 24.04 should provide a Python 3.12 series interpreter for this laboratory.

---

## 12. Install common laboratory tools

Install only software that is useful across many later laboratories:

```bash
sudo apt install -y \
  openssh-server \
  git \
  curl \
  wget \
  vim \
  nano \
  jq \
  net-tools \
  iputils-ping \
  dnsutils \
  traceroute \
  tcpdump \
  netcat-openbsd \
  build-essential \
  pkg-config \
  ca-certificates \
  python3 \
  python3-pip \
  python3-venv
```

Check SSH:

```bash
systemctl status ssh --no-pager
```

If it is not running:

```bash
sudo systemctl enable --now ssh
```

Ubuntu's official server documentation uses `openssh-server` as the standard package for the OpenSSH server.

---

## 13. Verify the two network interfaces

Run:

```bash
ip -br addr
```

You should see two active interfaces, normally something similar to:

```text
enp0s3    UP    10.x.x.x/24
ens...    UP    192.168.56.x/24
```

The exact interface names can differ. Do **not** assume `enp0s8` without checking `ip -br addr`.

Determine the default route:

```bash
ip route
```

The default route should point through the NAT interface.

The host-only interface should have no default route.

Test Internet access:

```bash
ping -c 3 archive.ubuntu.com
```

Test access to the VirtualBox host-only interface:

```bash
ping -c 3 192.168.56.1
```

The first test verifies NAT/Internet access. The second verifies the private laboratory network.

---

## 14. Prepare a common directory structure

Create directories that will be used by later laboratories:

```bash
mkdir -p ~/ds-lab/{bin,src,logs,data}
```

Verify:

```bash
tree ~/ds-lab 2>/dev/null || find ~/ds-lab -maxdepth 2 -type d
```

Do not place Python virtual environments inside the Git repository. Python documentation recommends treating virtual environments as disposable and recreating them when necessary.

---

## 15. Configure the base VM for cloning

The template VM should **not** contain application-specific source code, fixed node IP addresses, or application services.

At this point, shut it down:

```bash
sudo poweroff
```

In VirtualBox Manager, create a snapshot:

```text
Snapshot name: BASE-CLEAN
Description:
Ubuntu 24.04.5 LTS + common tools + SSH.
No application-specific software.
```

This snapshot is the recovery point for the entire course.

> **Important:** Do not continue application experiments on `DS-BASE`. Use cloned nodes instead.

---

## 16. Clone the four laboratory nodes

Create four **Full Clones** from `DS-BASE`:

```text
DS-BASE  ->  DS-NODE01
DS-BASE  ->  DS-NODE02
DS-BASE  ->  DS-NODE03
DS-BASE  ->  DS-NODE04
```

When VirtualBox asks about MAC addresses, choose the option that generates new MAC addresses for the cloned network adapters.

Keep the base VM powered off after the clones are created.

### Why full clones?

Full clones are independent VMs. This makes the lab easier to distribute, reset, archive, and troubleshoot than a configuration in which all students depend on a live template disk.

---

## 17. Configure each node's hostname and static IP

Start **DS-NODE01** and log in through the VM console.

Set its hostname:

```bash
sudo hostnamectl set-hostname ds-node01
```

Repeat later on the other nodes with `ds-node02`, `ds-node03`, and `ds-node04`.

### 17.1 Identify the host-only interface

Run:

```bash
ip -br addr
```

Find the interface currently connected to the `192.168.56.0/24` network. In many VirtualBox Ubuntu installations it is `enp0s8`, but use the interface name shown on your machine.

Find the active Netplan file:

```bash
ls -1 /etc/netplan/
```

Open the YAML file, for example:

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

Your installed image may use a different filename. Edit the actual file that exists.

### 17.2 Example Netplan configuration for node01

Adapt the interface names to your VM.

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      dhcp4: false
      addresses:
        - 192.168.56.101/24
```

There is intentionally **no gateway** on the host-only interface.

Apply the configuration:

```bash
sudo netplan try
```

If the configuration is accepted, confirm it. Then:

```bash
sudo netplan apply
```

Verify:

```bash
ip -br addr
ip route
```

The node should now have the host-only address:

```text
192.168.56.101/24
```

### 17.3 Static addresses for the other nodes

Use the following mapping:

```text
DS-NODE01  -> 192.168.56.101
DS-NODE02  -> 192.168.56.102
DS-NODE03  -> 192.168.56.103
DS-NODE04  -> 192.168.56.104
```

For each node:

1. set the correct hostname;
2. set the corresponding host-only address;
3. leave the NAT adapter on DHCP;
4. reboot if necessary.

Example for node02:

```bash
sudo hostnamectl set-hostname ds-node02
```

Then use `192.168.56.102/24` for the host-only interface.

---

## 18. Reset the machine identity after cloning

The four guests were originally copied from one installed system. Give each guest its own system machine ID.

On **each cloned node**, run:

```bash
sudo rm -f /etc/machine-id /var/lib/dbus/machine-id
sudo systemd-machine-id-setup
```

Verify:

```bash
cat /etc/machine-id
```

The values should be different across the four machines.

---

## 19. Create a static `/etc/hosts` map

For distributed-systems labs, simple hostnames are useful and remove the need for a separate DNS server.

On **all four nodes**, edit:

```bash
sudo nano /etc/hosts
```

Add:

```text
192.168.56.101  ds-node01
192.168.56.102  ds-node02
192.168.56.103  ds-node03
192.168.56.104  ds-node04
```

Test name resolution:

```bash
ping -c 2 ds-node02
ping -c 2 ds-node03
ping -c 2 ds-node04
```

From node01, all three commands should resolve to the expected private addresses.

---

## 20. Verify node-to-node connectivity

From `ds-node01`:

```bash
ping -c 3 ds-node02
ping -c 3 ds-node03
ping -c 3 ds-node04
```

From `ds-node02`:

```bash
ping -c 3 ds-node01
```

A successful result establishes the basic network path but does **not** prove that an application port is reachable. That will be tested later with TCP listening sockets and RPC calls.

---

## 21. Configure SSH access

SSH will be useful in every subsequent laboratory.

### 21.1 Check the server

On all nodes:

```bash
sudo systemctl enable --now ssh
ss -lntp | grep ':22'
```

You should see a listening TCP socket on port 22.

### 21.2 Test password-based SSH first

From node01:

```bash
ssh labuser@ds-node02
```

Accept the host key when prompted.

Then test node03 and node04:

```bash
ssh labuser@ds-node03
ssh labuser@ds-node04
```

Exit each session with:

```bash
exit
```

### 21.3 Configure an SSH key on node01

Later OpenMPI laboratories may use SSH to launch processes. Configure a key now.

On node01:

```bash
ssh-keygen -t ed25519
```

Press Enter to accept the default location. A passphrase may be used according to the course's security policy.

Copy the public key to node02, node03, and node04:

```bash
ssh-copy-id labuser@ds-node02
ssh-copy-id labuser@ds-node03
ssh-copy-id labuser@ds-node04
```

Test:

```bash
ssh ds-node02 hostname
ssh ds-node03 hostname
ssh ds-node04 hostname
```

The output should be:

```text
ds-node02
ds-node03
ds-node04
```

This is an infrastructure preparation step, not an MPI experiment yet.

---

## 22. Build the reusable infrastructure snapshot

After networking and SSH work:

1. verify all four hostnames;
2. verify all four private IP addresses;
3. verify node-to-node ping;
4. verify SSH from node01 to nodes 02–04;
5. verify Internet access through NAT;
6. shut down the nodes cleanly.

Take a snapshot of each node named:

```text
INFRA-READY
```

Suggested snapshot description:

```text
Ubuntu 24.04.5 LTS.
Static host-only network 192.168.56.0/24.
NAT for Internet access.
Common tools and SSH installed.
/etc/hosts configured.
SSH key from node01 to node02-04.
No application-specific services installed.
```

At this point the infrastructure laboratory is complete.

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
RPC server:  ds-node02 (192.168.56.102)
RPC client:  ds-node01 (192.168.56.101)
TCP port:    8000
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
- VirtualBox network processing.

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
192.168.56.102  ds-node02
```

exists in `/etc/hosts`.

Then check VirtualBox Adapter 2 is connected to the `DS-LAB` host-only network.

---

## 47. Internet works but node-to-node communication fails

This usually means Adapter 1 (NAT) is correct but Adapter 2 is wrong.

Check:

```bash
ip -br addr
```

The host-only interface should have a `192.168.56.x/24` address.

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
   -> power off VM
   -> restore snapshot
   -> boot VM
   -> verify networking
```

Do not repeatedly repair a broken teaching VM by installing random packages. The purpose of snapshots is to make recovery deterministic.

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
- understand NAT versus host-only networking;
- configure hostnames and static addresses;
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
ping -c 2 ds-node04
ssh ds-node02 hostname
ssh ds-node03 hostname
ssh ds-node04 hostname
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
2. VirtualBox documentation: <https://www.virtualbox.org/manual/>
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
                |        VirtualBox           |
                |             |               |
                |      DS-LAB 192.168.56.0/24 |
                |        |  |  |  |           |
                |       n1 n2 n3 n4           |
                |       |  |  |  |            |
                |       +--+--+--+            |
                |          RPC/gRPC            |
                +-----------------------------+
```

The infrastructure is now ready to support the next laboratories without rebuilding the operating-system layer.