# 🚀 Production-Ready Kustomize (GitOps) — Cheat Sheet

## 🧱 Core Idea

- **Base** = reusable, environment-agnostic manifests
- **Overlays** = environment-specific customization
- **Promotion** = move versions across environments (**not** YAML rewrites)

> Standard GitOps pattern: **declarative config + Git as source of truth**.

---

## 📂 Recommended Repo Structure

```text
manifests/
├── base/              # reusable (no env-specific config)
│   ├── app/
│   └── infra/
│
├── components/        # optional reusable features
│   ├── logging/
│   └── monitoring/
│
├── overlays/          # environment customization
│   ├── dev/
│   ├── rc/
│   └── prod/
│
├── waves/             # deployment ordering
│   ├── wave1/         # infra
│   ├── wave2/         # apps
│   └── wave3/         # addons
│
└── envs/              # GitOps entry points
    ├── dev/
    ├── staging/
    └── prod/
```

---

## 🧩 Layer Responsibilities

### 1) Base (**do not customize per env**)

- Deployment, Service, ConfigMap
- Defaults only
- No env logic
- No secrets

✅ Keep base reusable across all environments.

### 2) Components (optional)

Reusable add-ons such as:

- Logging sidecars
- Monitoring agents
- Service mesh injection

### 3) Overlays (where environment changes happen)

Each environment modifies base using:

- `patches` (replicas, env vars)
- `images` (tag overrides)
- labels / suffixes

Example:

```yaml
resources:
  - ../../base/app

patches:
  - patch-replicas.yaml
  - patch-image.yaml

nameSuffix: -dev
commonLabels:
  env: dev
```

✅ Keep overlays thin and minimal.

---

## 🔁 Promotion Flow (Most Important)

**dev → rc → prod**

How it works:

- No YAML duplication
- No copy/paste manifests
- Promote by updating image tags/references only

Example tags:

- `dev`: `my-app:dev-123`
- `rc`: `my-app:rc-123`
- `prod`: `my-app:stable-123`

✅ Promotion should mean “advance version reference,” not “rewrite manifests.”

---

## 🌊 Deployment Ordering (Waves)

Common with Argo CD:

```yaml
metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "1"
```

| Wave  | Purpose               |
| ----- | --------------------- |
| wave1 | Infra (DB, Kafka)     |
| wave2 | Applications          |
| wave3 | Add-ons / integrations |

---

## 🔐 Secrets Strategy

❌ Never commit plaintext secrets to Git.

✅ Use one of:

- External Secrets Operator
- Vault / AWS Secrets Manager
- Sealed Secrets

---

## 🧠 Golden Rules

### ✅ Do this

- Separate base vs overlays
- Keep base environment-agnostic
- Use patches over duplication
- Promote via image tags
- Split infra from apps
- Use Git as single source of truth

### ❌ Avoid this

- Copy-pasting YAML across environments
- Hardcoding env values in base
- Large, messy overlays
- Manual deployments outside GitOps

---

## 🧩 Mental Model

- `base` = platform standard
- `overlay` = environment config
- `promotion` = release pipeline
- `git` = source of truth
