# Case Study: Progressive Application Migration & Modernization on Google Cloud

## Executive Summary

This case study documents a progressive, **zero-code-change** cloud modernization journey for **Cymbal Web Portal** (Cymbal Shops' legacy Apache web application), originally hosted on an AWS EC2 Linux VM (`us-east-1`).

Instead of attempting a high-risk "big bang" rewrite, the workload was evolved across three Google Cloud compute paradigms—separating infrastructure migration risk from runtime modernization:

1. **Phase 1 — Rehost (Lift & Shift):** Replicated the live AWS EC2 instance to **Google Compute Engine (GCE)** using **Migrate to Virtual Machines (M2VM)** and validated via a non-disruptive test clone.
2. **Phase 2 — Replatform (Containerize & Orchestrate):** Extracted the GCE VM filesystem with the **Migrate to Containers (`m2c`) CLI**, packaged it as a Linux system container, and deployed it to **Google Kubernetes Engine (GKE)** via Skaffold.
3. **Phase 3 — Modernize (Serverless):** Deployed the **exact same immutable container image**—with no code changes or rebuilds—to **Cloud Run** for scale-to-zero execution and managed HTTPS.

---

## Problem Statement & Modernization Goals

Legacy VM-hosted applications often carry tight OS coupling, manual patching overhead, and fixed idle compute costs. Modernizing them in a single step introduces cutover risk and delays cloud exit timelines.

| Goal | Approach Used |
| :--- | :--- |
| **Fast, low-risk AWS exit** | Continuous block-level replication via M2VM with isolated test-clone validation prior to cutover |
| **Zero source-code modification** | Package the live Apache runtime into a portable Linux system container via `m2c` |
| **Progressive operational reduction** | Step down from VM/OS management (GCE) → cluster orchestration (GKE) → fully managed serverless (Cloud Run) |
| **Artifact portability** | Build once into a container registry image and deploy across both GKE and Cloud Run |

---

## Architecture Progression

```mermaid
flowchart LR
    EC2["AWS EC2 (us-east-1)<br/>cymbal-source-vm"]
    GCE["Compute Engine (us-central1-c)<br/>cymbal-web-vm"]
    REG["Container Registry<br/>linux-system image"]
    GKE["GKE Cluster (us-central1-c)<br/>LoadBalancer (HTTP :80)"]
    CR["Cloud Run (us-central1)<br/>Managed HTTPS"]

    EC2 -->|"Phase 1: M2VM Replication"| GCE
    GCE -->|"Phase 2: m2c CLI + Skaffold"| REG
    REG -->|"kubectl deploy"| GKE
    REG -->|"Phase 3: gcloud run deploy"| CR

    style EC2 fill:#232F3E,stroke:#FF9900,color:#FFFFFF
    style GCE fill:#1A73E8,stroke:#8AB4F8,color:#FFFFFF
    style REG fill:#1A73E8,stroke:#8AB4F8,color:#FFFFFF
    style GKE fill:#0F9D58,stroke:#81C995,color:#FFFFFF
    style CR fill:#0F9D58,stroke:#81C995,color:#FFFFFF
```

### Compute Paradigm Comparison

| Dimension | Phase 1: Compute Engine (GCE) | Phase 2: Kubernetes Engine (GKE) | Phase 3: Cloud Run |
| :--- | :--- | :--- | :--- |
| **Strategy** | Lift & Shift (Rehost) | Containerize (Replatform) | Serverless (Modernize) |
| **Unit of Deployment** | Full VM (`e2-standard-2`) | Pod (`linux-system` container) | Container Revision (`1Gi` RAM) |
| **Operational Overhead** | High (OS, patching, scaling) | Medium (cluster, nodes, manifests) | Minimal (fully managed runtime) |
| **Scaling Model** | Fixed VM (manual/MIG setup) | Pod & node autoscaling | Automatic per-request, scale-to-zero |
| **Public Ingress / TLS** | Ephemeral IP + `http-server` tag (HTTP) | L4 `LoadBalancer` Service (HTTP) | Managed `.run.app` endpoint (HTTPS) |
| **Best Fit** | Immediate cloud exit / stateful legacy VMs | Multi-service orchestration & fine-grained control | Stateless HTTP workloads & spiky traffic |

---

## Prerequisites & Tooling

* **Google Cloud APIs:** Compute Engine, Migrate to Virtual Machines (M2VM), Kubernetes Engine (GKE), Cloud Run, and Container Registry / Artifact Registry.
* **Source Access:** AWS IAM credentials (`Access Key ID` and `Secret Access Key`) scoped for M2VM replication from `us-east-1`.
* **Migration Workstation / Jump-Host:** Pre-configured SSH jump-host with `gcloud`, `kubectl`, `gke-gcloud-auth-plugin`, `m2c` CLI (`m2c-cli-1.2.9`), `skaffold` (`skaffold/v4beta4` config schema), and Docker (or Cloud Build via the `cloudbuild` Skaffold profile).

---

## Phase-by-Phase Implementation

### Phase 1: Lift & Shift (AWS EC2 → Google Compute Engine)

**Objective:** Replicate the live AWS EC2 instance (`cymbal-source-vm`) into GCP with minimal disruption and validate identical application behavior before containerizing.

1. **Connected AWS Source (`cymbal-source`):** Configured M2VM in `us-central1` to authenticate against AWS `us-east-1` using IAM credentials.
2. **Configured Continuous Replication:** Added `cymbal-source-vm` to VM migrations with target GCE specs: `cymbal-web-vm`, `e2-standard-2`, `us-central1-c`, `default` VPC/subnetwork, `Migrate VM instance` host maintenance, `Automatic restart: On`, and ephemeral internal/external IPs.
3. **Provisioned & Validated Test Clone:** Once replication reached `Active (Idle)`, launched a non-disruptive test clone, attached the `http-server` network tag to permit TCP port 80 ingress, and verified the Cymbal Web Portal over its external IP.

> **Note:** Migration intentionally paused at **Test Clone** (rather than finalizing cutover) so the cloned GCE VM could serve directly as the extraction source for Phase 2 without disturbing the AWS source VM.

![M2VM Dashboard Overview](images/01-m2vm-dashboard.png)
*Migrate to Virtual Machines dashboard showing the connected AWS source and active replication.*

![M2VM Replication and Clone](images/02-m2vm-replication.png)
*Replication status at `Active (Idle)` (`us-central1`, `x86-64`) with test clone successfully completed.*

---

### Phase 2: Containerize & Orchestrate (Compute Engine → GKE)

**Objective:** Decouple the application from VM/OS lifecycle management by converting `cymbal-web-vm` into a Linux system container and deploying it to GKE.

1. **Provisioned a Standard GKE Cluster:**
   ```bash
   gcloud container clusters create cymbal-k8-cluster \
     --zone=us-central1-c \
     --num-nodes=1 \
     --image-type=ubuntu_containerd \
     --machine-type=e2-medium
   ```

2. **Customized `rsync` Extraction Filters (on the Jump-Host):** Connected via SSH to the migration jump-host, generated the default filter set (`m2c copy default-filters > filters.txt`), and removed the `/var/log/*` exclusion in [`filters.txt`](filters.txt) so Apache/application logs remained intact inside the extracted filesystem.

3. **Extracted, Analyzed, and Generated Migration Artifacts (`m2c` CLI):**
   ```bash
   # 1. Copy the live GCE VM filesystem locally
   m2c copy gcloud \
     -p <YOUR_PROJECT_ID> \
     -z us-central1-c \
     -n cymbal-web-vm \
     -o cymbal-web-vm-filesystem \
     --filters filters.txt

   # 2. Analyze the filesystem with the linux-vm-container plugin
   m2c analyze \
     -s cymbal-web-vm-filesystem \
     -p linux-vm-container \
     -o cymbal-web-vm-analysis-output

   # 3. Generate Dockerfile, Kubernetes manifests, and Skaffold config
   m2c generate \
     -i cymbal-web-vm-analysis-output \
     -o cymbal-migration-artifacts
   ```
   *(The generated artifacts from `cymbal-migration-artifacts/` are archived in this repository under [`migration-artifacts/`](migration-artifacts).)*

4. **Exposed the Workload Externally:** Appended a `LoadBalancer` Service (`cymbal-web-service`) to [`deployment_spec.yaml`](migration-artifacts/deployment_spec.yaml) (inside `cymbal-migration-artifacts/`) to route public TCP port 80 traffic to pods labeled `app: linux-system`:
   ```yaml
   apiVersion: v1
   kind: Service
   metadata:
     name: cymbal-web-service
   spec:
     selector:
       app: linux-system
     ports:
       - protocol: TCP
         port: 80
         targetPort: 80
     type: LoadBalancer
   ```

5. **Built, Pushed, and Deployed via Skaffold:**
   ```bash
   gcloud container clusters get-credentials cymbal-k8-cluster \
     --zone us-central1-c \
     --project <YOUR_PROJECT_ID>

   cd cymbal-migration-artifacts
   skaffold run -d eu.gcr.io/<YOUR_PROJECT_ID>

   # Verify external LoadBalancer IP assignment
   kubectl get services cymbal-web-service
   ```
   *(For remote builds without a local Docker daemon, [`migration-artifacts/skaffold.yaml`](migration-artifacts/skaffold.yaml) also defines a `cloudbuild` profile: `skaffold run -p cloudbuild -d eu.gcr.io/<YOUR_PROJECT_ID>`.)*

#### How the Generated System Container Works

Rather than running a full VM kernel or `systemd`, [`migration-artifacts/Dockerfile`](migration-artifacts/Dockerfile) builds a `FROM scratch` image that layers the extracted VM root (`vmFiles.tar.gz`) with Google's `service-manager-runtime:1.0.23` entrypoint (`/ko-app/service-manager-runtime start -c /.m4a/`). This lightweight init runtime starts Apache inside the container and powers the `livenessProbe` and `readinessProbe` checks (`/ko-app/service-manager-runtime probe`) defined in [`migration-artifacts/deployment_spec.yaml`](migration-artifacts/deployment_spec.yaml).

![Cymbal Web Portal on GKE](images/03-gke-loadbalancer.png)
*Unmodified Cymbal Web Portal served from GKE via the provisioned LoadBalancer external IP over HTTP.*

---

### Phase 3: Go Serverless (Container Image → Cloud Run)

**Objective:** Eliminate cluster and node management while enabling scale-to-zero billing and automatic TLS—without rebuilding the container image.

Because Phase 2 published a standard container image to the registry, the exact same `linux-system` image was deployed directly to Cloud Run:

```bash
gcloud run deploy cymbal-web-serverless \
  --image=eu.gcr.io/<YOUR_PROJECT_ID>/linux-system \
  --region=us-central1 \
  --allow-unauthenticated \
  --port=80 \
  --memory=1Gi \
  --cpu-boost \
  --timeout=300
```

**Why these flags matter for an `m2c` system container:**
* `--port=80`: Matches Apache's listening port inside the migrated container (overriding Cloud Run's default `8080`).
* `--memory=1Gi`: Provides headroom for `service-manager-runtime` and Apache worker processes.
* `--cpu-boost`: Allocates extra CPU during container startup to offset cold-start initialization time of the system container.
* `--timeout=300`: Accommodates longer startup or request lifecycles during initial validation.

![Cymbal Web Portal on Cloud Run](images/04-cloud-run-serverless.png)
*Identical workload running on Cloud Run behind an automatically provisioned, managed HTTPS endpoint.*

---

## Verification & Validation Summary

| Phase | Target Runtime | Verification Method | Observed Result | Evidence |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1** | GCE (`cymbal-web-vm`) | M2VM dashboard + test clone HTTP check (port 80) | Replication `Active (Idle)`; test clone provisioned & serving portal | [M2VM Dashboard](images/01-m2vm-dashboard.png), [Replication](images/02-m2vm-replication.png) |
| **Phase 2** | GKE (`cymbal-k8-cluster`) | `service-manager-runtime` probes + `kubectl get services` external IP | Pod healthy; `cymbal-web-service` assigned external IP (`34.136.152.186`), portal rendered over HTTP | [GKE Screenshot](images/03-gke-loadbalancer.png) |
| **Phase 3** | Cloud Run (`cymbal-web-serverless`) | Public HTTPS request to managed `.run.app` URL | Identical portal served over managed TLS/HTTPS | [Cloud Run Screenshot](images/04-cloud-run-serverless.png) |

---

## Repository Structure

```text
gcp-app-modernization-cymbal/
├── README.md
├── filters.txt                         # Customized m2c rsync exclusion rules (/var/log/* retained)
├── images/
│   ├── 01-m2vm-dashboard.png           # M2VM overview dashboard
│   ├── 02-m2vm-replication.png         # Active replication & completed test clone
│   ├── 03-gke-loadbalancer.png         # App running on GKE LoadBalancer (HTTP)
│   └── 04-cloud-run-serverless.png     # App running on Cloud Run (HTTPS)
└── migration-artifacts/
    ├── Dockerfile                      # Generated FROM scratch Linux system container build file
    ├── deployment_spec.yaml            # Kubernetes Deployment, headless Service & LoadBalancer Service
    └── skaffold.yaml                   # Build & GKE deploy config (local Docker + Cloud Build profile)
```

> **Note:** Large binary extraction outputs (e.g., `vmFiles.tar.gz`, local filesystem dumps) and temporary AWS/GCP lab credentials are intentionally excluded from version control.

---

## Production Hardening & Next Steps

This case study mirrors a hands-on migration workflow; promoting it to a production environment would add the following hardening steps:

1. **Migrate from Container Registry to Regional Artifact Registry:** Replace deprecated `eu.gcr.io` with regional **Artifact Registry** (`us-central1-docker.pkg.dev`) co-located with GKE and Cloud Run to comply with GCP standards, enable vulnerability scanning, and eliminate cross-continent image pulls.
2. **Enforce HTTPS & Edge Security on GKE:** Replace the plain HTTP `LoadBalancer` Service with **GKE Gateway API** (or Ingress) backed by Google-managed SSL certificates and **Cloud Armor** WAF policies.
3. **Add Resilience & Resource Guardrails:** Define explicit CPU/memory `requests` and `limits`, run `replicas >= 2` with a `HorizontalPodAutoscaler` and `PodDisruptionBudget` in [`deployment_spec.yaml`](migration-artifacts/deployment_spec.yaml), and configure Cloud Run `--min-instances` if cold-start latency violates SLAs.
4. **Complete Cutover & Decommission Source:** Execute M2VM **Cut-over → Finalize**, update DNS records, terminate the AWS EC2 instance, and revoke the AWS IAM replication credentials.
5. **Evolve Beyond System Containers:** Treat the `m2c` system container as an interim stepping stone. Next-stage refactoring should build a slim, application-only container image from source via CI/CD (Cloud Build), stream logs to `stdout`/`stderr` for native Cloud Logging ingestion, and fix legacy encoding issues observed in the static HTML.

---

## Key Architectural Takeaways

* **De-risk migrations by decoupling phases:** Starting with M2VM isolates cross-cloud infrastructure risk from containerization. Test clones validate workload parity before cutover.
* **Build once, run across compute tiers:** Containerizing with `m2c` created a portable artifact that moved from GKE to serverless Cloud Run with zero code changes and zero image rebuilds.
* **Default security and cost improvements:** Transitioning from a raw HTTP GKE `LoadBalancer` to Cloud Run delivered managed TLS/HTTPS, zero node maintenance, and scale-to-zero economics out of the box.

## Skills & Technologies Demonstrated

* **Cloud Migration & Modernization:** Google Cloud Migrate to Virtual Machines (M2VM), Migrate to Containers (`m2c` CLI, `service-manager-runtime`), AWS-to-GCP cross-cloud migration
* **Containers & Orchestration:** Google Kubernetes Engine (GKE), Docker (`FROM scratch` system containers), Kubernetes manifests (`Deployment`, `ClusterIP`/`LoadBalancer` Services, `exec` probes), Skaffold (local & Cloud Build profiles)
* **Serverless & Networking:** Cloud Run (CPU boost, custom port mapping, memory/timeout tuning, managed HTTPS), VPC firewall network tags, Container Registry / Artifact Registry
