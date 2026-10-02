Module 1: Lab Infrastructure Setup & RPC / gRPC Fundamentals

This document provides a step-by-step guide to setting up a multi-node virtualized cluster on a single PC and completing Lab 1: RPC and gRPC Operations.
Part 1: Initial Infrastructure Setup
1. Architectural Overview

To simulate a distributed system on a single physical host machine, we will deploy three lightweight Ubuntu Linux Virtual Machines (VMs):

    node-1: Primary node / Server

    node-2: Secondary node / Client 1

    node-3: Secondary node / Client 2

+-------------------------------------------------------------------+
|                        Physical Host PC                           |
|       (Windows / macOS / Linux with Virtualization Enabled)       |
|                                                                   |
|   +-------------------+  +-------------------+  +---------------+ |
|   |  node-1 (Ubuntu)  |  |  node-2 (Ubuntu)  |  | node-3 (Ubuntu| |
|   |  192.168.x.x      |  |  192.168.x.x      |  | 192.168.x.x   | |
|   +---------+---------+  +---------+---------+  +-------+-------+ |
|             |                      |                    |         |
|             +----------------------x--------------------+         |
|                         Virtual Network Bridge                    |
+-------------------------------------------------------------------+

2. Host Prerequisites

    Hardware: 64-bit CPU with Virtualization support (VT-x / AMD-V enabled in BIOS), minimum 8 GB RAM, 20 GB free disk space.

    Virtualization Manager: Canonical Multipass (recommended for low overhead and quick orchestration across Windows, macOS, and Linux).

Installing Multipass on Host

    Windows (PowerShell as Administrator):
    PowerShell

    winget install Canonical.Multipass

    macOS (Terminal):
    Bash

    brew install multipass

    Linux (Ubuntu/Debian):
    Bash

    sudo snap install multipass

3. Provisioning the 3-Node Virtual Cluster

Open your host terminal / PowerShell and run the following commands to create the nodes:
Bash

# Provision node-1
multipass launch 24.04 --name node-1 --cpus 1 --memory 1.5G --disk 8G

# Provision node-2
multipass launch 24.04 --name node-2 --cpus 1 --memory 1.5G --disk 8G

# Provision node-3
multipass launch 24.04 --name node-3 --cpus 1 --memory 1.5G --disk 8G

# Verify all instances are running
multipass list

4. Networking and Inter-Node DNS Resolution
Step 4.1: Retrieve Node IP Addresses

Run multipass list and record the IPv4 address assigned to each node:
Bash

multipass list

Example Output:
Plaintext

Name                    State           IPv4            Image
node-1                  Running         10.122.84.101   Ubuntu 24.04 LTS
node-2                  Running         10.122.84.102   Ubuntu 24.04 LTS
node-3                  Running         10.122.84.103   Ubuntu 24.04 LTS

Step 4.2: Update Hostname Resolution (/etc/hosts)

Run the following script block on each node to enable hostnames (node-1, node-2, node-3) instead of raw IP addresses:
Bash

# Execute on node-1, node-2, and node-3 (Replace IP addresses with your actual values)
multipass exec node-1 -- sudo bash -c 'cat <<EOF >> /etc/hosts
10.122.84.101 node-1
10.122.84.102 node-2
10.122.84.103 node-3
EOF'

multipass exec node-2 -- sudo bash -c 'cat <<EOF >> /etc/hosts
10.122.84.101 node-1
10.122.84.102 node-2
10.122.84.103 node-3
EOF'

multipass exec node-3 -- sudo bash -c 'cat <<EOF >> /etc/hosts
10.122.84.101 node-1
10.122.84.102 node-2
10.122.84.103 node-3
EOF'

5. Passwordless SSH & Base Dependencies Installation

To simplify multi-node operations for future labs (such as OpenMPI, Blockchain, and IPFS), configure passwordless SSH from node-1 to node-2 and node-3.
Step 5.1: Generate SSH Key on node-1 and Distribute
Bash

# Open shell in node-1
multipass shell node-1

# Generate SSH keypair
ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519

# Display public key
cat ~/.ssh/id_ed25519.pub

Copy the printed public key output.
Step 5.2: Append Key to node-2 and node-3

In a new terminal or by switching shells:
Bash

# Add public key to node-2
multipass exec node-2 -- bash -c 'mkdir -p ~/.ssh && chmod 700 ~/.ssh'
multipass exec node-2 -- bash -c 'echo "<PASTE_PUBLIC_KEY_HERE>" >> ~/.ssh/authorized_keys'

# Add public key to node-3
multipass exec node-3 -- bash -c 'mkdir -p ~/.ssh && chmod 700 ~/.ssh'
multipass exec node-3 -- bash -c 'echo "<PASTE_PUBLIC_KEY_HERE>" >> ~/.ssh/authorized_keys'

Step 5.3: Install Common Base Software across All Nodes

Run this environment preparation on all nodes:
Bash

for node in node-1 node-2 node-3; do
  multipass exec $node -- sudo apt update
  multipass exec $node -- sudo apt install -y build-essential python3 python3-pip python3-venv git curl wget net-tools
done