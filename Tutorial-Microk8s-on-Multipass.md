=====================================
Welcome to the microk8s-tutor wiki!
=====================================

You can simulate MicroK8s high availability on one Ubuntu computer by running **three Ubuntu VMs**. The physical computer is still a single point of failure, so this demonstrates Kubernetes HA, not real infrastructure HA. MicroK8s enables HA automatically when the cluster has at least three nodes. <citation src="4"></citation>

## 1. Install Multipass

Multipass provides lightweight Ubuntu VMs:

```bash
sudo snap install multipass
```

You need roughly **8–12 GB of free RAM**. Allocate 2–4 GB per VM depending on your computer. The official tutorial uses three VMs and recommends at least 8 GB of host RAM. <citation src="2"></citation>

## 2. Create three Ubuntu VMs

```bash
multipass launch --name mk8s-1 --memory 3G --disk 15G --cpus 2
multipass launch --name mk8s-2 --memory 3G --disk 15G --cpus 2
multipass launch --name mk8s-3 --memory 3G --disk 15G --cpus 2
```

Check their addresses:

```bash
multipass list
```

You should see something similar to:

```text
Name      State    IPv4
mk8s-1    Running  10.123.45.10
mk8s-2    Running  10.123.45.11
mk8s-3    Running  10.123.45.12
```

The exact IP addresses will be different on your system.

## 3. Install MicroK8s on every VM

Run this command for each VM:

```bash
multipass exec mk8s-1 -- bash -c \
  "sudo snap install microk8s --classic && \
   sudo usermod -aG microk8s ubuntu && \
   sudo mkdir -p /home/ubuntu/.kube && \
   sudo chown -R ubuntu:ubuntu /home/ubuntu/.kube"

multipass exec mk8s-2 -- bash -c \
  "sudo snap install microk8s --classic && \
   sudo usermod -aG microk8s ubuntu && \
   sudo mkdir -p /home/ubuntu/.kube && \
   sudo chown -R ubuntu:ubuntu /home/ubuntu/.kube"

multipass exec mk8s-3 -- bash -c \
  "sudo snap install microk8s --classic && \
   sudo usermod -aG microk8s ubuntu && \
   sudo mkdir -p /home/ubuntu/.kube && \
   sudo chown -R ubuntu:ubuntu /home/ubuntu/.kube"
```

Wait until each node is ready:

```bash
multipass exec mk8s-1 -- microk8s status --wait-ready
multipass exec mk8s-2 -- microk8s status --wait-ready
multipass exec mk8s-3 -- microk8s status --wait-ready
```

MicroK8s is installed as a snap, and the user must belong to the `microk8s` group to run commands without `sudo`. <citation src="2"></citation>

## 4. Join the nodes

Generate a join command on the first VM:

```bash
multipass exec mk8s-1 -- microk8s add-node
```

The output will contain a command similar to:

```text
microk8s join 10.123.45.10:25000/<token>
```

Copy the complete `microk8s join ...` command and run it on `mk8s-2`:

```bash
multipass exec mk8s-2 -- microk8s join 10.123.45.10:25000/<token>
```

Generate another token:

```bash
multipass exec mk8s-1 -- microk8s add-node
```

Run the second join command on `mk8s-3`:

```bash
multipass exec mk8s-3 -- microk8s join 10.123.45.10:25000/<second-token>
```

The token is generated with `microk8s add-node`, and the resulting join command is executed on each new node. <citation src="4"></citation>

## 5. Verify HA

Run:

```bash
multipass exec mk8s-1 -- microk8s kubectl get nodes -o wide
```

Expected result:

```text
NAME      STATUS   ROLES           AGE   VERSION
mk8s-1    Ready    <none>          ...
mk8s-2    Ready    <none>          ...
mk8s-3    Ready    <none>          ...
```

Check the HA state:

```bash
multipass exec mk8s-1 -- microk8s status
```

You should see:

```text
high-availability: yes
datastore master nodes: ...
```

A three-node MicroK8s cluster uses multiple control-plane nodes and a replicated dqlite datastore. <citation src="4"></citation>

## 6. Deploy a simple application

Create a three-replica web application:

```bash
multipass exec mk8s-1 -- microk8s kubectl create deployment demo \
  --image=nginx:stable

multipass exec mk8s-1 -- microk8s kubectl scale deployment demo --replicas=3

multipass exec mk8s-1 -- microk8s kubectl expose deployment demo \
  --type=NodePort \
  --port=80 \
  --name=demo
```

Check the pods:

```bash
multipass exec mk8s-1 -- microk8s kubectl get pods -o wide
```

You should see three pods, potentially distributed among the VMs.

Find the exposed port:

```bash
multipass exec mk8s-1 -- microk8s kubectl get service demo
```

Example:

```text
NAME   TYPE       CLUSTER-IP    EXTERNAL-IP   PORT(S)
demo   NodePort   10.152.183.5  <none>        80:31234/TCP
```

Test it using the IP of any VM:

```bash
curl http://10.123.45.10:31234
curl http://10.123.45.11:31234
curl http://10.123.45.12:31234
```

The exact NodePort and VM IPs will differ.

## 7. Test node failure

First see where the pods are running:

```bash
multipass exec mk8s-1 -- microk8s kubectl get pods -o wide
```

Stop one VM:

```bash
multipass stop mk8s-2
```

Check the cluster from another VM:

```bash
multipass exec mk8s-1 -- microk8s kubectl get nodes
multipass exec mk8s-1 -- microk8s kubectl get pods -o wide
```

The cluster should continue operating with two nodes, although the stopped node will eventually be marked `NotReady`. The Kubernetes API and datastore remain available because two of the three HA nodes are still running.

Start it again:

```bash
multipass start mk8s-2
```

Then wait for it to return:

```bash
multipass exec mk8s-1 -- microk8s kubectl get nodes
```

## Important limitation

This is useful for learning, but it is not true physical high availability:

- All three nodes share one physical computer.
- A host reboot or hardware failure stops all three VMs.
- The VMs may share the same disk and network.
- Stopping two of three nodes can make the dqlite datastore lose quorum.

For a real HA cluster, use three separate physical or cloud machines. For a simple local demo, the three-Multipass-VM setup is sufficient.