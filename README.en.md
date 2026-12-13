# ☁️ Ilovegcp — Putting a Website I Built on the Internet for Anyone to Use (Google Cloud & OrbStack Version)

> **Field**: AI/SW Fundamentals &nbsp;|&nbsp; **Category**: Cloud and AI APIs &nbsp;|&nbsp; **Environment**: Google Cloud Platform (`asia-northeast3` Seoul region) & OrbStack Linux VM (`orb`)

This project designs and implements the original assignment's AWS infrastructure requirements (VPC isolated network, public subnet, Internet Gateway routing, security-group minimal port allowance, IAM least privilege, external-access verification, cleanup of resources to prevent billing) 1:1 with **Google Cloud Platform (GCP)** resources, and deploys and verifies the web service in a pure **OrbStack Linux VM (`orb`) + native Nginx** environment without Docker.

---

## 📦 Final Deliverables at a Glance

| Category | Submission Spec | File Path in Repository | Key Content Summary |
|---|---|---|---|
| **1. Architecture Diagram** | `docs/architecture.(png\|pdf)` | [`docs/architecture.png`](docs/architecture.png)<br>[`docs/architecture.pdf`](docs/architecture.pdf)<br>[`docs/architecture.md`](docs/architecture.md) | Visualizes the VPC, public subnet, Internet Gateway, route table, Compute Engine VM (OrbStack Linux VM), firewall rules, IAM least privilege, and the external-to-service traffic flow |
| **2. Proof of External Access to the Web Service** | Method (A/B) specified + access info + at least 1 screenshot | Section 2 of this `README.md` &<br>[`docs/screenshots/01-web-browser.png`](docs/screenshots/01-web-browser.png)<br>[`docs/screenshots/02-health-check.png`](docs/screenshots/02-health-check.png) | Both **(A) browser access** (`http://34.64.178.42` / `http://analysis.orb.local`) and **(B) health-check call** (`GET /health` → `200 OK` / `"OK"`) fully verified |
| **3. Troubleshooting Report** | `docs/troubleshooting.(md\|pdf)` | [`docs/troubleshooting.md`](docs/troubleshooting.md)<br>[`docs/troubleshooting.pdf`](docs/troubleshooting.pdf) | Records, in `Symptom → Hypothesis → Verification → Action → Result → Prevention` format, 3 issues: ① SSH source IP (`/32`) mismatch timeout, ② missing network tag and Nginx `default` config conflict, ③ IAM least-privilege `actAs` errors |
| **4. Resource Cleanup Checklist** | `docs/cleanup-checklist.md` + cleanup proof capture | [`docs/cleanup-checklist.md`](docs/cleanup-checklist.md)<br>[`docs/screenshots/04-cleanup-verified.png`](docs/screenshots/04-cleanup-verified.png) | Deleted all of: VM, persistent disk (10GiB), static IP, firewall, subnet, VPC, IAM service account, and verified `Listed 0 items.` to prevent further billing |
| **5. OrbStack Linux VM Deployment** | Execution method, port bindings specified + verification screenshots | [`scripts/deploy-orbstack.sh`](scripts/deploy-orbstack.sh)<br>[`docs/screenshots/03-orbstack-ps.png`](docs/screenshots/03-orbstack-ps.png) | Runs Ubuntu native Nginx (`0.0.0.0:80`) inside an **OrbStack Linux machine (`orb`)** without Docker, with internal/external `200 OK` verified |

---

## 🔄 AWS ↔ GCP Terminology and Resource 1:1 Mapping Table

| AWS Requirement | GCP Equivalent Resource | This Project's Configured Value | Key Differences & Notes |
|---|---|---|---|
| **VPC** (`10.0.0.0/16`) | **VPC Network (Custom Mode)** | `mission-vpc` (`--subnet-mode=custom`) | A GCP VPC is a global resource; `--subnet-mode=custom` is used to create only the subnets needed |
| **Public Subnet** (`ap-northeast-2`) | **Regional Subnet** | `mission-public-subnet` (`asia-northeast3`, `10.0.1.0/24`) | CIDR `10.0.1.0/24` allocated in the Seoul region (`asia-northeast3`) |
| **Internet Gateway (IGW)** | **Default Internet Gateway** | `default-internet-gateway` | GCP has an implicit internet gateway and default route built in when a VPC is created |
| **Route Table** (`0.0.0.0/0 → IGW`) | **VPC Routes** | `0.0.0.0/0 → default-internet-gateway` | Route verified with `gcloud compute routes list --filter="network:mission-vpc"` |
| **EC2** (`t2.micro` / `t3.micro`) | **Compute Engine VM** | `mission-web-server` (`e2-micro`, Ubuntu LTS) | A micro-tier VM equivalent to the free tier |
| **EBS Volume** (`8~10GiB`) | **Persistent Disk** | `10GiB pd-balanced` (boot disk) | Created at 10GiB with no unnecessary expansion, configured to be auto-deleted when the VM is deleted |
| **Elastic IP** | **Static External IP** | `mission-static-ip` (`34.64.178.42`) | A static public IP reserved in the Seoul region and bound to the VM |
| **Security Group** (`80`, `22`) | **VPC Firewall Rules + Network Tag** | `allow-http` (`tcp:80`, `0.0.0.0/0`)<br>`allow-ssh-my-ip` (`tcp:22`, `121.135.181.35/32`) | A `web-server` network tag is applied to the instance so the firewall rules apply only to that VM |
| **IAM Least Privilege** (no `AdministratorAccess`) | **IAM Service Account + Predefined Roles** | `mission-deployer@ks-work-7788.iam.gserviceaccount.com` | Excludes the `Owner`/`Editor` admin roles, grants only minimal Compute/Network roles |

---

## 1. Architecture Diagram

- Original files: [`docs/architecture.png`](docs/architecture.png) | [`docs/architecture.pdf`](docs/architecture.pdf) | Detailed description: [`docs/architecture.md`](docs/architecture.md)

![GCP Architecture Diagram](docs/architecture.png)

---

## 2. External Access Verification (Both Method A and Method B Completed)

- **Verification methods chosen**: **(A) access `http://<public IP>` via browser** and **(B) call `GET http://<public IP>/health`** (both implemented and verified)
- **Access info**:
  - Based on GCP's static external IP: `http://34.64.178.42` / `http://34.64.178.42/health`
  - Based on the OrbStack Linux VM's domain/IP: `http://analysis.orb.local` (`http://192.168.139.214/health`)
- **Response results**:
  - `GET /` → `HTTP/1.1 200 OK` (the I Love GCP cloud infrastructure dashboard page renders normally)
  - `GET /health` → `HTTP/1.1 200 OK` with a fixed body of `"OK"`

### (A) Browser External Access Result Screen (`http://<public IP>`)
![Web Browser Verification](docs/screenshots/01-web-browser.png)

### (B) `GET /health` Health-Check Call and Internal/Outbound Communication Verification Screen
![Health Check Verification](docs/screenshots/02-health-check.png)

---

## 3. Functional Requirements Checklist

### 3-1. Network Configuration
- [x] **Create 1 VPC**: `mission-vpc` (`--subnet-mode=custom`)
- [x] **Create 1 public subnet**: `mission-public-subnet` (Seoul region `asia-northeast3`, CIDR `10.0.1.0/24`)
- [x] **Connect the Internet Gateway and verify the route-table path**: confirmed the route `0.0.0.0/0 → default-internet-gateway` exists
- [x] **Successful outbound internet communication from the instance**: confirmed `HTTP/2 200` response when running `curl -sI https://example.com` inside the VM

### 3-2. Compute and Web Server Deployment
- [x] **Create 1 instance in the public subnet**: `mission-web-server` (`e2-micro`, Ubuntu LTS, 10GiB `pd-balanced`)
- [x] **SSH access possible**: `gcloud compute ssh mission-web-server --zone=asia-northeast3-a` (local verification via the `orb` shell)
- [x] **Web server (Nginx) installed and running**: `nginx.service` confirmed (`active (running)`)
- [x] **200 response from `curl http://localhost` inside the instance**: confirmed `HTTP/1.1 200 OK`

### 3-3. Access Control (VPC Firewall Rules = Security Group)
- [x] **Only required ports allowed inbound**: only `tcp:80`, `tcp:22` explicitly allowed (`target-tags=web-server`)
- [x] **HTTP (80) fully open**: `tcp:80` accessible from `0.0.0.0/0` via the `allow-http` rule
- [x] **SSH (22) restricted to a single personal IP**: `tcp:22` accessible only from the learner's public IP (`121.135.181.35/32`) via the `allow-ssh-my-ip` rule
- [x] **No rule allowing all ports**: no rule created that allows all ports (`0-65535`) for `0.0.0.0/0`

### 3-4. Permissions (IAM) Principle of Least Privilege
- [x] **A single dedicated IAM service account used for the practice**: `mission-deployer@ks-work-7788.iam.gserviceaccount.com`
- [x] **Permissions restricted to the scope of Compute/VPC/Firewall configuration**:
  - Roles granted: `roles/compute.instanceAdmin.v1`, `roles/compute.networkAdmin`, `roles/iam.serviceAccountUser`
  - No permissions granted for services unrelated to the practice (Cloud Storage `roles/storage.*`, Cloud SQL `roles/cloudsql.*`, etc.)
- [x] **No administrator permissions granted**: `roles/owner`, `roles/editor` (equivalent to AWS's `AdministratorAccess`) not granted

### 3-5. Operational Stability (Resource Cleanup to Prevent Billing)
- [x] After finishing the practice, ran [`scripts/cleanup.sh`](scripts/cleanup.sh) to delete the Compute Engine VM, persistent disk (10GiB), static external IP, firewall rules, subnet, VPC network, and IAM service account, with proof recorded in [`docs/cleanup-checklist.md`](docs/cleanup-checklist.md)

---

## 4. Web Service Deployment on an OrbStack Linux VM (No Docker)

Without using Docker, the web service was deployed and verified using `systemd`-based native Nginx in a pure **OrbStack Linux Machine (`orb` / Ubuntu LTS)** environment.

| Item | Configuration |
|---|---|
| **Virtualization runtime** | **OrbStack Linux Machine** (`orb status: Running`, `orb list: analysis (ubuntu noble)`) |
| **Web server package** | `nginx/1.24.0 (Ubuntu)` (`systemctl enable --now nginx`) |
| **Deployment script** | [`scripts/deploy-orbstack.sh`](scripts/deploy-orbstack.sh) |
| **Port listening info** | `0.0.0.0:80` and `[::]:80` (`ss -tlnp \| grep :80`) |
| **Access domain / IP** | `http://analysis.orb.local` / `http://192.168.139.214/health` |

### OrbStack Linux VM and Nginx Running Verification Screen (`orb status`, `orb list`, `systemctl status nginx`)
![OrbStack VM Status](docs/screenshots/03-orbstack-ps.png)

---

## 5. Assignment Goals (Explaining What I Learned in My Own Words)

### Q1. What are the roles of VPC, Subnet, Route Table, and Internet Gateway, and what is the traffic flow?
- **VPC (`mission-vpc`)**: My own private virtual network space in the cloud, completely logically isolated from other people's networks.
- **Subnet (`mission-public-subnet`, `10.0.1.0/24`)**: An IP address range that divides the VPC by region (`asia-northeast3`), and is the zone where actual VM instances are placed.
- **Internet Gateway (`default-internet-gateway`)**: The gateway that connects the private VPC network to the external public internet, allowing packets to flow in and out.
- **Route Table**: A signpost that decides where to send a packet based on its destination IP. The subnet's internal range (`10.0.1.0/24`) is delivered locally, and all other external internet destinations (`0.0.0.0/0`) are routed to the Internet Gateway, which establishes both inbound and outbound communication.

### Q2. What is the difference in role between a Security Group (VPC Firewall Rule) and IAM, and how is the principle of least privilege applied?
- **Security Group / VPC Firewall Rule**: Controls **"network packets (Who/Where → Which Port)."** It's a virtual firewall that allows/blocks which IP ranges can reach which ports of an instance.
- **IAM (Identity and Access Management)**: Controls **"the subject of a cloud API call (Who → Which Cloud Resource/Action)."** It authenticates and authorizes who can create/delete VMs and change network settings.
- **Principle of Least Privilege**: The principle of opening only the permissions that are strictly necessary, in order to minimize the blast radius in the event of a breach or misconfiguration. On the network side, only HTTP (`80`) is opened to everyone while administrative SSH (`22`) is restricted to my public IP (`121.135.181.35/32`); on the IAM side, the `Owner`/`Editor` admin roles are prohibited, and only `compute.instanceAdmin.v1` and `compute.networkAdmin` are granted.

### Q3. What are the 3 key configurations needed for an external request to reach the VM's web server?
1. **Public IP and Internet Gateway connection**: A public IP (`34.64.178.42`) that can be found from outside must be mapped to the VM's network interface, and the VPC must have an Internet Gateway attached.
2. **Routing path (`0.0.0.0/0 → IGW`)**: The route table must have a default gateway route, so that after a request packet comes in, the response packet can make its way back to the external user.
3. **Firewall inbound allowance and process binding**: The VPC firewall rule (`allow-http`) must allow `tcp:80` (`0.0.0.0/0`), the target tag (`web-server`) must be attached to that VM, and Nginx inside the VM must be bound to `0.0.0.0:80` rather than `127.0.0.1`.

### Q4. What was the troubleshooting process when errors occurred?
- Rather than changing settings blindly based on intuition, I solved issues through 6 steps: **Confirm symptom (timeout vs 404 vs 403) → Form a hypothesis about the cause (firewall/routing/tag/daemon/IAM) → Verify with CLI and logs (describe/curl/ss) → Apply a single action → Re-verify the result → Script it to prevent recurrence**. (Details: [`docs/troubleshooting.md`](docs/troubleshooting.md))

### Q5. What are the typical causes of cloud billing, and what is a safe cleanup order?
- **Typical billing causes**: ① The boot disk (EBS/Persistent Disk) of a VM that was only stopped, not terminated/deleted; ② a static public IP (Elastic IP/Static IP) left detached from any instance; ③ the fixed hourly cost of a NAT Gateway/Load Balancer.
- **Safe cleanup order**: To avoid dependency conflicts, clean up in the order **delete the VM instance (including the boot disk) → delete unused disks → release the static external IP → delete firewall rules → delete the subnet → delete the VPC → delete the IAM service account**. (Details: [`docs/cleanup-checklist.md`](docs/cleanup-checklist.md))

---

## 6. How to Run and Reproduce

```bash
# 1) Immediately deploy the web service on the OrbStack Linux VM and verify internal/external health checks (no Docker)
chmod +x scripts/*.sh
./scripts/deploy-orbstack.sh

# 2) Provision GCP cloud infrastructure (requires a gcloud-logged-in environment)
./scripts/setup.sh

# 3) Batch clean up resources after finishing the practice, to prevent further billing
./scripts/cleanup.sh
```
