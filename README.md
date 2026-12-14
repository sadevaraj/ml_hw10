# ml_hw10

## Build the image

```bash
docker build -t hw10 .
```

## Run the container with a bash shell

```bash
docker run -it --rm \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v "$PWD":/workspace -w /workspace \
  -v "$HOME/.kube":/root/.kube \
  --network host \
  hw10 bash
```

- `-v /var/run/docker.sock:...` lets `kind` create clusters through the host's Docker.
- `-v "$PWD":/workspace` makes the repo files available inside the container.
- `-v "$HOME/.kube":/root/.kube` keeps the kubectl config (cluster contexts) when the container is restarted.
  If a context is missing, recreate it with `kind export kubeconfig --name mlzoomcamp-2026`.
- `--network host` lets `kubectl` reach the kind cluster on `127.0.0.1`.

## Build the model image (`zoomcamp-model:2026-hw10`)

This image is not published anywhere; build it from the Homework 5 folder of the
[course repo](https://github.com/DataTalksClub/machine-learning-zoomcamp). Run
this on the host (not inside the `hw10` container):

```bash
git clone --depth 1 https://github.com/DataTalksClub/machine-learning-zoomcamp.git
cd machine-learning-zoomcamp/cohorts/2026/homework/05-deployment
docker build -t zoomcamp-model:2026-hw10 .
docker images zoomcamp-model   # verify the image exists
```

> Do **not** build `zoomcamp-model:2026-hw10` from this repo's Dockerfile. That
> image only contains the kind/kubectl tools (no model, no web server), so the
> pod starts, exits immediately and ends up in `CrashLoopBackOff`.

Images live in the Docker daemon of the machine where they were built. An image
built on your laptop is not visible in the Codespace (and vice versa). Because
the `hw10` container shares the host's Docker socket, an image built on the
Codespace host is visible from inside the container.

## Inside the container

All `kubectl` commands below use `--context kind-mlzoomcamp-2026`. Shortcut:

```bash
export C=kind-mlzoomcamp-2026
```

### Create the cluster and load the image

```bash
kind create cluster --name mlzoomcamp-2026
kubectl cluster-info --context $C
kind load docker-image zoomcamp-model:2026-hw10 --name mlzoomcamp-2026
```

### Deploy the API (Question 6)

```bash
kubectl apply -f deployment.yaml --context $C
kubectl rollout status deployment/subscription --context $C
kubectl get pods --context $C          # expect 1/1 Running
```

Test it with a port forward. Keep it running in one terminal:

```bash
kubectl port-forward deployment/subscription 9696:9696 --context $C
```

In a second terminal:

```bash
curl http://localhost:9696/health
python machine-learning-zoomcamp/cohorts/2026/homework/05-deployment/q6_test.py
```

Stop the port forward with **Ctrl+C** before the next step. Keep the pod running.

### Expose the deployment with a service (Question 7)

```bash
kubectl apply -f service.yaml --context $C
kubectl get service subscription --context $C    # TYPE ClusterIP, PORT 80/TCP
kubectl port-forward service/subscription 9696:80 --context $C
```

Test it again from a second terminal with the same `curl`/`q6_test.py` commands.

### Autoscaling (Question 8)

```bash
kubectl apply -f hpa.yaml --context $C
kubectl get hpa subscription-hpa --context $C
```

If `TARGETS` shows `<unknown>`, install metrics-server (kind does not ship it):

```bash
kubectl apply --context $C \
  -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch deployment metrics-server -n kube-system --context $C \
  --type=json -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl rollout status deployment/metrics-server -n kube-system --context $C
kubectl top pods --context $C
```

Optional load test (not graded). With the service port forward running:

```bash
# terminal B: generate load
while true; do python machine-learning-zoomcamp/cohorts/2026/homework/05-deployment/q6_test.py > /dev/null; done
# terminal C: watch replicas scale between 1 and 3
kubectl get hpa subscription-hpa --watch --context $C
```

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| `docker: executable file not found` | Docker CLI missing in the container | Rebuild `hw10` (the Dockerfile now includes it) |
| `ImagePullBackOff` / `pull access denied` | Image not loaded into kind | `kind load docker-image zoomcamp-model:2026-hw10 --name mlzoomcamp-2026`, then `kubectl delete pod -l app=subscription --context $C` |
| `CrashLoopBackOff`, exit code 0 | Wrong image tagged as `zoomcamp-model:2026-hw10` | Rebuild it from `05-deployment`, load it again, delete the pod |
| `context was not found` | Container restarted and lost kubeconfig | `kind export kubeconfig --name mlzoomcamp-2026` |
| `curl: (7) Failed to connect` | Port forward not running | Start `kubectl port-forward ...` in another terminal |

## Clean up

```bash
kind delete cluster --name mlzoomcamp-2026
```
