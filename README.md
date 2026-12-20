# QuantamSphere HRportal GitOps

Argo CD manages the cluster platform resources and each workload as separate
Applications:

- [platform](argocd/platform.yaml): namespace and Let's Encrypt ClusterIssuer
- [frontend](argocd/frontend.yaml): web frontend and public ingress
- [backend](argocd/backend.yaml): HR API
- [EVA](argocd/eva.yaml): internal AI API

Apply the files individually after connecting `kubectl` to the cluster:

```sh
kubectl apply -n argocd -f argocd/platform.yaml
kubectl apply -n argocd -f argocd/backend.yaml
kubectl apply -n argocd -f argocd/eva.yaml
kubectl apply -n argocd -f argocd/frontend.yaml
```

The Argo CD Applications also have automated sync enabled. The workload apps
can create the `qvhr` namespace themselves, but syncing the platform app first
ensures the ClusterIssuer is installed before the ingress requests a certificate.

Create the required secrets in the `qvhr` namespace before the first sync:

```sh
kubectl -n qvhr create secret generic qv-backend-secrets \
  --from-literal=database-url='postgresql://USER:PASSWORD@HOST:5432/DATABASE' \
  --from-literal=internal-service-secret='A-STRONG-SHARED-RANDOM-SECRET'

kubectl -n qvhr create secret generic qv-avabot-secrets \
  --from-literal=groq-api-key='OPTIONAL-GROQ-API-KEY'
```

The backend and EVA API read the exact same `internal-service-secret`
value from `qv-backend-secrets`. The Groq key is optional; when omitted, EVA uses its direct record
lookup fallback.

The public hostname is configured as `quntamvector.in`. Point the domain's
DNS A or CNAME record to the public address of the nginx Ingress Controller,
then wait for the `quntamvector-in-tls` certificate to become Ready.

TLS uses cert-manager and Let's Encrypt. The cluster must have both
`nginx-ingress-controller` and `cert-manager` installed.

```sh
kubectl get clusterissuer letsencrypt-prod
kubectl -n qvhr get certificate quntamvector-in-tls
kubectl -n qvhr get secret quntamvector-in-tls
```
