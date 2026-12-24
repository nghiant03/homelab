# AGENTS.md

## Repository & GitOps Flow

Kubernetes GitOps homelab repo (k3s): plain YAML manifests and Flux `HelmRelease`/`HelmRepository`/`OCIRepository` CRs organized as Kustomize roots under `platforms/` and `apps/`. No build/lint scripts.

- **Nodes:** 2-node k3s cluster — `k3s-s01` (bare-metal control plane, tainted `node-role.kubernetes.io/control-plane=true:NoSchedule` with memory eviction guards) runs core stateful/ingress workloads (`forgejo`, `syncthing`, `woodpecker-ci-server`, `traefik`, and tailnet proxies via `ProxyClass` `control-plane`); `k3s-w01` (worker) runs remaining platform/app workloads and CI agents (`woodpecker-ci-agent`, `build-cache`).
- **Flux reconciliation:** `platforms/flux-system/gotk-sync.yaml` (generated — do not hand-edit) tracks `ssh://git@forgejo-ssh.forgejo.svc.cluster.local:22/nghiant03/homelab.git` (`main`, 1m). Kustomization `flux-system` applies `./platforms` (`prune: true`, 10m); `platforms/app-kustomization.yaml` applies `./apps` (`dependsOn: flux-system`).
- **HelmRelease drift:** `helm-controller` skips when chart version + values digest are in-sync; deleting a Helm-managed object out-of-band does not self-heal until a value changes. Plain YAML under `kustomize-controller` self-heals.

## Layout

Each immediate subdirectory under `platforms/` and `apps/` is a standalone Kustomize root with its own `kustomization.yaml` and must be registered in the parent `kustomization.yaml`.

### platforms/

- `flux-system/` — Generated Flux bootstrap (`gotk-components.yaml` is large; avoid broad search/replace).
- `tailscale-operator/` — Tailscale k8s operator, `tailscale` `IngressClass`, and `proxy-class.yaml` (`ProxyClass` `control-plane` scheduling proxies onto `k3s-s01`). Proxy tags: `tag:k3s`, operator: `tag:k3s-operator`.
- `traefik/` — Configures k3s's built-in Traefik (`HelmChartConfig` publishing `kube-system/tailnet-traefik`, internal `ssh` entrypoint on port 22, scheduled on `k3s-s01`) and the `tailnet-traefik` LoadBalancer Service (ports 80/443/22).
- `forgejo/` — OCI `HelmRelease` (`oci://code.forgejo.org/forgejo-helm/forgejo`), SQLite on 20Gi `local-path` PVC on `k3s-s01`. HTTPS at `forgejo.home.arpa`; SSH rides Traefik's `ssh` entrypoint (`ingress-tcp.yaml`); Flux uses in-cluster `forgejo-ssh.forgejo.svc.cluster.local:22`. Mounts `homelab-trust` CA bundle.
- `woodpecker-ci/` — OCI `HelmRelease`. Server on `k3s-s01` (Forgejo OAuth: in-cluster HTTP URL + `https://forgejo.home.arpa` browser redirect; UI at `woodpecker-ci.home.arpa`). Agents + Kubernetes step pods + 10Gi `build-cache` PVC run on `k3s-w01`.
- `kyverno/` — Admission policy engine. `MutatingPolicy` `inject-ca` (CEL `ApplyConfiguration`) injects `homelab-trust` CA mounts (`/etc/ssl/certs/ca-certificates.crt` and `/etc/docker/certs.d/forgejo.home.arpa/ca.crt`) on Pod CREATE in `woodpecker-ci` and `renovate`. Critical infrastructure: a down Kyverno blocks pod scheduling cluster-wide.
- `renovate/` — Self-hosted CronJob targeting Forgejo (`https://forgejo.home.arpa/api/v1`, autodiscover `nghiant03/*`). Debug with `kubectl -n renovate create job --from=cronjob/renovate <name>`.
- `cert-manager/` & `trust-manager/` — Internal root CA backing `ClusterIssuer` `homelab-ca` (10y root, 90d leaf) and cluster-wide `homelab-trust` CA ConfigMap bundle (`namespaceSelector: {}`).
- `external-dns/` — RFC2136 sync against Technitium (`100.90.10.86`) for `home.arpa` (`--policy=sync`, prefix `external-dns-`, owner `homelab`, AXFR enabled). Use `external-dns.kubernetes.io/` annotations (legacy `alpha` prefix is ignored).
- `coredns/` — `coredns-custom` ConfigMap in `kube-system` forwarding `home.arpa` to `100.90.10.86` with `force_tcp` (do not use `prefer_tcp`; it crashloops CoreDNS).
- `cloudflared/` — 2-replica Cloudflare Tunnel connector (routes managed in Cloudflare dashboard).
- `kuberay-operator/` — Helm-based Ray operator.
- `headlamp/` — Dashboard in `kube-system` (`headlamp.home.arpa`, Flux plugin via initContainer). Keep runtime token automount enabled on the unprivileged `headlamp` ServiceAccount (`rest.InClusterConfig()` requires it).

### apps/

- `homepage/` — Dashboard at `homepage.home.arpa`; discovers web UIs via `gethomepage.dev/*` Ingress annotations (groups: `Apps`, `Platform`, `Kubernetes`, `Network`). Override `--bg-color` for background styling.
- `syncthing/` — Always-on sync hub on `k3s-s01` (`syncthing.home.arpa` GUI; raw TCP/QUIC 22000 on separate `tailnet-syncthing` LoadBalancer published as `syncthing-sync.home.arpa`). Keep the two hostnames distinct.
- `ophanim/` — Web app deployed on `k3s-w01` from `forgejo.home.arpa/nghiant03/ophanim`, reachable via `cloudflared` (`NetworkPolicy`-restricted).

## Commands

```sh
kustomize build platforms          # or: kubectl kustomize <dir>
kustomize build apps
kustomize build platforms/forgejo
```

This validates Kustomize rendering only; it does not validate HelmRelease values against upstream charts.

## Secrets & SOPS

- `.sops.yaml` encrypts only `data`/`stringData` fields with age; Flux decrypts cluster-side.
- Never replace `ENC[...]` values with plaintext; edit encrypted manifests via `sops <file>`. Keep sensitive values out of unencrypted fields.

## Conventions & Networking

- Resource names match the directory/component name; selectors use `app.kubernetes.io/name: <name>` (except Tailscale operator: `app: operator`). Tailnet LoadBalancer Services use `tailnet-<component>` (renaming recreates the proxy). Keep the `build-cache` PVC name intact.
- Dedicated namespace per component, except `headlamp`, `coredns`, and `traefik` config (`kube-system`).
- Pin explicit image tags (except Headlamp `latest`). Preserve local indentation style (2- vs 4-space).
- **Ingress:** Tailnet is treated as LAN; **no `*.ts.net` URLs in user-facing paths**. HTTP apps use `ingressClassName: traefik` + `*.home.arpa` + `cert-manager.io/cluster-issuer: homelab-ca`. Raw-TCP services use `type: LoadBalancer`, `loadBalancerClass: tailscale`, `tailscale.com/hostname`, and `external-dns.kubernetes.io/hostname` (Forgejo SSH port 22 rides shared `tailnet-traefik` instead).

## Gotchas

- Removing a component requires deleting its directory AND its parent `kustomization.yaml` entry so Flux prunes it.
- First apply of `cert-manager/bootstrap.yaml` races CRD installation and transiently errors until Flux retries.
- JSON Patch `add` on an existing `env` array replaces it; append with `/env/-`. A wiped `RENOVATE_CONFIG_FILE` causes Renovate to default to GitHub.
- `woodpecker-ci` and `renovate` pods rely on Kyverno `inject-ca` for internal CA trust.

## Adding a Component

1. Create a directory under `apps/` or `platforms/` with `kustomization.yaml` (and `namespace.yaml` if needed) and register it in the parent `kustomization.yaml`.
2. Encrypt any sensitive manifests with SOPS before committing.
3. For Helm charts, use `HelmRepository`/`OCIRepository` + `HelmRelease` with a pinned version.
4. For web UIs, add `gethomepage.dev/*` Ingress annotations matching a Homepage layout group.
5. Validate with `kustomize build <dir>`.
