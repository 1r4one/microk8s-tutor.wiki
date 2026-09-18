## Lab (Revised): Interactive gRPC + Load-Balanced Calculation

### Key Design Change

For the **load-balanced calculation** mode, a plain `ClusterIP` Service won't work — gRPC's long-lived HTTP/2 connection sticks to a single pod. The correct approach is a **headless Service** (`clusterIP: None`) combined with client-side `round_robin` using the `dns:///` resolver. This causes DNS to return all three pod IPs and gRPC to rotate across them.

---

### Step 1 — Updated Proto (supports both modes)

`proto/echo.proto`:

```protobuf
syntax = "proto3";

package echo;

service EchoService {
  // Mode A: interactive echo
  rpc SayHello (HelloRequest) returns (HelloReply);

  // Mode B: calculation
  rpc Calculate (CalcRequest) returns (CalcReply);
}

message HelloRequest {
  string client_id = 1;
  string message   = 2;
}

message HelloReply {
  string node_id   = 1;
  string message   = 2;
}

message CalcRequest {
  double a      = 1;
  double b      = 2;
  string op     = 3;   // "add", "sub", "mul", "div"
}

message CalcReply {
  double result  = 1;
  string node_id = 2;
}
```

Generate stubs (same as before):

```bash
python -m grpc_tools.protoc -Iproto --python_out=. --grpc_python_out=. proto/echo.proto
```

---

### Step 2 — Updated Server

`server.py`:

```python
import os
import sys
import grpc
from concurrent import futures
import echo_pb2
import echo_pb2_grpc

class EchoServicer(echo_pb2_grpc.EchoServiceServicer):
    def SayHello(self, request, context):
        node_id = os.environ.get("NODE_ID", "unknown")
        print(f"[{node_id}] Echo: {request.message}")
        return echo_pb2.HelloReply(
            node_id=node_id,
            message=f"Echo from {node_id}: {request.message}"
        )

    def Calculate(self, request, context):
        node_id = os.environ.get("NODE_ID", "unknown")
        a, b, op = request.a, request.b, request.op
        if op == "add":
            result = a + b
        elif op == "sub":
            result = a - b
        elif op == "mul":
            result = a * b
        elif op == "div":
            if b == 0:
                context.abort(grpc.StatusCode.INVALID_ARGUMENT, "Division by zero")
            result = a / b
        else:
            context.abort(grpc.StatusCode.UNIMPLEMENTED, f"Unknown op: {op}")
        print(f"[{node_id}] Calc: {a} {op} {b} = {result}")
        return echo_pb2.CalcReply(result=result, node_id=node_id)

def serve(node_id: str):
    server = grpc.server(futures.ThreadPoolExecutor(max_workers=10))
    echo_pb2_grpc.add_EchoServiceServicer_to_server(EchoServicer(), server)
    server.add_insecure_port("[::]:50051")
    server.start()
    print(f"gRPC server '{node_id}' listening on :50051")
    server.wait_for_termination()

if __name__ == "__main__":
    serve(sys.argv[1] if len(sys.argv) > 1 else "node-1")
```

---

### Step 3A — Interactive Client (Mode A)

The student types a message at the terminal; the client sends it to a **specific node** and prints the reply.

`client_interactive.py`:

```python
import grpc
import echo_pb2
import echo_pb2_grpc

def main():
    node = input("Target node [node-1-svc / node-2-svc / node-3-svc]: ").strip() or "node-1-svc"
    target = f"{node}:50051"
    print(f"Connected to {target}. Type a message and press Enter. (Ctrl-D to quit)\n")

    with grpc.insecure_channel(target) as channel:
        stub = echo_pb2_grpc.EchoServiceStub(channel)
        while True:
            try:
                msg = input("You > ")
            except EOFError:
                break
            if not msg.strip():
                continue
            reply = stub.SayHello(echo_pb2.HelloRequest(client_id="student", message=msg))
            print(f"{reply.node_id} > {reply.message}\n")

if __name__ == "__main__":
    main()
```

---

### Step 3B — Load-Balanced Calculation Client (Mode B)

Uses a **headless Service** + `dns:///` + `round_robin` so each RPC is sent to a different pod.

`client_calc.py`:

```python
import grpc
import echo_pb2
import echo_pb2_grpc

# Headless service name (see services.yaml below)
HEADLESS_SVC = "echo-headless"
TARGET = f"dns:///{HEADLESS_SVC}.default.svc.cluster.local:50051"

def create_channel():
    options = [
        ("grpc.service_config", '{"loadBalancingConfig":[{"round_robin":{}}]}'),
        ("grpc.lb_policy_name", "round_robin"),
        ("grpc.enable_retries", 1),
    ]
    return grpc.insecure_channel(TARGET, options=options)

def main():
    print("=== Load-Balanced Calculator ===")
    print("Type an expression like:  3 add 5")
    print("Operations: add, sub, mul, div")
    print("(Ctrl-D to quit)\n")

    channel = create_channel()
    stub = echo_pb2_grpc.EchoServiceStub(channel)

    while True:
        try:
            line = input("Calc > ")
        except EOFError:
            break
        parts = line.split()
        if len(parts) != 3:
            print("  Usage: <num> <op> <num>\n")
            continue
        try:
            a, op, b = float(parts[0]), parts[1], float(parts[2])
        except ValueError:
            print("  Invalid number.\n")
            continue

        reply = stub.Calculate(echo_pb2.CalcRequest(a=a, b=b, op=op))
        print(f"  {a} {op} {b} = {reply.result}  (served by {reply.node_id})\n")

    channel.close()

if __name__ == "__main__":
    main()
```

> **Why this works:** The headless Service has no ClusterIP, so Kubernetes DNS returns three individual pod IPs. The `dns:///` resolver picks them all up, and `round_robin` rotates each RPC across them.

---

### Step 4 — Dockerfile (unchanged, just supports both clients)

```dockerfile
FROM python:3.11-slim

RUN pip install --no-cache-dir grpcio grpcio-tools

COPY . /app
WORKDIR /app

RUN python -m grpc_tools.protoc -Iproto --python_out=. --grpc_python_out=. proto/echo.proto

CMD ["python", "server.py", "node-1"]
```

Build and import:

```bash
docker build -t grpc-echo:latest .
microk8s ctr images import <(docker save grpc-echo:latest)
```

---

### Step 5 — Kubernetes Manifests

#### 5a. Deployments (same as before, all share label `app: echo`)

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
      app: echo
  template:
    metadata:
      labels:
        app: echo
        node-id: node-1
    spec:
      containers:
      - name: server
        image: grpc-echo:latest
        args: ["node-1"]
        env:
        - name: NODE_ID
          value: "node-1"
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
      app: echo
  template:
    metadata:
      labels:
        app: echo
        node-id: node-2
    spec:
      containers:
      - name: server
        image: grpc-echo:latest
        args: ["node-2"]
        env:
        - name: NODE_ID
          value: "node-2"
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
      app: echo
  template:
    metadata:
      labels:
        app: echo
        node-id: node-3
    spec:
      containers:
      - name: server
        image: grpc-echo:latest
        args: ["node-3"]
        env:
        - name: NODE_ID
          value: "node-3"
        ports:
        - containerPort: 50051
```

#### 5b. Services (two types)

`services.yaml`:

```yaml
# --- Named services for Mode A (target a specific node) ---
apiVersion: v1
kind: Service
metadata:
  name: node-1-svc
spec:
  selector:
    node-id: node-1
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
    node-id: node-2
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
    node-id: node-3
  ports:
  - port: 50051
    targetPort: 50051
---
# --- Headless service for Mode B (client-side round-robin) ---
apiVersion: v1
kind: Service
metadata:
  name: echo-headless
spec:
  clusterIP: None          # ← makes it headless
  selector:
    app: echo
  ports:
  - port: 50051
    targetPort: 50051
```

#### 5c. Interactive Client Pods

`clients.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: client-interactive
spec:
  containers:
  - name: client
    image: grpc-echo:latest
    command: ["python", "client_interactive.py"]
    stdin: true              # ← enables interactive input
    tty: true                # ← allocates a pseudo-terminal
  restartPolicy: Never
---
apiVersion: v1
kind: Pod
metadata:
  name: client-calc
spec:
  containers:
  - name: client
    image: grpc-echo:latest
    command: ["python", "client_calc.py"]
    stdin: true
    tty: true
  restartPolicy: Never
```

---

### Step 6 — Deploy & Run

```bash
microk8s kubectl apply -f deployments.yaml
microk8s kubectl apply -f services.yaml
microk8s kubectl apply -f clients.yaml
```

Wait for pods to be ready, then attach:

```bash
# Mode A: Interactive echo
microk8s kubectl exec -it client-interactive -- sh
# (the python script is already running; just type)

# Mode B: Load-balanced calculator
microk8s kubectl exec -it client-calc -- sh
```

Or, if the pod's entrypoint already runs the script (because `stdin: true, tty: true`), you can simply:

```bash
microk8s kubectl attach -it client-interactive
microk8s kubectl attach -it client-calc
```

#### Expected session (Mode A)

```
Target node [node-1-svc / node-2-svc / node-3-svc]: node-2-svc
Connected to node-2-svc:50051. Type a message and press Enter.

You > Hello from my laptop!
node-2 > Echo from node-2: Hello from my laptop!

You > gRPC works!
node-2 > Echo from node-2: gRPC works!
```

#### Expected session (Mode B)

```
=== Load-Balanced Calculator ===
Type an expression like:  3 add 5
Operations: add, sub, mul, div

Calc > 10 add 7
  10.0 add 7.0 = 17.0  (served by node-1)

Calc > 20 div 4
  20.0 div 4.0 = 5.0  (served by node-3)

Calc > 6 mul 7
  6.0 mul 7.0 = 42.0  (served by node-2)
```

Notice the `served by` field rotates — that's the `round_robin` policy distributing RPCs across the three pods.

---

### Step 7 — Verify Distribution

```bash
microk8s kubectl logs -l app=echo --prefix
```

You should see requests spread across all three node IDs.

---

### Step 8 — Failure Drill (optional extension)

```bash
# Kill one node's pod
microk8s kubectl delete pod -l node-id=node-2

# Send more calculations — gRPC round_robin should skip the dead endpoint
# and route only to node-1 and node-3.

# Recreate
microk8s kubectl apply -f deployments.yaml   # node-2 comes back
```

---

### Summary of Changes from Original Lab

| Aspect | Original | Revised |
|---|---|---|
| Client input | Hard-coded list of nodes | `input()` — student types freely |
| RPC types | `SayHello` only | `SayHello` + `Calculate` |
| Load balancing | None (each node has own Service) | Headless Service + `dns:///` + `round_robin` |
| Pod spec | `restartPolicy: Never` | Added `stdin: true, tty: true` for interactivity |
| Services | 3 × ClusterIP | 3 × ClusterIP (named) + 1 × Headless (for LB) |

---

### Directory Structure

```
lab/
├── proto/
│   └── echo.proto
├── server.py
├── client_interactive.py
├── client_calc.py
├── Dockerfile
├── deployments.yaml
├── services.yaml
└── clients.yaml
```

