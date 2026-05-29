# External Vault Agent Injector

This cluster uses Vault Agent Injector with an external Vault server:

```text
https://vault.devith.it.com
```

Install or upgrade only the injector in the cluster:

```bash
helm repo add hashicorp https://helm.releases.hashicorp.com
helm repo update
helm upgrade --install vault hashicorp/vault \
  -n vault --create-namespace \
  -f vault/vault-injector-values.yaml
```

Create the CA secret in every namespace where injected workloads run. The frontend currently runs in `default` and references `vault-ca`:

```bash
kubectl create secret generic vault-ca \
  --from-file=ca.crt=ca.crt \
  -n default \
  --dry-run=client -o yaml | kubectl apply -f -
```

Create the token reviewer service account and binding:

```bash
kubectl apply -f vault/vault-auth-rbac.yaml
```

Use a reviewer JWT from that service account when configuring Kubernetes auth in Vault. On Kubernetes 1.24+, you can request one directly:

```bash
TOKEN_REVIEWER_JWT=$(kubectl create token vault-auth -n kube-system)
KUBE_HOST=$(kubectl config view --raw --minify -o jsonpath={.clusters[0].cluster.server})
KUBE_CA_CERT=$(cat ca.crt)
```

Then configure Vault:

```bash
vault auth enable kubernetes
vault write auth/kubernetes/config \
  token_reviewer_jwt="$TOKEN_REVIEWER_JWT" \
  kubernetes_host="$KUBE_HOST" \
  kubernetes_ca_cert="$KUBE_CA_CERT"

vault write auth/kubernetes/role/a8s-frontend \
  bound_service_account_names=a8s-frontend \
  bound_service_account_namespaces=default \
  policies=a8s-frontend \
  ttl=24h
```

After Argo CD syncs the frontend, a working injected pod should contain:

```text
vault.hashicorp.com/agent-inject-status: injected
initContainers:
- name: vault-agent-init
```
