# demo-manifests

Helm chart for **demo-app**. Argo CD watches this repo and deploys whatever it describes.

```
Chart.yaml               chart name and version
values.yaml              the settings you change: replicas, image tag, ports, probes, resources
templates/deployment.yaml
templates/service.yaml
```

## Who changes what

| Setting | Changed by | How |
|---|---|---|
| `image.tag` | **Jenkins** | After every successful build of `cicd-pipeline` |
| `replicaCount` and everything else | **You** | Edit `values.yaml`, commit, push |

Argo CD checks this repo every minute and applies any change to the cluster.

## Preview locally (optional, needs the `helm` CLI)

```bash
helm template demo-app .                          # print the YAML Argo CD will apply
helm template demo-app . --set replicaCount=5     # try a different value without editing files
helm lint .
```
