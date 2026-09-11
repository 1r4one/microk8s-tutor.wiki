Your two-node cluster is enough to demonstrate **Kubernetes Service load balancing**:

```text
Browser
   |
   | http://<node-ip>:30080
   v
MicroK8s NodePort Service
   |
   +--> nginx pod on mk8s1
   |
   +--> nginx pod on mk8s2
```

This is **not HA control-plane setup**—two nodes are insufficient for MicroK8s datastore quorum—but it is enough to run two application replicas and distribute traffic between them.

A Kubernetes `Service` selects matching Pods and load-balances requests across them. A `NodePort` makes the same port available on every node, forwarding traffic to ready Pods. <citation src="2,3"></citation>

## 1. Deploy two identifiable NGINX replicas

Run these commands on `mk8s1`:

```bash
multipass exec mk8s1 -- bash -c 'cat > /tmp/nginx-demo.yaml <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-demo
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-demo
  template:
    metadata:
      labels:
        app: nginx-demo
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
          - weight: 100
            podAffinityTerm:
              topologyKey: kubernetes.io/hostname
              labelSelector:
                matchLabels:
                  app: nginx-demo
      containers:
      - name: nginx
        image: nginx:stable
        command:
        - /bin/sh
        - -c
        - |
          echo "<html><body><h1>NGINX response</h1><p>Pod: \$HOSTNAME</p><p>Node: \$(cat /etc/hostname)</p></body></html>" > /usr/share/nginx/html/index.html
          exec nginx -g "daemon off;"
        ports:
        - containerPort: 80

---
apiVersion: v1
kind: Service
metadata:
  name: nginx-demo
spec:
  type: NodePort
  selector:
    app: nginx-demo
  ports:
  - name: http
    port: 80
    targetPort: 80
    nodePort: 30080
EOF

microk8s kubectl apply -f /tmp/nginx-demo.yaml'
```

The `nodePort: 30080` setting gives you a predictable browser URL. NodePorts normally use the `30000–32767` range. <citation src="2"></citation>

## 2. Verify the Pods and Service

```bash
multipass exec mk8s1 -- microk8s kubectl get pods -o wide
```

You ideally want to see one Pod on each node:

```text
NAME                          READY   STATUS    NODE
nginx-demo-xxxxxxxxxx-aaaaa   1/1     Running   mk8s1
nginx-demo-xxxxxxxxxx-bbbbb   1/1     Running   mk8s2
```

The anti-affinity rule asks Kubernetes to prefer placing the two replicas on different nodes. Because it is a preference rather than a strict requirement, both Pods could still land on one node if resources are insufficient.

Check the Service:

```bash
multipass exec mk8s1 -- microk8s kubectl get service nginx-demo
```

Expected output:

```text
NAME         TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)
nginx-demo   NodePort   10.152.x.x      <none>        80:30080/TCP
```

Check that both Pods are Service endpoints:

```bash
multipass exec mk8s1 -- microk8s kubectl get endpoints nginx-demo
```

You should see two Pod IPs on port `80`.

## 3. Get the Multipass node IPs

From your host:

```bash
multipass info mk8s1
multipass info mk8s2
```

Your node addresses are:

```text
mk8s1: 10.255.133.20
mk8s2: 10.255.133.13
```

## 4. Test from the terminal

From the host computer, run:

```bash
for i in {1..10}; do
  curl -s http://10.255.133.20:30080
  echo
done
```

You can also test the second node:

```bash
curl http://10.255.133.13:30080
```

Both node IPs should expose the same Service. Kubernetes forwards requests to one of the ready NGINX Pods, even if the selected Pod is running on the other node.

The responses should identify the selected Pod:

```html
<h1>NGINX response</h1>
<p>Pod: nginx-demo-xxxxxxxxxx-aaaaa</p>
<p>Node: nginx-demo-xxxxxxxxxx-aaaaa</p>
```

The hostname usually identifies the Pod. To verify the actual node hosting each Pod, use:

```bash
multipass exec mk8s1 -- microk8s kubectl get pods -o wide
```

## 5. Test with a browser

Open either of these addresses in your browser:

```text
http://10.255.133.20:30080
```

or:

```text
http://10.255.133.13:30080
```

Refresh the page several times. You may see different Pod names.

Browsers often reuse an HTTP connection, so page refreshes do not always make the change obvious. A better demonstration is to open two browser tabs, or use the terminal loop:

```bash
for i in {1..20}; do
  curl -s http://10.255.133.20:30080 | grep -E "Pod:|Node:"
done
```

## 6. Demonstrate failover

Find which Pod is running on `mk8s2`:

```bash
multipass exec mk8s1 -- microk8s kubectl get pods -o wide
```

Stop the second VM:

```bash
multipass stop mk8s2
```

Wait a few seconds, then refresh:

```text
http://10.255.133.20:30080
```

The Service should continue responding through the remaining ready Pod on `mk8s1`. Check the cluster:

```bash
multipass exec mk8s1 -- microk8s kubectl get nodes
multipass exec mk8s1 -- microk8s kubectl get pods -o wide
```

Start the VM again:

```bash
multipass start mk8s2
```

Then wait for it to return:

```bash
multipass exec mk8s1 -- microk8s kubectl get nodes
```

One important detail: after stopping `mk8s2`, the NodePort on `10.255.133.13` may no longer be reachable because that node itself is offline. Test through the surviving node, `10.255.133.20`.

To clean up:

```bash
multipass exec mk8s1 -- microk8s kubectl delete -f /tmp/nginx-demo.yaml
```

