# Case Study: End-to-End Application Migration & Modernization on Google Cloud

## Executive Summary
This case study demonstrates a progressive, zero-code-change cloud modernization journey for a legacy web application (**Cymbal Web Portal**, originally running Apache on an AWS EC2 Linux instance).

Rather than attempting a high-risk "big bang" rewrite, the workload was systematically evolved across three Google Cloud compute paradigms:
1. **Lift & Shift (Rehost):** Replicated the live AWS EC2 instance to **Google Compute Engine (GCE)** using Migrate to Virtual Machines (M2VM).
2. **Containerize & Orchestrate (Replatform):** Extracted the VM filesystem, generated container and Kubernetes artifacts using the **Migrate to Containers (`m2c`) CLI**, and deployed to **Google Kubernetes Engine (GKE)** via Skaffold.
3. **Go Serverless (Modernize):** Reused the exact same immutable container image to deploy a fully managed, auto-scaling HTTPS service on **Cloud Run**.

---

## Architecture Progression

```mermaid
flowchart LR
    subgraph AWS["AWS (Source Environment)"]
        EC2["AWS EC2<br/>cymbal-source-vm<br/>(Apache Web App)"]
    end

    subgraph GCP["Google Cloud Platform"]
        M2VM["Migrate to VMs<br/>(M2VM)"]
        GCE["Compute Engine<br/>cymbal-web-vm<br/>(e2-standard-2)"]
        M2C["Migrate to Containers<br/>(m2c CLI + Skaffold)"]
        GCR["Container Registry<br/>eu.gcr.io/.../linux-system"]
        GKE["GKE Standard Cluster<br/>cymbal-k8-cluster<br/>(HTTP LoadBalancer)"]
        CR["Cloud Run<br/>cymbal-web-serverless<br/>(Managed HTTPS)"]
    end

    EC2 -->|Continuous Block Replication| M2VM
    M2VM -->|Test Clone| GCE
    GCE -->|Filesystem Copy & Analyze| M2C
    M2C -->|Build & Push Image| GCR
    GCR -->|Deploy Manifests| GKE
    GCR -->|Direct Serverless Deploy| CR
```

## Compute Paradigm Comparison

| Phase | Target Platform | Modernization Strategy | Operational Overhead | Key Benefit |
| :--- | :--- | :--- | :--- | :--- |
| **Phase 1** | Compute Engine (GCE) | **Lift & Shift (Rehost)** | High (OS, patching, scaling) | Fast exit from legacy/external cloud with minimal disruption |
| **Phase 2** | Kubernetes Engine (GKE) | **Containerize (Replatform)** | Medium (cluster & workload ops) | Decouples app from OS; portable, declarative infrastructure |
| **Phase 3** | Cloud Run | **Serverless (Modernize)** | Minimal (fully managed) | Scale-to-zero cost optimization and automatic HTTPS |

---

## Repository Structure

```text
gcp-app-modernization-cymbal/
├── README.md
├── filters.txt                         # Customized m2c rsync exclusion rules
├── images/
│   ├── 01-m2vm-dashboard.png           # M2VM overview dashboard
│   ├── 02-m2vm-replication.png         # Active replication & completed test clone
│   ├── 03-gke-loadbalancer.png         # App running on GKE LoadBalancer (HTTP)
│   └── 04-cloud-run-serverless.png     # App running on Cloud Run (HTTPS)
└── migration-artifacts/
    ├── Dockerfile                      # Generated Linux system container build file
    ├── deployment_spec.yaml            # Kubernetes Deployment + LoadBalancer Service
    └── skaffold.yaml                   # Automated build & GKE deploy pipeline
```

*(Note: Raw VM filesystem archives such as `vmFiles.tar.gz` and temporary lab credentials are intentionally excluded from version control.)*

---

## Phase-by-Phase Implementation

### Phase 1: Lift & Shift (AWS EC2 → Google Compute Engine)
**Objective:** Migrate the live AWS EC2 instance (`cymbal-source-vm`) into GCP with minimal downtime while preserving exact application state.

1. **Configured AWS Source (`cymbal-source`):** Connected Migrate to Virtual Machines (`us-central1`) to the AWS source region (`us-east-1`) using IAM credentials.
2. **Continuous Replication:** Added `cymbal-source-vm` to VM migrations and configured target Compute Engine specifications (`cymbal-web-vm`, `e2-standard-2`, `us-central1-c`, default VPC, ephemeral external IP).
3. **Test Clone & Validation:** Once replication status reached `Active (Idle)`, provisioned a non-disruptive test clone, applied the `http-server` network tag to allow ingress on port 80, and verified the web portal via its external IP.

![M2VM Dashboard Overview](images/01-m2vm-dashboard.png)
*Migrate to Virtual Machines dashboard showing active source and migration status.*

![M2VM Replication and Clone](images/02-m2vm-replication.png)
*Continuous replication reaching `Active (Idle)` with test clone successfully provisioned.*

---

### Phase 2: Containerize & Orchestrate (Compute Engine → GKE)
**Objective:** Strip away OS management by converting the running Compute Engine VM into a Linux system container and deploying it to GKE.

1. **Provisioned a Standard GKE Cluster:**
   ```bash
   gcloud container clusters create cymbal-k8-cluster \
     --zone=us-central1-c \
     --num-nodes=1 \
     --image-type=ubuntu_containerd \
     --machine-type=e2-medium
   ```

2. **Customized Migration Filters:** Generated default `rsync` filters (`./m2c copy default-filters > filters.txt`) and removed the `/var/log/*` exclusion rule so application logs were preserved in the container image.

3. **Extracted, Analyzed, and Generated Artifacts (`m2c` CLI):**
   ```bash
   # 1. Copy the live VM filesystem locally
   ./m2c copy gcloud \
     -p <YOUR_PROJECT_ID> \
     -z us-central1-c \
     -n cymbal-web-vm \
     -o cymbal-web-vm-filesystem \
     --filters filters.txt

   # 2. Analyze the filesystem with the linux-vm-container plugin
   ./m2c analyze \
     -s cymbal-web-vm-filesystem \
     -p linux-vm-container \
     -o cymbal-web-vm-analysis-output

   # 3. Generate Dockerfile, Kubernetes manifests, and Skaffold config
   ./m2c generate \
     -i cymbal-web-vm-analysis-output \
     -o cymbal-migration-artifacts
   ```

4. **Exposed the Workload Externally:** Appended a `LoadBalancer` Service to `migration-artifacts/deployment_spec.yaml` to expose port 80 publicly:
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

5. **Built & Deployed to GKE via Skaffold:**
   ```bash
   gcloud container clusters get-credentials cymbal-k8-cluster \
     --zone us-central1-c \
     --project <YOUR_PROJECT_ID>

   cd cymbal-migration-artifacts
   skaffold run -d eu.gcr.io/<YOUR_PROJECT_ID>
   ```

![Cymbal Web Portal on GKE](images/03-gke-loadbalancer.png)
*Containerized application running on GKE, accessible via the provisioned LoadBalancer external IP over HTTP.*

---

### Phase 3: Go Serverless (Container Image → Cloud Run)
**Objective:** Eliminate cluster management overhead and achieve pay-per-request serverless scaling without rebuilding the application.

Because Phase 2 produced a standard, immutable container image in Container Registry, the exact same image was deployed directly to Cloud Run with **startup CPU boost** enabled to optimize cold-start latency:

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

![Cymbal Web Portal on Cloud Run](images/04-cloud-run-serverless.png)
*The same containerized workload running on Cloud Run with an automatically provisioned, managed HTTPS endpoint.*

---

## Key Architectural Takeaways
* **De-risking Cloud Migrations:** Starting with M2VM isolates infrastructure migration risk from application refactoring. Test clones allow full validation before cutover.
* **Write Once, Run Anywhere:** Once containerized via `m2c`, moving from a managed Kubernetes cluster (GKE) to a fully serverless runtime (Cloud Run) required zero code changes and zero image rebuilds.
* **Security & Operational Gains:** Moving from GKE's raw HTTP LoadBalancer IP to Cloud Run automatically provided managed TLS/HTTPS, zero node maintenance, and scale-to-zero billing.

## Skills & Technologies Demonstrated
* **Migration & Modernization:** Google Cloud Migrate to Virtual Machines (M2VM), Migrate to Containers (`m2c` CLI), AWS-to-GCP cross-cloud migration
* **Containers & Orchestration:** Google Kubernetes Engine (GKE), Docker, Kubernetes YAML manifests (`Deployment`, `LoadBalancer` Service), Skaffold
* **Serverless & Networking:** Cloud Run (CPU boost, public ingress, port mapping), VPC firewall network tags, Container Registry (`gcr.io`)