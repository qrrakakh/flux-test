# About this repo
Following: https://qiita.com/nekia/items/b11767f0e5dece3ffe4f

# Basic concepts
```mermaid
flowchart TD
    Git[(Git Repository)] -->|pull| GR[GitRepository]
    OCI[(OCI Registry)] -->|pull| OR[OCIRepository]

    subgraph SC[source-controller]
        GR --> A[Artifact<br/>tar.gz + revision + digest]
        OR --> A
    end

    A -->|Reference in sourceRef| KS[Kustomization]

    subgraph KC[kustomize-controller]
        KS --> F[Get Artifact, and verify its digest]
        F --> B[kustomize build]
        B --> S[postBuild: replace variabled]
        S --> V[server-side apply dry-run]
        V --> AP[Server-Side Apply]
        AP --> P[Prune]
        P --> H[Health check]
    end

    AP -->|Create/ Update| R[Cluster Resources]
    P -->|Delete| R
    H -.->|Reconceile| R
```



# Create cluster
```bash
$ kind create cluster --config ./kind-config.yaml
```

# Install flux
https://fluxcd.io/flux/installation/bootstrap/github/

```bash
$ brew install fluxcd/tap/flux

$ kubectl get nodes
NAME                 STATUS   ROLES           AGE     VERSION
kind-control-plane   Ready    control-plane   5m18s   v1.32.2
kind-worker          Ready    <none>          5m9s    v1.32.2

$ flux install --context=kind-kind

$ kubectl get pod -n flux-system
NAME                                       READY   STATUS    RESTARTS   AGE
helm-controller-6df68f5bfb-vtvgm           1/1     Running   0          38s
kustomize-controller-77f46867d7-lk7gz      1/1     Running   0          38s
notification-controller-5cfcff6856-tpzch   1/1     Running   0          38s
source-controller-9479785b8-99995          1/1     Running   0          38s
$ kubectl api-resources | grep api
customresourcedefinitions           crd,crds     apiextensions.k8s.io/v1             false        CustomResourceDefinition
apiservices                                      apiregistration.k8s.io/v1           false        APIService
flowschemas                                      flowcontrol.apiserver.k8s.io/v1     false        FlowSchema
prioritylevelconfigurations                      flowcontrol.apiserver.k8s.io/v1     false        PriorityLevelConfiguration
```

# Direct deploy from GitRepo
`./cluster/demo/app.yaml`
```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: sp-podinfo-git
  namespace: flux-system
spec:
  interval: 1m0s
  ref:
    #tag: 7.0.0
    branch: master
  url: https://github.com/stefanprodan/podinfo

---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: app-podinfo
  namespace: flux-system
spec:
  interval: 1m0s
  path: ./kustomize
  prune: true
  sourceRef:
    kind: GitRepository
    name: sp-podinfo-git
  targetNamespace: flux-system
```

```
$ kubectl apply -f cluster/demo/app.yaml
gitrepository.source.toolkit.fluxcd.io/sp-podinfo-git created
kustomization.kustomize.toolkit.fluxcd.io/app-podinfo created

$ kubectl get gitrepo -n flux-system
NAME             URL                                       AGE   READY   STATUS
sp-podinfo-git   https://github.com/stefanprodan/podinfo   24s   True    stored artifact for revision 'master@sha1:8d518d18f69df320d0ef90f6f668aa7c2a6586ba'

$ kubectl get ks -n flux-system
NAME          AGE   READY   STATUS
app-podinfo   30s   True    Applied revision: master@sha1:8d518d18f69df320d0ef90f6f668aa7c2a6586ba

$ kubectl get pod -n flux-system
NAME                                       READY   STATUS    RESTARTS   AGE
helm-controller-6df68f5bfb-vtvgm           1/1     Running   0          4m28s
kustomize-controller-77f46867d7-lk7gz      1/1     Running   0          4m28s
notification-controller-5cfcff6856-tpzch   1/1     Running   0          4m28s
podinfo-7f9bd7d8bc-5hdhk                   1/1     Running   0          33s
podinfo-7f9bd7d8bc-g22dc                   1/1     Running   0          18s
source-controller-9479785b8-99995          1/1     Running   0          4m28s

$ kubectl port-forward -n flux-system svc/podinfo 9898:9898
```

# Deploy loading manifests from OCIRepo
`./cluster/demo/sync.yaml`
```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: OCIRepository
metadata:
  name: demo-podinfo-ocirepo
  namespace: flux-system
spec:
  interval: 1m0s
  provider: generic
  ref:
    tag: latest
  url: oci://ghcr.io/qrrakakh/manifests/podinfo
---
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: podinfo-ks
  namespace: flux-system
spec:
  interval: 1m0s
  path: ./
  prune: true
  sourceRef:
    kind: OCIRepository
    name: demo-podinfo-ocirepo
    namespace: flux-system
```


```
$ kubectl apply -f cluster/demo/sync.yaml
ocirepository.source.toolkit.fluxcd.io/demo-podinfo-ocirepo created
kustomization.kustomize.toolkit.fluxcd.io/podinfo-ks created

$ kubectl get ocirepo -n flux-system
NAME                   URL                                        READY   STATUS                                                                                                        AGE
demo-podinfo-ocirepo   oci://ghcr.io/qrrakakh/manifests/podinfo   True    stored artifact for digest 'latest@sha256:82c370c2eb61c5f0b7f3a05f93cf9f9186d68c42ae32a07c9f573d175d906f8a'   10s

$ kubectl get ks -n flux-system
NAME          AGE   READY   STATUS
app-podinfo   14s   True    Applied revision: master@sha1:8d518d18f69df320d0ef90f6f668aa7c2a6586ba
podinfo-ks    16s   True    Applied revision: latest@sha256:82c370c2eb61c5f0b7f3a05f93cf9f9186d68c42ae32a07c9f573d175d906f8a

$ kubectl get gitrepo -n flux-system
NAME             URL                                       AGE   READY   STATUS
sp-podinfo-git   https://github.com/stefanprodan/podinfo   23s   True    stored artifact for revision 'master@sha1:8d518d18f69df320d0ef90f6f668aa7c2a6586ba'

$ kubectl get pod -A
NAMESPACE            NAME                                         READY   STATUS    RESTARTS   AGE
flux-system          helm-controller-6df68f5bfb-vtvgm             1/1     Running   0          31m
flux-system          kustomize-controller-77f46867d7-lk7gz        1/1     Running   0          31m
flux-system          notification-controller-5cfcff6856-tpzch     1/1     Running   0          31m
flux-system          podinfo-7f9bd7d8bc-4b5mw                     0/1     Running   0          8s
flux-system          podinfo-7f9bd7d8bc-hbcn7                     1/1     Running   0          23s
flux-system          source-controller-9479785b8-99995            1/1     Running   0          31m
kube-system          coredns-7d764666f9-pncl7                     1/1     Running   0          33m
kube-system          coredns-7d764666f9-zw8ds                     1/1     Running   0          33m
kube-system          etcd-kind-control-plane                      1/1     Running   0          33m
kube-system          kindnet-rmgdr                                1/1     Running   0          33m
kube-system          kindnet-z45rh                                1/1     Running   0          33m
kube-system          kube-apiserver-kind-control-plane            1/1     Running   0          33m
kube-system          kube-controller-manager-kind-control-plane   1/1     Running   0          33m
kube-system          kube-proxy-przwn                             1/1     Running   0          33m
kube-system          kube-proxy-tkn8j                             1/1     Running   0          33m
kube-system          kube-scheduler-kind-control-plane            1/1     Running   0          33m
local-path-storage   local-path-provisioner-5c85ddd7fc-cdrhv      1/1     Running   0          33m

$ kubectl get pod -n flux-system
NAME                                       READY   STATUS    RESTARTS   AGE
helm-controller-6df68f5bfb-vtvgm           1/1     Running   0          31m
kustomize-controller-77f46867d7-lk7gz      1/1     Running   0          31m
notification-controller-5cfcff6856-tpzch   1/1     Running   0          31m
podinfo-7f9bd7d8bc-4b5mw                   1/1     Running   0          15s
podinfo-7f9bd7d8bc-hbcn7                   1/1     Running   0          30s
source-controller-9479785b8-99995          1/1     Running   0          31m
```

## Updating manifests
```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: sp-podinfo-git
  namespace: flux-system
spec:
  interval: 1m0s
  ref:
    tag: 7.0.0
    #branch: master
  url: https://github.com/stefanprodan/podinfo
```

```
$ git add cluster/demo/app.yaml

$ git commit -m "Change app version to 7.0.0"
[master 6222116] Change app version to 7.0.0
 1 file changed, 2 insertions(+), 2 deletions(-)

$ git push origin master
Enumerating objects: 9, done.
Counting objects: 100% (9/9), done.
Delta compression using up to 10 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (5/5), 446 bytes | 446.00 KiB/s, done.
Total 5 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
To https://github.com/qrrakakh/flux-test.git
   075aeb8..6222116  master -> master

...

$ kubectl get ks -n flux-system
NAME          AGE    READY   STATUS
app-podinfo   3m6s   True    Applied revision: 7.0.0@sha1:8f30e3ad3bf6e7b49dff35cf5e00bc0fa83233a0
podinfo-ks    3m8s   True    Applied revision: latest@sha256:36b4ef51615e59afe54bf99533fb689ed104e57aadcc59bb5a0dfbbac7b97193
```

## Tracing the resouce
```
$ flux trace deploy -n flux-system podinfo

Object:          Deployment/podinfo
Namespace:       flux-system
Status:          Managed by Flux
---
Kustomization:   app-podinfo
Namespace:       flux-system
Target:          flux-system
Path:            ./kustomize
Revision:        7.0.0@sha1:8f30e3ad3bf6e7b49dff35cf5e00bc0fa83233a0
Status:          Last reconciled at 2026-12-29 19:26:30 +0900 JST
Message:         Applied revision: 7.0.0@sha1:8f30e3ad3bf6e7b49dff35cf5e00bc0fa83233a0
---
GitRepository:   sp-podinfo-git
Namespace:       flux-system
URL:             https://github.com/stefanprodan/podinfo
Tag:             7.0.0
Revision:        7.0.0@sha1:8f30e3ad3bf6e7b49dff35cf5e00bc0fa83233a0
Status:          Last reconciled at 2026-12-29 19:01:34 +0900 JST
Message:         stored artifact for revision '7.0.0@sha1:8f30e3ad3bf6e7b49dff35cf5e00bc0fa83233a0'

$ kubectl get gitrepo -n flux-system sp-podinfo-git -o jsonpath='{.metadata.labels}' | jq
{
  "kustomize.toolkit.fluxcd.io/name": "podinfo-ks",
  "kustomize.toolkit.fluxcd.io/namespace": "flux-system"
}

$ kubectl get ks -n flux-system podinfo-ks -o jsonpath='{.spec}' | jq
{
  "force": false,
  "interval": "1m0s",
  "path": "./",
  "prune": true,
  "sourceRef": {
    "kind": "OCIRepository",
    "name": "demo-podinfo-ocirepo",
    "namespace": "flux-system"
  }
}

$ kubectl get ocirepo -n flux-system demo-podinfo-ocirepo -o jsonpath='{.spec}' | jq
{
  "interval": "1m0s",
  "provider": "generic",
  "ref": {
    "tag": "latest"
  },
  "url": "oci://ghcr.io/qrrakakh/manifests/podinfo"
}

$ kubectl get ocirepo -n flux-system demo-podinfo-ocirepo -o jsonpath='{.status.artifact}' | jq
{
  "digest": "sha256:e1948f9cc5afd1c16d5f335f6ab03e16c20529d7f5a8c1a345eb6598c6b7d136",
  "lastUpdateTime": "2026-12-29T10:01:33Z",
  "metadata": {
    "org.opencontainers.image.created": "2026-12-29T10:01:14Z",
    "org.opencontainers.image.revision": "master/6222116dccfa5e95e57a517bd4b8a656d5ce21ad",
    "org.opencontainers.image.source": "https://github.com/qrrakakh/flux-test"
  },
  "path": "ocirepository/flux-system/demo-podinfo-ocirepo/sha256:36b4ef51615e59afe54bf99533fb689ed104e57aadcc59bb5a0dfbbac7b97193.tar.gz",
  "revision": "latest@sha256:36b4ef51615e59afe54bf99533fb689ed104e57aadcc59bb5a0dfbbac7b97193",
  "size": 472,
  "url": "http://source-controller.flux-system.svc.cluster.local./ocirepository/flux-system/demo-podinfo-ocirepo/sha256:36b4ef51615e59afe54bf99533fb689ed104e57aadcc59bb5a0dfbbac7b97193.tar.gz"
}
```

# Misc.
## API Change
https://kubespec.dev/flux/v0.40.0/source.toolkit.fluxcd.io/v1beta2/GitRepository
