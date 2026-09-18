## Lab: gRPC Communication Between Three Nodes in a MicroK8s Cluster

### Aim

Deploy three gRPC server pods across a MicroK8s cluster and a client pod that sends unary RPC calls to all three nodes, verifying inter-node communication.

---

### Theory (Brief)

**gRPC** uses HTTP/2 as transport and Protocol Buffers for serialization. A `.proto` file defines the service contract; `protoc` generates client/server stubs. In Kubernetes, pods discover each other via **ClusterIP Services** (DNS names like `node-1-svc:50051`), enabling gRPC calls across nodes without exposing ports externally.

---

### Prerequisites

| Requirement | Notes |
|---|---|
| MicroK8s (3-node cluster) | `microk8s install` on each node, then join |
| Docker | For building images |
| Python 3.9+ | On the build host |
| `grpcio`, `grpcio-tools` | `pip install grpcio grpcio-tools` |
| `kubectl` (or `microk8s kubectl`) | For cluster interaction |

---

### Step 1 — Define the gRPC Service

Create `proto/echo.proto`:

```protobuf
syntax = "proto3";

package echo;

service EchoService {
  rpc SayHello (HelloRequest) returns (HelloReply);
}

message HelloRequest {
  string client_id = 1;
}

message HelloReply {
  string node_id   = 1;
  string message   = 2;
}
```

Generate Python stubs:

```bash
python -m grpc_tools.protoc -Iproto --python_out=. --grpc_python_out=. proto/echo.proto
```

This produces `proto/echo_pb2.py` and `proto/echo_pb2_grpc.py`.

---

### Step 2 — gRPC Server (one per node)

`server.py`:

```python
import os
import grpc
from concurrent import futures
import echo_pb2
import echo_pb2_grpc

class EchoServicer(echo_pb2_grpc.EchoServiceServicer):
    def SayHello(self, request, context):
        node_id = os.environ.get("NODE_ID", "unknown")
        print(f"[{node_id}] Received from {request.client_id}")
        return echo_pb2.HelloReply(
            node_id=node_id,
            message=f"Hello from {node_id}!"
        )

def serve(node_id: str):
    server = grpc.server(futures.ThreadPoolExecutor(max_workers=4))
    echo_pb2_grpc.add_EchoServiceServicer_to_server(EchoServicer(), server)
    server.add_insecure_port("[::]:50051")
    server.start()
    print(f"gRPC server {node_id} listening on :50051")
    server.wait_for_termination()

if __name__ == "__main__":
    import sys
    serve(sys.argv[1] if len(sys.argv) > 1 else "node-1")
```

---

### Step 3 — gRPC Client (talks to all three nodes)

`client.py`:

```python
import grpc
import echo_pb2
import echo_pb2_grpc

NODES = ["node-1-svc", "node-2-svc", "node-3-svc"]

def main():
    for node in NODES:
        with grpc.insecure_channel(f"{node}:50051") as channel:
            stub = echo_pb2_grpc.EchoServiceStub(channel)
            response = stub.SayHello(echo_pb2.HelloRequest(client_id="lab-client"))
            print(f"  {response.node_id}: {response.message}")

if __name__ == "__main__":
    print("Sending gRPC calls to 3 nodes:")
    main()
```

---

### Step 4 — Dockerfile

```dockerfile
FROM python:3.11-slim

RUN pip install --no-cache-dir grpcio grpcio-tools

COPY . /app
WORKDIR /app

# Generate stubs at build time
RUN python -m grpc_tools.protoc -Iproto --python_out=. --grpc_python_out=. proto/echo.proto

CMD ["python", "server.py"]
```

Build the image (same image for all three server pods; node ID is set via env var):

```bash
docker build -t grpc-echo:latest .
```

Load into MicroK8s (MicroK8s uses its own containerd):

```bash
microk8s ctr images import <(docker save grpc-echo:latest)
```

---

### Step 5 — Kubernetes Manifests

`deployments.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: node-1
spec:
  replicas: 1
  selector:
    matchLabels:
      app: node-1
  template:
    metadata:
      labels:
        app: node-1
    spec:
      containers:
      - name: grpc-server
        image: grpc-echo:latest
        args: ["node-1"]
        ports:
        - containerPort: 50051
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: node-2
spec:
  replicas: 1
  selector:
    matchLabels:
      app: node-2
  template:
    metadata:
      labels:
        app: node-2
    spec:
      containers:
      - name: grpc-server
        image: grpc-echo:latest
        args: ["node-2"]
        ports:
        - containerPort: 50051
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: node-3
spec:
  replicas: 1
  selector:
    matchLabels:
      app: node-3
  template:
    metadata:
      labels:
        app: node-3
    spec:
      containers:
      - name: grpc-server
        image: grpc-echo:latest
        args: ["node-3"]
        ports:
        - containerPort: 50051
```

`services.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: node-1-svc
spec:
  selector:
    app: node-1
  ports:
  - port: 50051
    targetPort: 50051
---
apiVersion: v1
kind: Service
metadata:
  name: node-2-svc
spec:
  selector:
    app: node-2
  ports:
  - port: 50051
    targetPort: 50051
---
apiVersion: v1
kind: Service
metadata:
  name: node-3-svc
spec:
  selector:
    app: node-3
  ports:
  - port: 50051
    targetPort: 50051
```

`client.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: grpc-client
spec:
  containers:
  - name: client
    image: grpc-echo:latest
    command: ["python", "client.py"]
  restartPolicy: Never
```

---

### Step 6 — Deploy & Verify

```bash
microk8s kubectl apply -f deployments.yaml
microk8s kubectl apply -f services.yaml
microk8s kubectl apply -f client.yaml
```

Check pods are running:

```bash
microk8s kubectl get pods
# NAME          READY   STATUS    RESTARTS   AGE
# client        1/1     Completed 0          5s
# node-1-xxx    1/1     Running   0          30s
# node-2-xxx    1/1     Running   0          30s
# node-3-xxx    1/1     Running   0          30s
```

View client output:

```bash
microk8s kubectl logs grpc-client
```

Expected output:

```
Sending gRPC calls to 3 nodes:
  node-1: Hello from node-1!
  node-2: Hello from node-2!
  node-3: Hello from node-3!
```

View server-side logs (confirms each node received the call):

```bash
microk8s kubectl logs -l app=node-1
microk8s kubectl logs -l app=node-2
microk8s kubectl logs -l app=node-3
```

---

### Step 7 — Observations & Extensions

| Observation | What it demonstrates |
|---|---|
| Each reply carries a distinct `node_id` | Calls were routed to different physical pods/nodes |
| DNS name resolution (`node-1-svc`) | Kubernetes Service discovery for inter-pod gRPC |
| HTTP/2 + protobuf on the wire | Inspect with `tcpdump` inside a pod if desired |

**Suggested extensions for follow-up labs:**
- Switch to **server-streaming** RPC (node streams 5 heartbeats back).
- Add a **load-balancer pod** that round-robins across the three nodes.
- Introduce **failure**: `kubectl delete pod <node-2-pod>` and observe client retry/timeout behaviour.
- Add **gRPC reflection** (`reflection.Register`) so you can probe with `grpcurl`.

---

### Directory Structure (summary)

```
lab/
├── proto/
│   └── echo.proto
├── server.py
├── client.py
├── Dockerfile
├── deployments.yaml
├── services.yaml
└── client.yaml
```

This lab is self-contained, requires no external internet at runtime, and clearly demonstrates **unary gRPC RPC across three independently-scheduled nodes** within a MicroK8s cluster.

