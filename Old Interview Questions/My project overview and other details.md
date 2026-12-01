E-Commerce - Marketplace Risk Detection Platform
PROJECT OVERVIEW
The project involved building a Marketplace Seller Risk & Abuse Detection Platform for a large online marketplace connecting third-party sellers with buyers. As the platform scaled to tens of thousands of sellers and millions of listings, it became a target for fake listings, review manipulation, seller account takeovers, and abuse ratings using networks of fake accounts.

The platform continuously ingests signals from listing creation, seller account activity, orders, and reviews, detects suspicious patterns in near real-time, routes high-confidence cases for automated action and lower-confidence cases to a trust & safety analyst queue, and triggers enforcement actions (seller suspension, listing takedown, payout holds) through the marketplace's existing systems.

It was designed using a microservices architecture to allow independent scaling of ingestion, detection, and case-management workloads.

MICROSERVICES ARCHITECTURE
The platform consisted of approximately 22-25 microservices. Key microservices include:

Event Ingestion Service: Consumes events from marketplace Kafka topics (listings, seller accounts, orders, reviews) and normalizes them into an internal schema.
Signal Enrichment Service: Adds contextual data like device fingerprinting, IP geolocation, and seller account history to incoming events.
Entity Graph Service: Maintains a graph of relationships between sellers, devices, payment methods, and addresses to surface hidden links between related accounts.
Velocity Rule Engine Service: Evaluates real-time rules against event streams (e.g., listings-per-hour thresholds, multiple accounts sharing a device).
Anomaly Scoring Service: Generates a statistical anomaly score based on seller/account behavior, feeding in as a signal alongside rule outputs.
Risk Aggregation Service: Combines rule hits and anomaly scores into a risk score per entity and determines routing (auto-action, analyst review, or dismiss).
Case Queue Service: Maintains the prioritized queue of flagged entities awaiting analyst review, with SLA-based aging.
Enforcement Orchestration Service: Converts confirmed decisions into calls to the marketplace's existing seller/listing APIs (suspension, takedown, payout hold), with retry handling.
TOOLS & TECHNOLOGIES
Kubernetes: For container orchestration and independent autoscaling of ingestion, detection, and case-management workloads.
Jenkins: For CI/CD pipelines, including canary rollouts for rule/config changes.
Kafka: Backbone for consuming marketplace events and internal service communication, partitioned by seller ID.
Prometheus & Grafana: For monitoring detection latency, queue depth, false-positive rate, and Kafka consumer lag.
ELK Stack: For centralized logging and audit trails.
Distributed Databases (MongoDB, Redis, Neo4j): Used across services based on access pattern: case data, real-time velocity counters, and entity relationship graphs respectively.
Java / Go: Backend languages used for the microservices.
KEY RESULTS & IMPACT
Reduced average time-to-detection for abusive seller activity from days to under 10 minutes for high-confidence automated cases.
Cut manual review workload for the trust & safety team by an estimated 60%.
Reduced fake listing and review manipulation incidents, improving buyer trust metrics.
Improved detection pipeline stability during peak sale events through better autoscaling and Kafka partition tuning.
Anticipated Follow-Up Questions
Only if asked specifically during the interview
“How did you handle scaling during peak events like flash sales?”
“We ran ingestion and detection services in a separate node pool with Horizontal Pod Autoscaling tied to Kafka consumer lag rather than just CPU, and over-provisioned Kafka partitions ahead of known peak events.”

“How did you deploy rule changes safely, given the risk of false positives?”
“Rule changes went through Jenkins pipelines that ran them against shadow traffic first, comparing flag rates against production before promoting, with automated rollback if false-positive rate SLOs were breached.”

“How did the platform avoid becoming a single point of failure for enforcement actions?”
“The Enforcement Orchestration Service only made outbound calls to existing seller/listing APIs. If those were unavailable, we queued actions with retry/backoff rather than blocking the detection pipeline.”

Preparation Questions & Answers
Key responses tailored to this architecture and role.

1. Introduction
Use this response when the interviewer asks variations of:
Tell me about yourself / your background
Walk me through your resume or profile
What are your day-to-day responsibilities?
Walk me through your DevOps experience
I am Nagaraj, and I currently work as a DevOps Engineer. My primary focus is on automating the deployment and management of software applications, and I work with a wide variety of tools and technologies to make that happen.

I have hands-on experience with Jenkins, our CI/CD tool, which takes source code from developers and deploys it into different environments. I've also worked extensively with Git for source code management, creating repositories, managing branches, merging code, and resolving merge conflicts. In my team, I also take on the Admin role for both Git and Jenkins, so I handle a good share of tickets specifically related to these tools, including branching strategy, creating and deleting branches, and merge-related issues.

On the cloud side, I manage and maintain infrastructure on AWS, working with services like EC2, S3, VPC, Load Balancing, Auto Scaling, CloudWatch, CloudTrail, and IAM.

I'm responsible for our containerization stack, primarily Docker and Kubernetes. I've written Dockerfiles and optimized them using multi-stage builds to reduce image size. For deploying and managing applications on Kubernetes, I use Helm to package and template our workloads, which makes deployments more consistent and easier to manage across environments.

I've worked with Terraform to provision infrastructure as code on AWS, and I use Ansible as our configuration management tool.

Day-to-Day Responsibilities
Day to day, most of my work revolves around resolving tickets, mainly around build issues, deployment issues, Git issues, and Jenkins issues. Jira is our ticketing tool, and we prioritize tickets based on severity. Some are critical and need to be closed within a few hours. Alongside ticket work, I also focus on automation, which is an ongoing effort since there's always something that can be automated or improved.

2. Explain your Project
Use this response when the interviewer asks:
Can you walk me through the key components and architecture of your project?
I am currently working on an e-commerce project where we are developing a large-scale Marketplace Seller Risk & Abuse Detection Platform. The platform continuously ingests signals across listings, seller activity, orders, and reviews to detect and mitigate fraudulent patterns and abuse in near real-time.

In this project, I primarily handle the DevOps side of things. This includes managing the CI/CD pipeline end-to-end, starting from Git and going all the way through to deployment on EKS.

I provision infrastructure using Terraform, and for any patching or configuration management needs, we use Ansible. For monitoring, we rely on Prometheus and Grafana for metrics, along with the ELK stack for logging.

3. Explain your CI/CD strategy
Use this response when the interviewer asks:
How do you handle continuous integration and continuous deployment?
For this project, our CI/CD pipeline is built using Jenkins and covers the complete flow, starting from a developer raising a PR to final deployment on EKS. We maintain two pipelines per repo (a PR pipeline for validation and a deployment pipeline for build and release) built using a shared library approach, so common logic like Git checkout, Docker builds, Trivy scans, and Helm-based deployments is reused across projects instead of duplicated per repo.

CI Pipeline
The CI pipeline runs on every PR into dev, staging, or master, acting as our pre-merge quality gate. It starts with a Git checkout, followed by unit tests and static code analysis using SonarQube with a quality gate that hard-fails on code quality issues. Once Sonar passes, we build the Docker image locally without pushing it to ECR, then run Trivy scans across the filesystem, Dockerfile configuration, and the built image, gating on Critical and High severity vulnerabilities. If any check fails, the developer fixes the code on their feature branch and re-raises the PR. This gate runs consistently across all three branches, since it also catches new vulnerabilities surfacing between promotions, not just new code changes.

Pipeline status is reported back to GitHub directly on the PR for quick feedback, and every PR also requires approval from two admins before merging, ensuring senior oversight across the pipeline.

CD Pipeline
The CD pipeline runs after a PR is approved and merged, handling build and deployment. It builds the Docker image, pushes it to ECR, updates our Helm chart values, and deploys to the environment corresponding to the branch.

On merge to dev, the pipeline auto-deploys to a lower environment for QA testing. Once complete, a PR is raised into staging, and on merge, the change is auto-deployed to UAT for integration testing across the full flow. Once validated in UAT, a PR is raised into master where the deployment pipeline runs up to production but pauses at a manual input step, requiring explicit confirmation before it proceeds, giving us a controlled release window rather than continuous auto-deployment to prod.

Centralized Scanning
We also have a centralized scanning pipeline that runs scans across all our images and repositories independently of the build pipeline. Results are aggregated into a central vulnerability management platform, giving us consistent visibility across projects instead of results being scattered across individual Jenkins jobs. This also gives us severity-based triage, ownership assignment, and ticket creation for tracking remediation, while keeping our build pipeline fast and lightweight.

4. Explain your Branching Strategy
Use this response when the interviewer asks:
What branching strategy do you use for version control and why?
We follow a branching strategy with dev, staging, and master as our primary branches, with all feature work happening in short-lived feature branches created off dev.

Feature Development
When a developer picks up a ticket, they create a feature branch off dev, write and commit their code locally, and test it in their own local environment. Once the change is ready, they raise a PR back into dev.

Pre-Merge Gate
Every PR into dev goes through a pre-merge gate consisting of unit tests, SonarQube analysis for code quality, and a lightweight Trivy scan that gates on Critical and High severity vulnerabilities. If any of these checks fail, the developer fixes the code on their feature branch and re-raises the PR.

In addition to these automated checks, every PR into any branch (dev, staging, or master) requires approval from two admins before it can be merged. This ensures senior oversight on every merge across the entire pipeline, not just at the code-quality level.

DEV Branch
Once the PR is approved and merged into dev, our deployment pipeline automatically deploys the change to a lower environment, where QA carries out individual microservice testing, validating each service in isolation before it moves further down the pipeline.

Staging Branch / UAT
Once testing on the lower environment is complete, a PR is raised from dev into staging, again requiring two-admin approval. On merge, the change is auto-deployed to the UAT environment, where we run integration testing across the full flow, validating how all the microservices interact together end-to-end, rather than in isolation.

Master Branch / Production
Once the release is validated in UAT, a PR is raised from staging into master, again requiring two-admin approval. Deployment to production is not automated; releases are scheduled and deployed manually on a designated production deployment day, giving us a controlled release window rather than continuous auto-deployment to prod.

---

### 5. Explain Terraform vs Ansible, OS Patching & Real-Time Bash Scripts
Category: AWS & Terraform

Prompt: Use this response when the interviewer asks variations of:
• Why do you use both Terraform and Ansible? Can't one replace the other?
• How do you structure Ansible (playbooks, roles, dynamic inventory) and handle OS patching?
• Give examples of real-time shell/Bash scripts you have written in your project.

#### Short Answer (30 Seconds)

* **Clear Tool Split:** `Terraform` provisions AWS cloud infrastructure (VPC, EKS, RDS) with tracked state, while `Ansible` configures OS packages and patches servers over SSH.
* **Ansible Organization:** We use reusable Ansible roles and EC2 dynamic inventory by tags instead of static IPs, triggered from Jenkins for scheduled OS patching.
* **Shared Library Bash Scripts:** Our `Bash` scripts automate ECR login, EKS kubeconfig updates, `Helm` rollouts, and polling the inactive Blue-Green health endpoint.
* **Agent Cleanup Script:** A scheduled Bash script checks agent disk space with `df -h` and prunes dangling Docker caches once usage passes 80 percent.

#### Full Answer

**1. Terraform vs Ansible**

We use both tools for different layers:
* **Terraform (Infrastructure Provisioning):** Creates and manages the AWS infrastructure itself (VPC, EKS, RDS, EC2 instances, IAM, Load Balancers) and tracks desired state cleanly via `tfstate`.
* **Ansible (Configuration Management & Patching):** Works inside servers after they are created (for example, EC2 bastion hosts, Jenkins build agents, and support VMs) to install packages, manage config files, and run OS security patching over SSH without needing any agent installed.

**2. Ansible Structure & OS Patching**

* **Playbooks, Roles & Dynamic Inventory:** We organize reusable automation into **Ansible roles** (separating tasks, handlers, templates, and vars) instead of putting everything into one large playbook. Instead of hardcoding static server IPs, we use AWS EC2 **dynamic inventory** (matching instance tags like Environment: prod) so playbooks automatically pick up current servers.
* **OS Patching:** For regular OS updates or critical CVEs on our EC2 servers, we run a scheduled Ansible patching playbook from Jenkins to update security packages and verify required services come back healthy.

**3. Real-Time Bash Scripts in Our Stack**

Day to day, most of my scripting is in `Bash`, integrated directly into our Jenkins shared libraries and agent maintenance:
1. **Jenkins Shared Library Automation Scripts:** Inside our Jenkins shared libraries, we use Bash scripts to handle ECR authentication (aws ecr get-login-password | docker login), update EKS kubeconfig (aws eks update-kubeconfig), run `Helm` deployments, and handle our Blue-Green checks (parsing `helm get values` to detect the active blue/green slot and polling the inactive slot's /health endpoint with curl until it returns HTTP 200).
2. **Jenkins Agent Docker Disk Cleanup Script:** Because our PR pipeline builds Docker images locally before Trivy scans, unused images and build caches fill agent disks over time. A scheduled Bash script checks disk usage (`df -h`), and whenever usage passes 80%, it cleans exited containers, dangling images, and old build caches (`docker system prune`) so PR builds do not fail due to disk space.

---

### 6. Explain AWS VPC Networking, Subnets, NAT Gateway & Security Group vs NACL
Category: AWS & Terraform

Prompt: Use this response when the interviewer asks variations of:
• Explain your AWS VPC architecture (public vs private subnets, IGW, NAT Gateway, Route Tables).
• What is the difference between a Security Group and a NACL?
• How do EKS worker nodes or EC2 instances in private subnets access the internet without public IPs?
• Have you used VPC Peering or Transit Gateway?

Visual Diagram: ![Explain AWS VPC Networking, Subnets, NAT Gateway & Security Group vs NACL](diagrams/aws-vpc-networking.png)

#### Short Answer (30 Seconds)

* **Multi-AZ Isolation:** We split our `VPC` across public subnets (holding ALB and `NAT Gateway`) and private subnets (holding EKS worker nodes and RDS) across multiple AZs.
* **Private Outbound Access:** Private subnet workloads have no public IPs and reach the internet only outbound through the NAT Gateway, blocking unsolicited inbound traffic.
* **Security Groups:** Stateful instance-level firewalls supporting allow rules only, where allowed inbound ports automatically permit return outbound traffic.
* **NACLs:** Stateless subnet-level firewalls supporting both allow and deny rules, requiring explicit inbound and outbound ephemeral rules; we rely mainly on Security Groups.

#### Full Answer

In AWS, we isolate all project workloads inside a dedicated `VPC` with public and private subnets spread across multiple Availability Zones for high availability.

**1. VPC Components & Subnet Layout**

* **Public Subnets:** Hold internet-facing resources like our public `ALB` and `NAT Gateway`, backed by a Route Table that sends default internet traffic (0.0.0.0/0) to an **Internet Gateway (IGW)**.
* **Private Subnets:** Hold our `EKS` worker nodes, `RDS` databases, and internal services with **no public IPs**. Their Route Table points outbound internet traffic to the NAT Gateway in the public subnet so private pods or EC2 servers can pull external packages or patches without ever allowing unsolicited inbound connections from the internet.

**2. Security Group vs NACL**

* **Security Group (Stateful):** Acts as a virtual firewall at the instance or ENI level (for EC2, ALB, or RDS) and supports **allow rules only**. Because it is stateful, if inbound traffic on a port (for example, HTTPS 443) is allowed, the return outbound traffic is automatically permitted.
* **NACL (Stateless):** Acts as a subnet-level firewall supporting both **allow and explicit deny rules**. Because it is stateless, both inbound ports and outbound ephemeral return ports must be explicitly allowed in the NACL rules.

In day-to-day operations, we manage strict least-privilege rules using Security Groups in `Terraform` and keep subnet NACLs mostly with default allow rules unless blocking known malicious IPs.

#### VPC Peering vs Transit Gateway

* **VPC Peering:** Creates a direct 1-to-1 private network connection between two VPCs with non-overlapping CIDR blocks. Peering is **non-transitive**, meaning if VPC A peers with B and B peers with C, A cannot reach C unless A and C are also peered directly.
* **Transit Gateway:** Acts as a central hub-and-spoke router when connecting many VPCs or on-premises networks at scale so you do not have to manage dozens of individual peering links.
* **Our Project Setup:** In our stack, environments run in isolated dev, staging, and prod VPCs provisioned cleanly via Terraform modules, while shared hub networking (like central Transit Gateway setup) is handled at the organization networking layer.

---

### 7. Explain your Terraform State Management, Locking & Drift Handling
Category: AWS & Terraform

Prompt: Use this response when the interviewer asks variations of:
• What is terraform.tfstate, and how do you store and lock state in AWS?
• How does DynamoDB vs native S3 state locking (use_lockfile = true) work?
• What happens if two pipelines run terraform apply at the same time, or if a state file gets corrupted?
• What is Terraform drift, how do you detect it, and how do you resolve it?

Visual Diagram: ![Explain your Terraform State Management, Locking & Drift Handling](diagrams/terraform-state-drift.png)

#### Short Answer (30 Seconds)

* **Remote Encrypted State:** We keep `terraform.tfstate` in an encrypted, versioned `S3` backend per environment rather than on local laptops.
* **Native S3 Locking:** With Terraform v1.10+, setting `use_lockfile = true` manages a .tflock file natively in S3 so concurrent applies fail fast without DynamoDB.
* **State & Lock Recovery:** Corrupted state is restored via S3 Versioning, while stuck locks from crashed agents are cleared with `terraform force-unlock` after confirming no apply is running.
* **Drift Remediation:** Scheduled `terraform plan -refresh-only` catches console changes; bad edits revert via apply, while valid fixes update .tf plus `terraform import`.

#### Full Answer

In our project, we provision all AWS infrastructure (VPC, EKS, RDS, IAM, etc.) using `Terraform`, and we design state management so concurrent runs never collide and manual console changes never silently break production.

**1. Remote State (S3) & State Locking**

The `terraform.tfstate` file maps our HCL configuration to real AWS resource IDs and metadata so Terraform knows what exists and what needs to be created, updated, or destroyed. We never keep state on local machines; every environment uses an encrypted, versioned **S3 remote backend**.

To prevent two engineers or two Jenkins jobs from running apply against the same state at the same time, we enforce **state locking directly in S3 without DynamoDB**. With Terraform (v1.10+), we set `use_lockfile = true` inside our S3 backend block, so Terraform manages a .tflock file natively in `S3` using conditional writes (previously we used a `DynamoDB` table for locking, which is no longer needed now that S3 supports native locking). Before plan or apply starts, Terraform acquires the lock and releases it on completion; if another run tries to modify the same state concurrently, it fails immediately instead of corrupting state.

**2. Handling Corrupted State or Stuck Locks**

* **Corrupted State:** Because **S3 Versioning** is enabled on our state bucket, if a tfstate file ever gets corrupted or accidentally overwritten, we inspect previous object versions in S3, verify the last healthy snapshot, and restore it (or use `terraform state` commands to surgically inspect or remove broken entries).
* **Stuck Lock:** If a Jenkins build agent crashes mid-apply and leaves a lock orphaned, we first confirm no pipeline or apply is still running, and then manually release it using `terraform force-unlock`.

**3. Detecting & Resolving Configuration Drift**

**Drift** happens when live AWS resources are modified outside Terraform (for example, someone manually opens an inbound rule on a Security Group in the AWS Console during an incident).

* **Detection:** We detect drift using `terraform plan` (or a scheduled read-only `terraform plan -refresh-only` job in Jenkins), which compares live AWS APIs against our HCL and highlights unexpected diffs.
* **Remediation:** We verify why the change happened first:
  * If it was an **unauthorized or temporary change** that should not stay, running `terraform apply` brings the resource back to the desired state defined in Git.
  * If it was a **valid emergency fix** (or an existing manual resource we want to preserve), we update the .tf configuration to match that setting (or add the resource block in .tf plus `terraform import` for an untracked resource), then verify terraform plan shows zero changes.

---

### 8. Explain AWS Core Services (IAM, ALB vs NLB, S3 Lifecycle, RDS Multi-AZ & Cost Optimization)
Category: AWS & Terraform

Prompt: Use this response when the interviewer asks variations of:
• What is the difference between IAM Users, Groups, Roles, and Policies?
• When do you choose ALB vs NLB?
• How do S3 storage classes / lifecycle policies work, and what is RDS Multi-AZ vs Read Replica?
• What cost optimization (FinOps) strategies have you implemented in AWS?

#### Short Answer (30 Seconds)

* **IAM Best Practice:** We avoid static keys by assigning temporary `IAM Roles` to Jenkins EC2 agents and EKS pods, managing user access cleanly via groups and SSO.
* **ALB vs NLB:** We use Application Load Balancers (Layer 7) with Ingress for host/path routing and TLS, while Network Load Balancers handle Layer 4 ultra-low-latency traffic.
* **Storage & Database HA:** S3 Lifecycle rules move older logs to cheaper tiers, while RDS Multi-AZ handles automatic failover and Read Replicas offload heavy reporting queries.
* **Cost Optimization:** `Karpenter` consolidates idle EKS nodes, non-prod stays scaled down off-hours, and lifecycle retention cleans old logs, ECR tags, and unattached EBS volumes.

#### Full Answer

Across our AWS infrastructure, we design access, traffic routing, storage, databases, and resource sizing for security, availability, and predictable cost.

**1. IAM: Users, Groups, Roles & Policies**

* **IAM Users & Groups:** Users represent individual identities (managed via SSO/company access rather than creating manual static keys), grouped together so teams get shared permissions cleanly.
* **IAM Policies:** JSON permission documents attached to users, groups, or roles defining which actions are allowed or denied on specific AWS resources.
* **IAM Roles (Preferred for Workloads):** Provide **temporary credentials** with no permanent password or access key. For example, we attach an `IAM Role` to Jenkins EC2 agents (to push to ECR) and assign pod-level IAM roles inside `EKS` instead of hardcoding AWS keys anywhere.

**2. ALB vs NLB**

* **Application Load Balancer (ALB):** Operates at **Layer 7** (HTTP/HTTPS), terminates SSL/TLS certificates, and supports host-based and path-based routing (such as /api vs /auth). We use ALB with Kubernetes Ingress for all HTTP/HTTPS microservice traffic.
* **Network Load Balancer (NLB):** Operates at **Layer 4** (TCP/UDP) for ultra-low latency, millions of requests per second, or workloads needing static IP addresses.

**3. S3 Storage Classes & RDS High Availability**

* **S3 Lifecycle & Storage Classes:** Active assets stay in S3 Standard, while older logs, audit backups, and archived artifacts use **S3 Lifecycle rules** to automatically transition to lower-cost tiers (Standard-IA or Glacier) and expire after retention windows end.
* **RDS Multi-AZ vs Read Replicas:** **Multi-AZ** maintains a synchronous standby copy in another Availability Zone strictly for **high availability and automatic failover** (you do not query the standby directly). A **Read Replica** uses asynchronous replication to serve read-heavy queries or reporting dashboards without slowing down the primary writer database.

**4. AWS Cost Optimization Strategies**

* **Right-Sizing & Karpenter Consolidation:** Using `Karpenter` in EKS to launch right-sized EC2 nodes on demand and automatically terminate or consolidate underutilized nodes when traffic drops (plus using Spot or Savings Plans where suitable for non-critical workloads).
* **Non-Prod Hygiene:** Keeping lower dev/staging clusters scaled down or running minimal node counts outside active testing hours instead of mirroring production capacity 24/7.
* **Storage & Log Cleanup:** Setting retention policies on CloudWatch Logs and `ECR` images, enforcing S3 lifecycle rules, and cleaning up unattached EBS volumes and stale snapshots.

#### AWS Lambda & Cold Starts

We mainly run containerized microservices on EKS, using `AWS Lambda` only for lightweight event-driven automation or scheduled cleanup scripts. When Lambda functions experience **cold starts**, you reduce them by keeping deployment packages small, using lightweight runtimes, allocating adequate memory (which increases CPU proportionally), and keeping critical latency-sensitive functions warm only where needed.

---

### 9. Explain your Monitoring, Logging & Alerting Setup (Prometheus, Grafana, ELK & CloudWatch)
Category: Linux & Monitoring

Prompt: Use this response when the interviewer asks variations of:
• Walk through how Prometheus, Grafana, and the ELK stack are set up in your project.
• How does Prometheus collect metrics from EKS, and what dashboards/alerts do you monitor?
• How do logs reach ELK or CloudWatch, and what is the difference between CloudWatch and CloudTrail?

Visual Diagram: ![Explain your Monitoring, Logging & Alerting Setup (Prometheus, Grafana, ELK & CloudWatch)](diagrams/monitoring-logging-elk.png)

#### Short Answer (30 Seconds)

* **Metrics & Dashboards:** `Prometheus` scrapes cluster, node, and app metrics endpoints dynamically, feeding `Grafana` dashboards for CPU, latency, error rates, and pod health.
* **Centralized Logging:** `Fluent Bit` runs as a DaemonSet on every EKS node, shipping container logs to Elasticsearch so teams search errors in Kibana without prod kubectl access.
* **AWS Native Tools:** `CloudWatch` monitors AWS metrics and alarms (RDS, ALB, EC2), while `CloudTrail` records an API security audit log of every resource change.
* **Alerting:** Prometheus alert rules route through `Alertmanager` to notify our Slack channel and email when pods crash repeatedly or resource usage stays high.

#### Full Answer

For observability across our EKS microservices and AWS infrastructure, we rely on `Prometheus` and `Grafana` for metrics and alerting, the `ELK` stack (Elasticsearch, Fluent Bit, Kibana) for centralized application logs, and `CloudWatch` / `CloudTrail` for AWS metrics and auditing.

**1. Metrics & Dashboards (Prometheus + Grafana)**

* **How Metrics Are Collected:** Prometheus runs on a pull-based model inside EKS, discovering pods and nodes dynamically (ServiceMonitor annotations) and scraping metrics from `node-exporter` (host CPU, memory, disk), `kube-state-metrics` (pod statuses, replica counts), `cAdvisor` (container resource usage), and application /metrics endpoints.
* **Key Grafana Dashboards:** We visualize both infrastructure health (node CPU/memory utilization, disk I/O, Pending or CrashLoopBackOff pods, Karpenter node counts) and application health (request rate, 4xx/5xx error rates, p95 response latency, and pod CPU/memory compared against configured requests and limits).
* **Troubleshooting "No Data" in Grafana:** If a panel suddenly shows no data, I check the time range and Grafana datasource connection first, then open Prometheus Targets to see if the scrape target is DOWN, verify ServiceMonitor labels match the Service, and confirm the pod's /metrics port is reachable.

**2. Centralized Logging (ELK Stack) & AWS Monitoring**

* **Container Log Flow:** Applications log JSON to stdout/stderr. A `Fluent Bit` DaemonSet runs on every EKS node, collects container logs with Kubernetes metadata (namespace, pod, container), and ships them to **Elasticsearch**, where developers and DevOps search errors in **Kibana** without needing direct kubectl logs access on production clusters.
* **CloudWatch vs CloudTrail:** **CloudWatch** tracks AWS operational performance (metrics, alarms, and logs for RDS, ALB, NAT Gateway, or EC2), whereas **CloudTrail** is the AWS security audit trail recording every API call (who deleted or modified a resource, when, and from which IP).

**3. Alerting (Alertmanager)**

We set up alert rules in Prometheus and use `Alertmanager` to send notifications to our team Slack channel or email. For example, we configure alerts for when pods stay down or repeatedly restart (CrashLoopBackOff), or when node CPU/memory stays high for a few minutes.

---

### 10. Walk through a Critical Production P1 Incident You Resolved
Category: Scenarios & Behavioral

Prompt: Use this response when the interviewer asks variations of:
• Tell me about a critical P1 production outage or the most challenging issue you fixed.
• If production goes down and users start getting 5xx errors, what steps do you follow from alert to resolution?

Pick one scenario below that you are most comfortable walking through so everyone does not tell the exact same story in interviews.

#### Short Answer (30 Seconds)

* **Core P1 Playbook:** Confirm user impact first, find the quick root cause, restore service immediately, and then put permanent fixes in place.
* **Scenario 1 (OOMKilled 503s):** Memory hit 100% (`OOMKilled` Exit 137) under peak load; bumped Helm memory limits and replicas fast, then devs optimized heavy payloads.
* **Scenario 2 (Post-Release 504s):** Slow query in new green slot spiked RDS CPU; flipped our Blue-Green Cutover job back to warm blue within seconds during the bake window.
* **Scenario 3 (Pending Surge):** `Karpenter` NodePool hit its max CPU cap during a spike; raised the NodePool limit so new EC2 nodes launched within a minute.
* **Scenarios 4 & 5 (RDS Connections / DiskPressure):** Capped per-pod DB pools via Helm and scaled RDS, or cleared evicted pods and added ephemeral storage limits.

#### Full Answer

Whenever a P1 incident hits, my focus is always: **confirm impact -> find the quick root cause -> restore service first -> fix and prevent it permanently**. Below are five real scenarios from our stack that you can use:

**Scenario 1: 503 Errors From OOMKilled Pods During Peak Traffic**

* **Issue & Detection:** During peak hours, users hit 503 errors and Prometheus/Alertmanager alerted on repeated pod restarts.
* **Investigation:** Grafana showed pod memory jumping to 100%, kubectl describe pod confirmed `OOMKilled` (Exit Code 137), and Kibana (ELK) logs showed large request payloads exhausting pod memory.
* **Fix & Prevention:** Restored service quickly by bumping memory requests/limits and increasing replicas via Helm. Afterward, shared the crash logs with developers to optimize the heavy query and added memory warning alerts before pods hit OOM.

**Scenario 2: Slow API & 504 Timeouts Right After a Release (Blue-Green Rollback)**

* **Issue & Detection:** About 10 minutes after cutting over a production release to green, Grafana showed response times spiking and users seeing 504 Gateway Timeout errors.
* **Investigation:** Kibana logs showed new green pods timing out on a slow database query introduced in the release, while CloudWatch showed RDS CPU spiking.
* **Fix & Prevention:** Because blue was still warm during our bake window, we immediately ran our Blue-Green Cutover job back to blue (or `helm rollback`), bringing latency back to normal within seconds. Developers fixed the DB query before re-deploying.

**Scenario 3: Pods Stuck in Pending at Peak Load (Karpenter Node Limit)**

* **Issue & Detection:** During a sudden traffic surge, HPA tried scaling pods up from 3 to 10, but new pods stayed stuck in Pending and Alertmanager fired pod-pending and latency alerts.
* **Investigation:** kubectl describe pod showed Insufficient cpu, and `Karpenter` controller logs showed our `NodePool` had hit its configured max CPU/node limit, stopping new EC2 nodes from launching.
* **Fix & Prevention:** Raised the NodePool max limit so Karpenter provisioned new nodes within a minute and traffic stabilized. Afterward, audited all production NodePool caps against peak traffic projections.

**Scenario 4: 500 Errors From RDS Connection Limit Exhaustion**

* **Issue & Detection:** Microservice endpoints started throwing 500 errors during high traffic, triggering our Alertmanager high error-rate alert.
* **Investigation:** Kibana (ELK) logs showed too many connections errors when connecting to RDS. Checking CloudWatch confirmed RDS `DatabaseConnections` had maxed out because HPA scaled pod replicas up rapidly and opened more connections than the DB size supported.
* **Fix & Prevention:** Coordinated with the dev team to cap per-pod DB connection pool limits cleanly via Helm and scaled up the RDS instance class via Terraform (monitoring DatabaseConnections in CloudWatch with an early warning alarm).

**Scenario 5: Pods Evicted Due to EKS Node DiskPressure**

* **Issue & Detection:** One service suddenly lost healthy replicas and started returning 503 errors, firing Alertmanager pod-down alerts.
* **Investigation:** kubectl get pods showed several pods in **Evicted** status, and kubectl describe node showed `DiskPressure` caused by verbose debug logs or temporary files filling up ephemeral node disk space.
* **Fix & Prevention:** Cleaned up evicted pods so Kubernetes rescheduled fresh pods cleanly onto healthy nodes, disabled unnecessary verbose debug logging in production config, and set ephemeral storage requests/limits in the Helm chart.

---

### 11. Explain Kubernetes Control Plane Architecture, Workloads & Probes
Category: Kubernetes

Prompt: Use this response when the interviewer asks variations of:
• Explain Kubernetes Control Plane and Worker Node architecture (etcd, API server, kubelet, kube-proxy).
• What is the difference between a Deployment, StatefulSet, DaemonSet, and ReplicaSet?
• Explain livenessProbe vs readinessProbe vs startupProbe and what happens when each fails.

Visual Diagram: ![Explain Kubernetes Control Plane Architecture, Workloads & Probes](diagrams/kubernetes-architecture-probes.png)

#### Short Answer (30 Seconds)

* **Control Plane (Managed EKS):** `kube-apiserver` handles API requests, `etcd` stores cluster state, `kube-scheduler` places pending pods, and controller-manager reconciles desired state.
* **Worker Nodes:** `kubelet` runs pods and health probes, `kube-proxy` handles Service network rules, and containerd runs the containers.
* **Workload Types:** Deployments manage stateless microservices, StatefulSets provide ordered pod names and dedicated PVCs, and DaemonSets run one agent pod per node.
* **Probes:** Startup probe protects slow boots, readiness probe pulls failing pods out of traffic without restarting, and liveness probe restarts stuck containers.

#### Full Answer

Understanding how the `Kubernetes` Control Plane, workload controllers, and health probes interact helps us deploy services reliably and debug issues quickly on `EKS`.

**1. Cluster Architecture (Control Plane & Worker Nodes)**

* **Control Plane (Managed by AWS on EKS):**
  * **kube-apiserver:** The central front door for all `kubectl`, CI/CD, and internal cluster requests; validates and writes cluster state.
  * **etcd:** The distributed key-value database (`etcd`) storing all Kubernetes cluster state and configuration.
  * **kube-scheduler:** Watches newly created Pending pods and assigns each pod to the best worker node based on CPU/memory requests, taints, and affinity rules.
  * **kube-controller-manager:** Runs background reconciliation loops (such as the Deployment and Node controllers) to make sure actual cluster state matches desired state. If a worker node goes down, the controller marks its pods unhealthy after the grace period and schedules replacements onto healthy nodes.
* **Worker Nodes (Data Plane):**
  * **kubelet:** The node agent (`kubelet`) that watches API server instructions, pulls container images, runs health probes, and reports pod status back.
  * **kube-proxy:** Maintains network rules (`kube-proxy`) on each node so Service ClusterIP traffic routes properly to backend Pod IPs.
  * **Container Runtime:** Runs the containers on the node (containerd).

**2. Deployment vs StatefulSet vs DaemonSet (and ReplicaSet)**

* **Deployment (and ReplicaSet):** Used for **stateless microservices** where every pod is interchangeable with random pod names. A Deployment manages updates and rollbacks by controlling underlying **ReplicaSets**, which keep the desired number of identical pods running.
* **StatefulSet:** Used for **stateful workloads** (like databases or queues) that need stable ordered pod names (pod-0, pod-1), dedicated per-pod persistent volumes (`PVC`), and predictable startup/shutdown order.
* **DaemonSet:** Ensures **one pod runs automatically on every worker node** in the cluster (or matching nodes), used for infrastructure agents like `Fluent Bit` log collectors or Prometheus node-exporter.

**3. Liveness vs Readiness vs Startup Probes**

* **startupProbe:** Runs only while a slow-starting application boots up, disabling liveness and readiness checks until startup succeeds so slow containers do not get killed prematurely.
* **readinessProbe:** Checks whether a running container is ready to accept traffic. If it fails, Kubernetes keeps the container running (Running, 0/1 READY) and removes its Pod IP from Service Endpoints so users never hit it until it recovers.
* **livenessProbe:** Checks whether the container is still alive or deadlocked. If it fails repeatedly, kubelet **restarts the container** automatically (`CrashLoopBackOff` if it keeps crashing).

---

### 12. Explain Kubernetes Traffic Flow, Service Types & EKS Scaling
Category: Kubernetes

Prompt: Use this response when the interviewer asks variations of:
• Walk through the end-to-end request flow (Route 53 -> ALB -> Ingress -> Pod)
• What is the difference between ClusterIP, NodePort, and LoadBalancer services?
• How does autoscaling (HPA and Karpenter) work in your EKS cluster?

Visual Diagram: ![Explain Kubernetes Traffic Flow, Service Types & EKS Scaling](diagrams/kubernetes-traffic-scaling.png)

#### Short Answer (30 Seconds)

* **Request Path:** User traffic hits Route 53 DNS, terminates TLS at the public `ALB`, follows Kubernetes `Ingress` rules, and routes straight to private Pod IPs via IP target mode.
* **Service Types:** Internal pods talk over `ClusterIP`, avoiding costly per-service LoadBalancer resources by sharing one ALB Ingress, with NodePort kept for debugging.
* **Pod Scaling:** `HorizontalPodAutoscaler` adds or removes pod replicas automatically based on CPU and memory usage against Helm requests and limits.
* **Node Scaling:** When pods sit Pending on full nodes, `Karpenter` provisions right-sized EC2 worker nodes in seconds and terminates idle ones when traffic drops.

#### Full Answer

**1. End-to-End Request Flow on AWS EKS**

When an external user hits our application domain:
1. **Route 53 (DNS):** An Alias A record resolves our custom domain to the public-facing **AWS Application Load Balancer (ALB)** sitting in our public subnets.
2. **ALB, Ingress & Pods:** The `ALB` terminates HTTPS/TLS using an ACM certificate and forwards the request based on host/path rules defined in our Kubernetes `Ingress` resource (managed by the **AWS Load Balancer Controller**). Using **IP target mode**, the ALB routes traffic straight to healthy Pod IPs in our private subnets (allocated by the AWS VPC CNI), skipping extra node hops.

**2. ClusterIP vs NodePort vs LoadBalancer**

* **ClusterIP (Default):** Exposes the service on an internal cluster IP only. Microservices inside `EKS` communicate with each other over `ClusterIP`, and we connect it to Ingress to expose HTTP/HTTPS APIs externally through a single shared ALB.
* **NodePort:** Opens a static port (30000-32767) on every worker node IP and forwards traffic to the Pods. We avoid exposing `NodePort` directly in production and mostly use it only for debugging.
* **LoadBalancer:** Provisions a separate cloud Load Balancer for each service. We avoid creating a `LoadBalancer` per microservice because it becomes costly quickly; instead we route HTTP/HTTPS services through one shared ALB via Ingress.

**3. EKS Scaling (HPA + Karpenter)**

We handle scaling at two layers:
* **Pod Scaling (HPA):** `HorizontalPodAutoscaler` automatically increases or decreases pod replicas based on CPU and memory utilization, using the requests and limits defined in our `Helm` charts.
* **Node Scaling (Karpenter):** When HPA adds pods and existing nodes run out of capacity so pods sit in Pending state, `Karpenter` automatically launches right-sized EC2 worker nodes in our private subnets within seconds, and consolidates or terminates underutilized nodes once traffic drops to save cost.

---

### 13. Explain How You Troubleshoot Common Kubernetes Issues (502/503, CrashLoopBackOff, OOMKilled, Pending)
Category: Kubernetes

Prompt: Use this response when the interviewer asks variations of:
• Pods are in Running state, yet users get 502 / 503 errors. How do you debug?
• How do you troubleshoot CrashLoopBackOff vs ImagePullBackOff?
• How do you handle OOMKilled or pods stuck in Pending state?

Visual Diagram: ![Explain How You Troubleshoot Common Kubernetes Issues (502/503, CrashLoopBackOff, OOMKilled, Pending)](diagrams/kubernetes-troubleshooting.png)

#### Short Answer (30 Seconds)

* **Running Pods With 502/503s:** Verify pods are 1/1 READY and registered in `kubectl get endpoints`, check Service targetPort, inspect ALB Target Group/Security Groups, and check logs.
* **CrashLoop vs ImagePull:** For crashes, run `kubectl describe pod` and `kubectl logs --previous` for missing secrets or DB failures; for image pull errors, check ECR tag typos or node IAM permissions.
* **OOMKilled (Exit 137):** Verify memory trends in Grafana and logs in Kibana, raise Helm memory requests and limits if legitimate, and coordinate with devs for leaks.
* **Stuck in Pending:** Check `kubectl describe pod` events for insufficient node capacity while `Karpenter` scales out, or mismatched nodeSelectors, taints, and PVCs.

#### Full Answer

**1. Pods Show Running, But Users Get 502 / 503 Errors**

When pods look healthy in Kubernetes yet users hit 502/503 externally, I trace the path step by step:
1. **Check Readiness & Endpoints:** Run `kubectl get pods` to verify READY is 1/1 (a Running pod failing its readinessProbe stays out of traffic) and check `kubectl get endpoints` to confirm Pod IPs are registered and Service label selectors match the Pod labels.
2. **Check Ports & ALB Target Group:** Verify the Service port/targetPort matches the container's listening port, then check the AWS ALB Target Group health checks and make sure the node/pod Security Group permits traffic from the ALB Security Group.
3. **Check App Logs:** Inspect `kubectl logs` or Kibana (ELK) for runtime crashes or downstream RDS connection timeouts.

**2. CrashLoopBackOff vs ImagePullBackOff**

* **CrashLoopBackOff:** The container started but keeps crashing and restarting. I run `kubectl describe pod` to see events/exit code and `kubectl logs --previous` to read the crash log from the previous container run (usually a missing env variable/secret, failed DB startup connection, or a strict livenessProbe killing a slow-starting app).
* **ImagePullBackOff:** Kubernetes could not download the image from ECR. I check kubectl describe pod events for wrong image name/tag typos or missing EKS node IAM permissions to pull from ECR.

**3. OOMKilled (Exit Code 137)**

When kubectl describe pod shows `OOMKilled`, the container used more memory than its configured memory limit. I verify memory trends in Grafana and logs in Kibana, increase the memory requests/limits in the `Helm` chart if the workload genuinely needs more memory, and work with developers if there is a memory leak.

**4. Pods Stuck in Pending State**

When a pod stays in Pending, the scheduler cannot place it on a node. I check kubectl describe pod events: most often existing nodes lack CPU/memory while `Karpenter` spins up a new node, or a nodeSelector, taint/toleration, or PVC issue is preventing scheduling.

---

### 14. Explain Jenkins Architecture, Pipeline Types, Helm Chart Structure & GitOps (ArgoCD)
Category: CI/CD, Docker & Git

Prompt: Use this response when the interviewer asks variations of:
• Explain your Jenkins Master-Agent architecture and how you debug agent-specific build failures.
• What is the difference between Declarative and Scripted pipelines in Jenkins?
• Explain the structure of a Helm chart and how you deploy releases with it.
• Do you have experience with GitOps tools like ArgoCD?

Visual Diagram: ![Explain Jenkins Architecture, Pipeline Types, Helm Chart Structure & GitOps (ArgoCD)](diagrams/jenkins-helm-gitops.png)

#### Short Answer (30 Seconds)

* **Controller & Agents:** Our lightweight `Jenkins` Controller manages UI, credentials, webhooks, and shared libraries, while EC2 build agents execute jobs via labels.
* **Agent Debugging:** If a build fails on one specific agent, I check agent connectivity, disk space with `df -h`, stale workspaces, tool versions, and IAM permissions.
* **Declarative + Helm Layout:** Repo Jenkinsfiles use Declarative syntax calling shared-library Groovy helpers, deploying standardized `Helm` charts (Chart.yaml, env values, templates/).
* **ArgoCD / GitOps Framing:** Our live pipelines use push-based Jenkins plus Helm for RBAC-gated Blue-Green cutovers, while understanding pull-based `ArgoCD` cluster sync concepts.

#### Full Answer

In our stack, we use `Jenkins` as our central CI/CD orchestrator and `Helm` to package and deploy all microservice workloads onto `EKS`.

**1. Jenkins Master-Agent Architecture & Debugging Agent Failures**

* **Controller (Master) & Build Agents:** Our Jenkins **Controller** stays lightweight, managing the web UI, RBAC access, encrypted credentials, webhooks, and shared libraries without running heavy builds itself. Actual builds execute on dedicated **Jenkins Agents** (EC2 instances connected over SSH/JNLP with `Docker`, `Trivy`, `kubectl`, and Helm pre-installed), routed via agent labels.
* **Agent-Specific Build Failure Debugging:** If a pipeline passes normally elsewhere yet fails on one specific agent, I check agent connectivity and offline logs in Jenkins first, then SSH/connect to that agent to verify disk usage (`df -h` for full Docker cache), stale workspaces, tool version mismatches, or whether its EC2 `IAM Role` / network access matches the working agents.

**2. Declarative vs Scripted Pipelines**

* **Declarative Pipeline:** Uses a structured pipeline block (`agent`, `stages`, and `post` actions) with built-in syntax validation, cleaner post-build notifications, and easier readability. All of our microservice **Jenkinsfiles standardize on Declarative syntax** calling standardized steps from our shared library.
* **Scripted Pipeline:** Uses pure Groovy inside a node block (if/else, loops, try/catch). We restrict Groovy scripting mostly inside our **Jenkins shared library** helper functions so per-repo Jenkinsfiles stay short and consistent.

**3. Helm Chart Structure**

Each microservice uses a standardized **Helm chart** with Chart.yaml (chart metadata/version), environment-specific values files (like values-dev.yaml and values-prod.yaml), and a templates/ directory containing parameterized Kubernetes manifests (Deployment, Service, Ingress, HPA). Our Jenkins CD pipeline deploys and rolls back releases cleanly across environments by passing the corresponding environment values file to Helm.

#### GitOps & ArgoCD Framing

If asked about **GitOps or ArgoCD**, answer clearly and honestly:
* **Concept:** Unlike push-based CD (where Jenkins runs `helm upgrade` directly against the cluster), GitOps uses an in-cluster pull controller like `ArgoCD` watching a Git config repo and automatically syncing cluster state whenever Git changes or drift occurs.
* **Our Project Framing:** *"In our production stack we use push-based CD with Jenkins shared libraries and Helm because our production cutover relies on RBAC-gated Jenkins Blue-Green cutover and cleanup jobs. I understand how ArgoCD works conceptually (repo sync, Application manifests, and drift detection), though our current live production pipelines standardize on Jenkins + Helm."*

---

### 15. Explain your Blue-Green Deployment Strategy in EKS (and Rolling / Canary differences)
Category: Kubernetes

Prompt: Use this response when the interviewer asks variations of:
• Which Kubernetes deployment strategy do you use (Rolling Update, Blue-Green, Canary) and how does it work?
• How does Jenkins detect the live slot (blue or green) and update Helm without affecting live traffic?
• How does traffic cutover, rollback, and cleanup work in ALB Ingress?

Visual Diagram: ![Explain your Blue-Green Deployment Strategy in EKS (and Rolling / Canary differences)](diagrams/blue-green-deployment.png)

#### Short Answer (30 Seconds)

* **Single Prod EKS Setup:** Both blue and green slots run inside the prod cluster behind one `ALB` Ingress, sharing one RDS database with backward-compatible schemas.
* **Safe Inactive Deploy:** Jenkins reads live activeSlot via `helm get values`, upgrades the inactive slot with `helm upgrade --wait`, and runs smoke checks untouched by live users.
* **Cutover & Instant Rollback:** A separate RBAC Cutover job flips ALB traffic weights cleanly, leaving the old slot warm 30 to 60 minutes for instant `helm rollback`.
* **Cleanup & Alternatives:** A Cleanup job scales the old slot to zero after baking; Rolling Update swaps pods in-place while Canary shifts partial traffic percentages.

#### Full Answer

We run three separate `EKS` clusters (dev, staging, and prod). Dev and staging deploy directly via `Helm`, while **Blue-Green happens inside the prod EKS cluster** (not across two separate clusters). We standardize on **Blue-Green** in production for zero-downtime releases and instant rollback.

**1. How Jenkins & Helm Deploy the Inactive Slot**

Inside the microservice's Helm chart (values-prod.yaml), we configure two deployment and service slots (app-blue / app-blue-svc and app-green / app-green-svc) behind one shared `ALB` Ingress, controlled by `activeSlot` (blue or green).

1. **Detecting Live State:** Before deploying, the Jenkins deployment job queries the live release with `helm get values` to read the current activeSlot and live imageTag (for example, blue is live), and automatically targets the opposite slot (green).
2. **Deploying Green Safely:** Jenkins runs `helm upgrade`, pinning blue's running tag unchanged while setting green.imageTag=<new-tag>, green.replicas=3, and keeping activeSlot: blue. Adding `--wait` ensures green pods pass their **startupProbe and readinessProbe**. We then run smoke tests against green (via an internal Service or preview route) while blue serves 100% of live traffic untouched.
3. **How Shared RDS & Storage Work:** Because our microservices are stateless, running blue and green side by side avoids EBS volume (PVC) lock conflicts, and both slots connect to the **same production RDS database** so data never goes out of sync. Smoke tests on green run read/health checks or use dedicated test records so live data is not polluted, and any schema changes are made **backward-compatible** (adding new nullable columns first and dropping old columns only in a later release) so both versions work safely against RDS and rollback stays clean.

**2. Traffic Switch, Rollback & Delayed Cleanup (Separate Jobs)**

Instead of leaving a single Jenkins pipeline paused on a manual input step (which wastes build executors and risks timeouts), we split cutover and cleanup into separate controlled jobs:

* **Cutover Job:** Once smoke checks pass, during our production release window a lead triggers the **Cutover job** (restricted by Jenkins RBAC), which runs helm upgrade -f values-prod.yaml keeping both tags pinned and flipping activeSlot=green. The **AWS Load Balancer Controller** sees the updated Ingress (alb.ingress.kubernetes.io/actions forward weights) and shifts ALB traffic from blue: 100, green: 0 to blue: 0, green: 100 with zero downtime.
* **Bake Window & Instant Rollback:** We keep blue running warm during a monitoring bake window (about 30 to 60 minutes) watching `Prometheus` and `Grafana`. If any errors appear, running `helm rollback` (or re-running the Cutover job back to blue) flips ALB traffic back in seconds without rebuilding.
* **Cleanup Job:** Once green stays healthy past the bake window, a separate **Cleanup job** scales blue.replicas=0 so idle nodes are freed cleanly.

**3. How Rolling Update & Canary Differ**

While we standardize on **Blue-Green** for production releases, the other two strategies work differently:
* **Rolling Update:** Replaces old pods with new pods gradually inside the same Deployment a few at a time, without standing up a full parallel slot.
* **Canary:** Shifts a small percentage of live traffic first (for example, 10% then 50% then 100%) to test the new version on real users before moving everyone over.

---

### 16. Explain Docker Image Optimization, Non-Root Containers & Dockerfile Instructions
Category: CI/CD, Docker & Git

Prompt: Use this response when the interviewer asks variations of:
• How do you optimize Dockerfiles and reduce Docker image sizes (using multi-stage builds and layer caching)?
• Why should containers run as a non-root USER, and how do you enforce it?
• What is the difference between CMD vs ENTRYPOINT and COPY vs ADD?

Visual Diagram: ![Explain Docker Image Optimization, Non-Root Containers & Dockerfile Instructions](diagrams/docker-multistage-optimization.png)

#### Short Answer (30 Seconds)

* **Multi-Stage Shrink:** Stage 1 builds with full SDKs, and Stage 2 copies only the compiled artifact (`COPY --from=builder`) onto alpine or distroless, shrinking images to 150–300 MB.
* **Fast Layer Caching:** We use `.dockerignore`, copy dependency manifests and install packages before copying application source, and combine cleanup into clean RUN layers.
* **Non-Root Security:** Containers never stay as root (UID 0); we create and set a least-privilege `USER appuser` so our Trivy config scans pass cleanly.
* **Key Instructions:** `ENTRYPOINT` sets the main executable while `CMD` provides overridable default arguments, and we prefer predictable `COPY` over ADD.

#### Full Answer

We optimize our Dockerfiles across microservices to make Jenkins builds faster, reduce ECR storage costs, speed up pod pull times on EKS, and shrink our security attack surface.

**1. Shrinking Image Size & Speeding Up Builds**

* **Multi-Stage Builds:** We separate build dependencies from the final runtime image. For example, Stage 1 uses a full build image (like Maven/JDK or Node SDK) to compile the app, and Stage 2 starts from a minimal runtime base (alpine, -slim, or distroless) and copies only the compiled JAR or build output using `COPY --from=builder`. That keeps compilers, source files, and build caches out of production images, shrinking images from over 1 GB down to roughly 150-300 MB (and cutting down Trivy CVEs significantly).
* **Layer Caching Order:** We copy only dependency manifest files first (pom.xml, package-lock.json, requirements.txt) and run dependency installation *before* `COPY . .` of the application source code. That way, when only application code changes, `Docker` reuses the cached dependency layer instead of re-downloading libraries on every build.
* **Clean Build Context & Layers:** We add a `.dockerignore` file (excluding .git, node_modules, tests, and logs) so unneeded files stay out of the build context, and chain package-install and cache-cleanup commands in a single RUN layer.

**2. Running Containers as Non-Root (USER)**

By default, containers run as root (UID 0). If a container process gets compromised, running as root increases security risk on the host node, and our Trivy config scan flags Dockerfiles missing a non-root user. We create a dedicated non-privileged user/group in the Dockerfile and set `USER appuser` before starting the application so containers run with least privilege.

**3. CMD vs ENTRYPOINT & COPY vs ADD**

* **CMD vs ENTRYPOINT:** `ENTRYPOINT` sets the main executable that always runs when the container starts, while `CMD` provides default arguments (or a fallback command) that can easily be overridden on docker run. Using them together (for example, ENTRYPOINT ["java", "-jar", "app.jar"] with default flags in CMD) keeps startup predictable while still letting us pass custom runtime flags cleanly.
* **COPY vs ADD:** We always prefer `COPY` for copying local files into an image because it is explicit and predictable; `ADD` has extra hidden behavior like auto-extracting tar archives and downloading remote URLs.

---

### 17. Explain Terraform Meta-Arguments, Lifecycle Rules & Taint vs Replace
Category: AWS & Terraform

Prompt: Use this response when the interviewer asks variations of:
• What is the difference between count and for_each in Terraform?
• Explain Terraform meta-arguments like depends_on, dynamic blocks, and lifecycle rules.
• What is terraform taint, and how does it differ from terraform apply -replace or terraform import?

#### Short Answer (30 Seconds)

* **count vs for_each:** We use `count` only for simple 0/1 flags and prefer `for_each` over maps or sets so removing one entry does not shift indexes or recreate other resources.
* **depends_on & dynamic:** `depends_on` sets explicit ordering when Terraform cannot infer dependencies automatically, and dynamic blocks avoid duplicating nested HCL blocks.
* **lifecycle Guardrails:** create_before_destroy avoids downtime during replacements, prevent_destroy protects prod databases/state, and ignore_changes skips autoscaled counts.
* **taint vs -replace:** Modern Terraform replaces deprecated `terraform taint` with `terraform apply -replace` to cleanly recreate broken resources in one step.

#### Full Answer

When writing reusable `Terraform` modules, we rely on built-in meta-arguments and lifecycle rules so infrastructure changes stay safe, readable, and predictable.

**1. count vs for_each**

* **count:** Creates a set number of identical resources indexed by numbers (0, 1, 2). We use `count` only for simple conditional flags (like count = var.enable_monitoring ? 1 : 0), because if you remove an item from the middle of a list, Terraform shifts all following index numbers and recreates healthy resources unnecessarily.
* **for_each:** Iterates over a map or set of unique strings and tracks each resource by its **key name** rather than numeric index. We strongly prefer `for_each` for subnets, security group rules, and IAM policies so adding or removing one entry leaves all other resources untouched.

**2. depends_on & Dynamic Blocks**

* **depends_on:** Terraform builds its dependency graph automatically whenever one resource references an attribute of another. We add `depends_on` only when a hidden dependency exists without a direct attribute reference (for example, waiting for an IAM policy attachment before creating an EKS add-on).
* **dynamic Blocks:** Help loop cleanly over repeated nested blocks inside a resource (such as multiple ingress rule blocks inside a Security Group) instead of copy-pasting duplicate HCL blocks.

**3. lifecycle Block**

We use the `lifecycle` block to protect critical production infrastructure from accidental downtime:
* **create_before_destroy:** Provisions the replacement resource first and updates references before destroying the old one, preventing downtime during updates like Launch Template or Security Group replacements.
* **prevent_destroy:** Causes Terraform to error out and block execution if someone tries to accidentally destroy critical stateful resources like production `RDS` databases or the S3 state bucket.
* **ignore_changes:** Tells Terraform to ignore drift on specific attributes managed outside Terraform (such as Auto Scaling Group desired capacity adjusted dynamically at runtime).

**4. terraform taint vs -replace (and import)**

When a single resource is broken inside AWS and needs to be destroyed and recreated on the next run, older Terraform versions used `terraform taint`, which marked that resource in state. In modern Terraform, terraform taint is deprecated in favor of running `terraform apply -replace`, which cleanly schedules recreation in a single plan/apply without modifying the state file separately. (By contrast, `terraform import` is used to bring existing unmanaged AWS resources into state, not to recreate broken ones.)

---

### 18. Explain Secrets Management Across Jenkins, Kubernetes & AWS
Category: CI/CD, Docker & Git

Prompt: Use this response when the interviewer asks variations of:
• Where do you store secrets in Jenkins pipelines, and how do you keep them out of build logs?
• How does Jenkins authenticate to AWS/ECR without storing static access keys?
• How do you manage secrets in Kubernetes (ConfigMap vs Secret, AWS Secrets Manager)?
• If a developer accidentally pushes an AWS key or secret to Git, what do you do?

Visual Diagram: ![Explain Secrets Management Across Jenkins, Kubernetes & AWS](diagrams/secrets-management.png)

#### Short Answer (30 Seconds)

* **Never in Git:** Plain passwords, API tokens, and AWS keys are never committed to Git repos, Dockerfiles, or Helm values files.
* **Jenkins Auth:** Pipeline tokens stay encrypted in Jenkins Credentials Manager inside masked `withCredentials` blocks, while EC2 agents use an attached `IAM Role` instead of static AWS keys.
* **EKS Runtime Secrets:** Non-sensitive config goes in `ConfigMap`, while production credentials stay in `AWS Secrets Manager` and sync into Kubernetes Secrets via `External Secrets Operator`.
* **Accidental Git Push:** Immediately revoke and rotate the leaked key in IAM first, clean Git commit history, and enforce `trivy fs` secret scanning on PRs.

#### Full Answer

We never store plain passwords, API tokens, or AWS credentials anywhere in Git repositories, Dockerfiles, or Helm values.yaml files.

**1. Jenkins Pipelines & AWS Authentication**

* **Pipeline Secrets:** Service tokens and passwords needed during builds (such as GitHub or SonarQube tokens) are stored encrypted in **Jenkins Credentials Manager** and loaded inside `withCredentials` blocks, so `Jenkins` automatically masks secret values in console logs.
* **No Static AWS Keys:** For pushing images to ECR or running Terraform and Helm against EKS, we attach an **IAM Role** directly to the Jenkins agent (EC2 Instance Profile) instead of storing long-lived AWS access keys and secret keys in Jenkins.

**2. Kubernetes (ConfigMap vs Secret & AWS Secrets Manager)**

* **Separation:** In `Kubernetes`, non-sensitive configuration (like ports, feature flags, or service URLs) goes into a `ConfigMap`, while sensitive credentials go into a `Secret`.
* **Production Secrets Storage (AWS Secrets Manager + External Secrets Operator):** Actual production credentials (such as RDS passwords and third-party API keys) are stored securely in `AWS Secrets Manager`. Inside EKS, `External Secrets Operator` (ESO) syncs those values automatically into Kubernetes Secrets so secrets are never committed to source control.

**3. Accidental Secret Pushed to Git**

If a developer accidentally commits an API key or AWS credential to Git:
1. **Revoke and Rotate Immediately:** First, revoke/rotate that credential in AWS IAM (or the provider) right away, since simply making a new commit or `git revert` still leaves the key in Git history.
2. **Clean History & Enforce Scanning:** Remove the secret from commit history, notify security/the team, and ensure Trivy filesystem secret scanning (`trivy fs`) is enforced on PRs so secrets get blocked before merging.

---

### 19. Explain your Terraform Multi-Environment Setup & Jenkins CI/CD Pipeline
Category: AWS & Terraform

Prompt: Use this response when the interviewer asks variations of:
• How do you separate dev, staging, and prod in Terraform? Why separate folders vs CLI workspaces?
• How have you integrated Terraform into your Jenkins CI/CD pipeline?
• How do you pass .tfvars and apply changes safely across environments?
• How do you prevent accidental resource destruction during Terraform pipeline deployments?

Visual Diagram: ![Explain your Terraform Multi-Environment Setup & Jenkins CI/CD Pipeline](diagrams/terraform-multi-environment.png)

#### Short Answer (30 Seconds)

* **Single Branch + Env Folders:** Our Terraform repo uses one `master` branch with reusable modules alongside separate dev, staging, and prod folders.
* **Isolated State & Vars:** Each environment folder has its own backend.tf pointing to an isolated `S3` state file and its own `terraform.tfvars`, preventing cross-env mistakes.
* **PR Check (CI):** On PRs into master, Jenkins moves into the changed folder and runs fmt, validate, trivy config, and `terraform plan`, posting the diff to the PR.
* **Controlled Apply (CD):** After two-admin approval, dev and staging run `terraform apply` automatically, while prod pauses on a fresh plan for manual admin approval.

#### Full Answer

For our infrastructure code, we separate environments cleanly at the directory and state level and run all changes through `Jenkins` rather than running manual applies from local laptops.

**1. Single Branch (master) + Separate Environment Folders**

Unlike application microservice repos that promote across `dev`, `staging`, and `master` branches, our `Terraform` repository uses **one single main branch (master)** with short-lived feature branches. We keep reusable **Terraform modules** (modules/vpc, modules/eks, modules/rds) alongside **separate folders per environment** (environments/dev/, environments/staging/, environments/prod/).

Each environment folder has its own main.tf, its own backend.tf pointing to an isolated `S3` state file (e.g., dev/terraform.tfstate, staging/terraform.tfstate, prod/terraform.tfstate), and its own `terraform.tfvars` for environment-specific values like instance types, node counts, and CIDRs. Keeping separate folders and state files prevents accidents like applying dev changes onto prod and avoids CLI workspace confusion.

**2. How the Jenkins Pipeline Runs & Uses .tfvars**

1. **PR Check (CI):** When an engineer updates an environment (for example, environments/dev/) on a feature branch and raises a PR into master, Jenkins switches into that changed environment folder (environments/${ENV}), where Terraform automatically picks up its backend.tf and terraform.tfvars. It runs terraform fmt -check, terraform validate, a `Trivy` IaC config scan (trivy config), and `terraform plan`, posting the plan diff directly back onto the PR.
2. **Controlled Apply (CD):** Every PR requires **two-admin approval** before merging into master. Once merged, Jenkins runs `terraform apply` automatically for dev and staging. When prod is updated, the pipeline generates a fresh terraform plan and pauses at a **manual approval step** so an admin inspects the exact plan output (checking there are no unexpected deletions) before allowing terraform apply to run.

---

### 20. Explain Common Linux & EC2 Server Troubleshooting (SSH, CPU, Disk/Inodes, Ports)
Category: Linux & Monitoring

Prompt: Use this response when the interviewer asks variations of:
• An EC2 instance is running, but you cannot SSH into it. How do you troubleshoot?
• How do you debug 100% CPU utilization or a slow Linux server?
• What is the difference between df -h and df -i, and what if disk shows free space yet says 'No space left on device'?
• How do you check which process is running on a port?

#### Short Answer (30 Seconds)

* **Unable to SSH:** Check Security Group port 22, NACL, and route tables, verify 2/2 AWS status checks, and use `SSM Session Manager` or rescue EBS volume attach if key permissions broke.
* **High CPU:** Pinpoint the top process via `top` or `ps aux`, check uptime load average, read service logs with journalctl, and restart runaway processes if needed.
* **Disk Usage (df -h vs df -i):** `df -h` tracks space (`du -sh` finds large folders, `lsof | grep deleted` catches open deleted logs), while `df -i` catches 100% inode exhaustion from tiny files.
* **Listening Ports:** Find which process owns a port with `ss -tulnp` or `lsof -i :8080`, and test locally via curl before debugging firewalls.

#### Full Answer

**1. Unable to SSH Into an EC2 Instance**

I check network access, AWS instance health, and OS authentication in order:
1. **Network & Firewall:** Verify the instance **Security Group** allows inbound port 22 from my IP/bastion/VPN, check the subnet **NACL** allows both inbound 22 and outbound ephemeral return traffic, and verify the route table (for private subnet instances, connect via a bastion host or **AWS SSM Session Manager** rather than direct public IP).
2. **Instance Health:** In the AWS Console, check the instance state is running and passes both **2/2 status checks**, and inspect the System Log if boot failed.
3. **Key & Permissions:** Confirm the right .pem key and OS username (ec2-user or ubuntu). If .ssh directory permissions (700) or authorized_keys (600) were corrupted on the OS, connect via **SSM Session Manager** (if the SSM agent/IAM role is attached) or attach the root EBS volume to a temporary rescue instance to fix permissions without terminating the server.

**2. High / 100% CPU Troubleshooting**

* Run `top` (press P to sort by CPU) or `ps aux` (sorted by CPU) to pinpoint the process consuming CPU, and check `uptime` load average relative to CPU cores.
* Inspect that service's logs (journalctl -u <service> or application logs) to see whether it is stuck in an infinite loop, handling a sudden traffic spike, or running a runaway cron/batch job, then restart or kill the stuck process if needed.

**3. Disk Usage: df -h vs df -i (and Open Deleted Files)**

* `df -h` shows **disk space used** in human-readable sizes (GB/MB). If full, I run `du -sh /*` (or du -sh /var/*) to locate the largest directories/logs and clean them safely.
* `df -i` shows **inode usage** (total file count capacity). Even if df -h shows free GB left, df -i at 100% (caused by millions of tiny temp/session files) will cause *"No space left on device"* errors until those tiny files are deleted.
* Also, if a huge log file was deleted while still held open by a running process, df -h will not release the space until you inspect `lsof | grep deleted` and restart that service cleanly.

**4. Checking Open / Listening Ports**

To find which process is listening on a specific port (for example, 8080), I run `ss -tulnp` (or `lsof -i :8080` / netstat -tulnp), and test locally with curl -I localhost:8080 to verify whether the app itself is responding before checking external firewalls.

---

### 21. Explain your Trivy Scanning Strategy
Category: CI/CD, Docker & Git

Prompt: Use this response when the interviewer asks variations of:
• Tell me more about the Trivy scans you run in CI/CD
• What is scanned in the CI pipeline versus the centralized scanning pipeline?
• Why run a separate centralized scan if you already run Trivy in CI?

Visual Diagram: ![Explain your Trivy Scanning Strategy](diagrams/trivy-scanning-strategy.png)

#### Short Answer (30 Seconds)

* **Two-Level Purpose:** Fast CI PR gates keep vulnerable code and images out of `ECR`, while scheduled centralized scans track org-wide CVEs continuously after deployment.
* **Three CI Checks:** Every PR runs `trivy fs` (dependencies and secrets), `trivy config` (Docker/Helm misconfigurations), and `trivy image` (OS and app layers) on local builds.
* **Actionable CI Policy:** Builds fail only on fixable Critical and High CVEs using `--ignore-unfixed`, tracking accepted risks cleanly via .trivyignore or centrally.
* **Centralized Governance:** Independent scans capture all severities including zero-days, generate SARIF/SBOM reports, deduplicate across services, and open SLA-tracked `Jira` tickets.

#### Full Answer

In our setup, we run `Trivy` at two levels because they solve two different problems: **CI scans** act as a fast pre-merge gate to stop vulnerable code or images from ever reaching `ECR`, while our **centralized scanning pipeline** gives us continuous, org-wide visibility and remediation tracking across every repo and deployed image.

Both pipelines consume standardized Trivy steps from our `Jenkins` shared library so scanning logic and thresholds stay consistent across all microservices.

**What We Scan in the CI Pipeline (Pre-Merge Gate)**

The CI pipeline runs on every PR into `dev`, `staging`, and `master`. After unit tests and `SonarQube` static analysis pass, we build the Docker image locally on the Jenkins agent without pushing it to ECR, and run three focused Trivy checks:

1. **Filesystem Scan:** Runs `trivy fs` on the checked-out source repository before building. This checks language package manifests and lockfiles (like pom.xml, package-lock.json, or requirements.txt) for known dependency vulnerabilities, and also runs secret detection so hardcoded tokens, keys, or credentials never make it into an image or target branch.
2. **Dockerfile & Configuration Scan:** Runs `trivy config` across the Dockerfile, Helm charts, and Kubernetes manifests for security misconfigurations. For example, it catches images still running as root instead of a non-root user, unpinned :latest base image tags, exposed unnecessary ports, or overly permissive container capabilities.
3. **Built Image Scan:** Runs `trivy image` on the locally built Docker image before anything is pushed to ECR. This inspects both the OS-level packages inherited from the base image (like Alpine apk or Debian packages) and the application runtime libraries packaged inside the image layers.

For CI gating, we keep the check fast and actionable. We fail the build strictly on **Critical and High** severity vulnerabilities (specifically fixable ones where a patch exists), report the status directly back on the GitHub PR, and block merging until the developer resolves the issue on their feature branch. Running this exact gate on PRs into dev, staging, and master is important because even when application code does not change between promotions, newly disclosed CVEs against a base image or library get caught before moving to UAT or production.

**What We Scan in the Centralized Pipeline (Continuous Governance)**

Even with strict PR gates, CI alone has a blind spot: once an image is built and deployed to `EKS`, it might not get another PR for weeks, while new CVEs are published every day. At the same time, keeping full vulnerability reports scattered across individual Jenkins job logs makes security tracking very difficult across 20+ microservices.

To cover this, our centralized scanning pipeline runs on a scheduled basis independently of the application build and deployment pipelines:

1. **Scope:** It scans all active repositories as well as the actual container images stored in ECR, specifically prioritizing tags currently running in our dev, UAT (staging), and production environments.
2. **Depth:** Unlike CI, which stays lightweight by gating only on fixable Critical and High issues, the centralized scan captures **all severities** (Critical, High, Medium, and Low), includes **unfixed vulnerabilities** so we are aware of zero-days early, and generates structured outputs (JSON/SARIF and SBOMs) for compliance and audit visibility.
3. **Aggregation, Triage, and Remediation:** Instead of failing developer PRs, this pipeline ships all scan results into a **central vulnerability management platform**. That gives Security and DevOps one consolidated dashboard across all projects, handles deduplication when a common base-image CVE affects multiple services, supports **severity-based triage**, assigns service ownership, and creates or updates `Jira` tickets with remediation SLAs so teams can fix Medium/Low technical debt or zero-day exposure in planned sprints.

In short, the **CI scan** is our fast enforcement gate at PR time so bad builds never reach ECR, and the **centralized scan** is our continuous safety net and tracking layer after code is merged and deployed.

#### Handling Unfixed CVEs & False Positives

In CI, our Trivy step uses `--ignore-unfixed` so developer PRs are not permanently blocked when no upstream patch exists yet. For legitimate false positives or temporarily accepted risks, we maintain a version-controlled `.trivyignore` file (or track exemptions inside the central vulnerability management platform with a justification, approving owner, and expiry date) rather than letting teams skip security stages in their Jenkinsfile. Meanwhile, the centralized scan still flags those unfixed CVEs so we can review base-image swaps or runtime mitigations.

---

### 22. Explain how you use AI tools in your day-to-day DevOps work
Category: Scenarios & Behavioral

Prompt: Use this response when the interviewer asks variations of:
• How do you use AI tools (GitHub Copilot, Google Antigravity) in your daily work?
• Have you used AI coding tools for Terraform, Ansible, Jenkins, or scripting?
• How do you use AI during troubleshooting, and what safety checks do you follow?

#### Short Answer (30 Seconds)

* **IaC & Scripting Speed:** I use `GitHub Copilot` and `Google Antigravity` to draft Terraform, Ansible, Helm, and Bash boilerplate faster, always reviewing line by line before testing.
* **Faster Log Triage:** During debugging, I extract only scrubbed error lines to interpret unfamiliar `kubectl`, Jenkins, or Terraform errors quickly.
* **Everyday Helpers:** Great for writing `jq` AWS CLI filters, regex patterns, and cleaning up technical docs or runbooks.
* **Strict Safety Rules:** Never paste secrets, keys, or internal IPs into prompts, never run blind commands on prod, and always pass normal PR reviews.

#### Full Answer

Day to day, I use `GitHub Copilot` and `Google Antigravity` (IDE and CLI) to save time when writing scripts, infrastructure code, and debugging issues, while making sure I always review and test everything myself.

**1. IaC, Pipelines & Scripting**

When I need to write or update `Terraform` modules, `Ansible` playbooks, `Helm` templates, Jenkinsfile stages, or Bash scripts, I use GitHub Copilot or Google Antigravity to write the initial structure faster and spot syntax errors early. I always review the output line by line and test it in a lower environment before raising a PR.

**2. Debugging Huge Logs & Errors**

During troubleshooting, AI saves time when going through huge logs or unfamiliar error messages. Instead of pasting full production logs, I only copy the relevant error lines (such as kubectl describe pod events, container startup errors, Jenkins build failures, or Terraform errors after removing any sensitive details) and use AI to explain what is likely wrong or suggest `kubectl` commands to check next.

**3. Quick Queries & Documentation**

I also use it to quickly write `jq` filters for AWS CLI outputs, regex patterns, and draft or clean up technical documentation.

#### Safety Guardrails

We follow simple, strict guardrails when using AI:
* **Never share secrets or company data:** We never paste passwords, API keys, AWS credentials, internal IPs, or customer data into AI prompts.
* **Never run commands blindly in production:** We never copy-paste AI-suggested commands straight onto production servers or EKS clusters without understanding every flag first.
* **Always test and review:** Any code or script written with AI is tested in a lower environment and goes through our normal PR approval and pipeline checks before reaching production.

---

### 23. Explain Kubernetes Scheduling, Resource Limits, Persistent Storage, RBAC & NetworkPolicy
Category: Kubernetes

Prompt: Use this response when the interviewer asks variations of:
• What is the difference between resource requests and limits?
• How do Taints & Tolerations, NodeSelector, and Node Affinity differ?
• Explain PV, PVC, StorageClass, and emptyDir in Kubernetes.
• How do you secure EKS clusters with RBAC and restrict pod communication with NetworkPolicy?

#### Short Answer (30 Seconds)

* **Requests vs Limits:** Requests reserve minimum node CPU and memory for scheduling, while limits set hard ceilings where excess CPU throttles and excess memory triggers `OOMKilled`.
* **Placement Controls:** `nodeSelector` matches exact node labels, Node Affinity adds required or preferred rules, and Taints/Tolerations keep general pods off specialized nodes.
* **EBS (RWO) vs EFS (RWX):** Microservices stay stateless via RDS/S3; single-pod volumes use dynamic `EBS CSI` (`RWO`), shared multi-node storage uses `EFS CSI` (`RWX`), and `emptyDir` handles scratch files.
* **RBAC & NetworkPolicy:** Namespace Roles limit user and ServiceAccount access, while NetworkPolicy (enforced via CNI like `Calico`) acts as a pod-to-pod firewall.

#### Full Answer

Beyond basic pod deployments, we configure scheduling rules, resource guardrails, storage classes, and access controls in our `EKS` clusters to keep workloads isolated and stable.

**1. Resource Requests vs Limits**

* **Requests:** The minimum CPU and memory guaranteed for a container. The scheduler uses requests to decide which worker node has enough room to place the pod.
* **Limits:** The maximum ceiling a container is allowed to consume. If a pod tries exceeding its **CPU limit**, Linux throttles its CPU; if it exceeds its **memory limit**, the container is terminated immediately with `OOMKilled` (Exit Code 137).

**2. Pod Placement (NodeSelector, Affinity & Taints/Tolerations)**

* **NodeSelector vs Node Affinity:** `nodeSelector` is a simple exact key-value label match on nodes. **Node Affinity** offers richer rules with required (hard constraint, pod stays Pending if unmatched) and preferred (soft preference, schedules elsewhere if needed) options.
* **Taints & Tolerations:** Work in the opposite direction by **repelling** pods from nodes unless the pod explicitly defines a matching toleration. We use taints on specialized or high-memory nodes so general workloads do not accidentally consume them.

**3. Storage (PV, PVC, StorageClass, RWO vs RWX & emptyDir)**

* **Dynamic Provisioning (EBS vs EFS):** Because our microservices on EKS are stateless (storing data externally in RDS and S3), they do not attach persistent volumes, which avoids multi-pod lock issues across replicas and Blue-Green slots. When a stateful component or monitoring tool needs a dedicated disk per pod, a `StorageClass` backed by the AWS `EBS CSI` driver dynamically provisions a `PV` from a `PVC` using `RWO` (ReadWriteOnce, mounted to one node at a time, e.g., per StatefulSet pod). If multiple pods running on different nodes ever need shared simultaneous access, EBS causes Multi-Attach errors, so we use **Amazon EFS** (`EFS CSI` driver) which supports `RWX` (ReadWriteMany) across nodes.
* **Temporary Storage (emptyDir):** For per-pod scratch space or sharing files between containers inside the same pod (cleared when the pod terminates), we use `emptyDir`.

**4. Cluster Security (RBAC & NetworkPolicy)**

* **RBAC:** Controls who (developers, DevOps, CI jobs, or pods via `ServiceAccount`) can perform which actions (get, list, create, delete). We assign **least-privilege Roles** within specific namespaces (for example, developers get read/log access in dev and read-only in prod) and reserve cluster-wide `ClusterRole` admin permissions strictly for platform admins.
* **NetworkPolicy:** Acts as a pod-level firewall (enforced by a CNI plugin such as AWS VPC CNI network policy support or `Calico`) restricting pod-to-pod communication by namespace/pod labels and port. When verifying a policy, we test from a source pod (for instance checking that an allowed frontend pod can reach backend port 8080 while an unauthorized namespace pod times out).

---

### 24. Explain Linux Utilities, Permissions, Links, Services & Boot Process
Category: Linux & Monitoring

Prompt: Use this response when the interviewer asks variations of:
• What is the difference between grep, sed, and awk?
• What is the difference between a soft link and a hard link?
• How do chmod, chown, and recovery from accidental chmod 777 lockouts work?
• Explain systemd, cron jobs, and the Linux boot process.

#### Short Answer (30 Seconds)

* **Text Tools:** `grep` filters matching log lines, `sed` performs inline find-and-replace inside scripts, and `awk` extracts specific columns or fields from outputs.
* **Permissions & Recovery:** `chmod` changes numeric permissions (700 on .ssh, 600 on keys) and `chown` updates ownership; lockouts recover via `SSM Session Manager` or rescue EBS volume attach.
* **Soft vs Hard Links:** Soft links (`ln -s`) point to paths across filesystems and break if targets move; hard links share the same inode on one filesystem and survive deletion.
* **Services, Cron & Boot:** Manage services via `systemctl` and journalctl, check cron jobs with `crontab -l`, and Linux boots from BIOS/UEFI to GRUB, Kernel, and `systemd`.

#### Full Answer

Along with SSH, CPU, and disk troubleshooting, day-to-day server administration relies on core text tools, permissions, links, service management, and scheduled jobs.

**1. grep vs sed vs awk**

* **grep:** Uses `grep` to filter and search for matching text patterns inside files or logs (for example, searching error lines or using `-i` for case-insensitive matching).
* **sed:** Uses `sed` for inline stream editing, primarily automated find-and-replace inside configuration files during scripts.
* **awk:** Uses `awk` to process structured columns and fields in command outputs or logs (for example, extracting specific columns like process IDs, usernames, or status codes).

**2. File Permissions (chmod / chown) & Accident Recovery**

* **Permissions & Ownership:** `chmod` modifies read (4), write (2), and execute (1) permissions (for instance 700 on .ssh and 600 on SSH keys/authorized_keys), while `chown` changes user and group ownership.
* **Lockout Recovery:** If someone accidentally breaks SSH or folder permissions on an EC2 instance (such as a wrong chmod command), we avoid terminating the instance; instead we connect via AWS `SSM Session Manager` (if attached) or detach the root EBS volume, attach it to a healthy rescue EC2 instance to fix permissions cleanly, and reattach it back.

**3. Soft Link vs Hard Link**

* **Soft Link (Symbolic Link):** Works like a shortcut pointing to the target **file path** (`ln -s`). It can link across different filesystems and point to directories, but becomes broken if the original file is deleted or moved.
* **Hard Link:** Points directly to the target file's underlying **inode** (the actual data on disk). It only works for regular files on the **same filesystem** (not directories), and the file data stays accessible even if the original filename is deleted.

**4. Services, Cron Jobs & Boot Process**

* **Services & Cron:** We manage background OS services using `systemctl` (status, start, restart, enable) and read service logs via `journalctl`. Scheduled OS jobs (like cleanup scripts) are listed via `crontab -l` and edited via `crontab -e`.
* **Linux Boot Sequence:** At high level: **BIOS/UEFI** hardware check -> **GRUB Bootloader** loads the OS selection -> **Linux Kernel** initializes drivers and mounts the root filesystem -> `systemd` starts as PID 1 and brings up target OS services.

---

### 25. Explain Git Operations (Merge vs Rebase, Cherry-Pick, Stash, Revert vs Reset & Merge Conflicts)
Category: CI/CD, Docker & Git

Prompt: Use this response when the interviewer asks variations of:
• What is the difference between git merge and git rebase (and what happens to commit hashes)?
• When do you use git cherry-pick, and is it safe?
• What is git stash, and does it stay local or go to the remote repo?
• What is the difference between git revert and git reset, and how do you resolve merge conflicts?

#### Short Answer (30 Seconds)

* **DevOps Git Scope:** We handle repo creation, branching rules, PR gates, permissions, and webhooks, while dev teams handle daily code commits and merges.
* **Merge vs Rebase:** Merge keeps original commit hashes via merge commits for shared branches, while rebase rewrites commit hashes into linear history and stays limited to local branches.
* **Cherry-Pick & Stash:** `git cherry-pick` copies one commit cautiously for urgent fixes, while `git stash` temporarily stores uncommitted work strictly on your local machine.
* **Revert vs Reset & Conflicts:** `git revert` creates a safe undo commit on shared branches while `git reset` moves local history; devs fix app conflicts, and DevOps handles only IaC/pipeline files.

#### Full Answer

Day to day on the Git side, our DevOps role focuses mainly on creating repositories, configuring the branching strategy and branch protection rules (PR status checks and two-admin approval gates), and managing repo access and webhooks, while development teams take care of daily commits and PR merges.

**1. git merge vs git rebase**

* **Merge:** Combines the target branch into your branch by creating a new merge commit while keeping existing commit hashes and history intact. We use merge commits via PRs for `dev`, `staging`, and `master` so we retain a clean audit trail.
* **Rebase:** Replays your feature branch commits one by one on top of the latest target branch commit, creating a clean linear history. Because rebasing **generates brand-new commit hashes (parent IDs change)**, we only rebase personal/local feature branches before opening a PR and **never rebase shared branches** (dev, staging, master).

**2. git cherry-pick & git stash**

* **Cherry-Pick:** Applies one specific commit hash from one branch onto another without merging the entire branch (for instance, pulling a single urgent bugfix into another release branch). We use `git cherry-pick` cautiously via reviewed PRs because overusing it creates duplicate commits with different hashes across branches.
* **Stash:** Saves uncommitted local work temporarily onto a **strictly local stack** (`git stash`), letting you switch branches cleanly without committing half-done work. Stashed changes never go to the remote repository (`git stash pop` brings them back locally).

**3. git revert vs git reset**

* **Revert:** Creates a brand-new commit that safely undoes an earlier commit without deleting history, making `git revert` safe to run on shared branches like master.
* **Reset:** Moves the branch pointer backward (--soft keeps changes staged, --mixed keeps them unstaged, --hard discards them cleanly), so `git reset` is used strictly on local unpushed commits.

**4. Resolving Merge Conflicts**

Application code merge conflicts are handled directly by the **developers themselves** on their feature branches. For DevOps-owned infrastructure or pipeline files, we simply pull the latest target branch locally (`git pull origin dev`), resolve the conflict marker, verify checks pass, and push to update the PR.

---

### 26. Explain Behavioral, Managerial & HR Questions (Reason for Leaving, Conflicts, Mistakes & Staying Updated)
Category: Scenarios & Behavioral

Prompt: Use this response when the interviewer asks variations of:
• Why are you looking for a change / leaving your current role?
• Tell me about a mistake you made or a change that went wrong, and what you learned.
• How do you handle conflicting priorities or disagreements with developers?
• How do you stay updated with DevOps tools and cloud releases?

#### Short Answer (30 Seconds)

* **Why Switching:** Our current project is in a stable steady-state phase, and I am looking for larger cloud infrastructure scale, automation challenges, and growth.
* **Mistake Option A (Prod 503s):** Deployed without enforced readiness wait gates causing brief 503s; ran `helm rollback` immediately and made probes plus smoke tests mandatory.
* **Mistake Option B (Shared Library Outage):** Merged an untested shared-library edit breaking 20+ repos; reverted within minutes and added a sandbox test-branch rule before org rollouts.
* **Conflicts & Learning:** Prioritize tickets by severity, explain quality gates calmly without bypassing rules, and follow AWS/K8s release notes with hands-on sandbox testing.

#### Full Answer

Use concise, positive, ownership-focused answers in L2 and Manager rounds without over-explaining or criticizing past teams.

**1. Why Are You Looking for a Change?**

Keep the answer forward-looking and simple:
*"I have learned a lot handling CI/CD pipelines, AWS, Terraform, and EKS in my current project, and our stack is now in a stable steady-state phase. I am looking for a role where I can take on larger-scale cloud infrastructure, automation challenges, and long-term growth with a strong engineering team."*

**2. Tell Me About a Mistake or Something That Went Wrong (Pick One Option)**

Always show accountability and follow **What Happened -> How I Fixed It -> What I Changed Permanently**:

* **Option A (Production 503 Outage From Missing Readiness Gate):** *"Earlier in my role, during a production deployment, I pushed a new microservice release before ensuring `readinessProbe` checks and Helm wait gates were enforced properly. Traffic routed to the new pods before the Java application finished warming up, causing brief 503 errors for live users for a few minutes. I took ownership right away, ran `helm rollback` immediately to restore the previous healthy version, and then worked with the team to enforce startup/readiness checks plus smoke testing on the inactive Blue-Green slot before any production cutover."*
* **Option B (Shared Jenkins Library Breaking All 20+ Microservices):** *"Once I updated a common step inside our central Jenkins shared library and merged it directly to the main library branch without testing it against a single sample repo first. Within minutes, PR builds across more than 20 microservices started failing simultaneously, blocking developers and QA right before a release deadline. I immediately reverted the shared library commit to unblock every team, and implemented a sandbox branch rule so every shared-library update must be validated on a test pipeline before rolling out org-wide."*

**3. Handling Conflicting Priorities or Pushback With Developers**

Focus on shared reliability and clear severity priorities rather than winning arguments:
*"When multiple teams need urgent help or push back on a failing SonarQube or Trivy gate, I first check ticket severity and business impact so production issues or full build blockers come first. When a developer asks to bypass a security or quality check to save time, I explain cleanly why the gate exists to prevent a production rollback later and pair with them to fix or resolve the exception properly."*

**4. How Do You Stay Updated With DevOps Tools?**

Keep it realistic and practical:
*"I follow AWS, Kubernetes, and Terraform release notes before upgrades (such as checking EKS version changes or native S3 locking features), test new changes in sandbox/dev environments first, and use official docs along with AI tools to understand unfamiliar errors faster."*

---

### 27. Explain your Team Structure, Jira Workflow & Cross-Team Collaboration
Category: Scenarios & Behavioral

Prompt: Use this response when the interviewer asks variations of:
• How big is your team, and what other roles exist besides DevOps?
• How do tasks, Jira tickets, and requirements reach the DevOps team?
• How do you work with Developers and QA, and how do you handle priorities or on-call?

Pick one team-size breakdown below that aligns with your project's microservice count so every candidate does not quote identical numbers.

#### Short Answer (30 Seconds)

* **Team Structure (Pick One):** Roughly 30–35 total for ~25 services (3 dev teams, 4 QA, 2–3 DevOps), or 2 squads (~20–25), or 4 dev teams (~35–40 alongside SRE).
* **Jira Sprint Flow:** Work runs in 2-week sprints split roughly 60/40 between planned Terraform/Helm/Jenkins stories and severity-triaged developer build or deploy tickets.
* **Release & On-Call:** DevOps coordinates production release windows directly with QA after UAT sign-off and rotates weekly on-call coverage for critical production alerts.

#### Full Answer

**1. Team Structure Options (Pick One That Matches Your Project)**

* **Option A (For a ~25-Microservice Platform, ~30-35 Total):** We had **3 development teams** (around 6-7 developers per team), **4 QA engineers**, **2-3 DevOps engineers** handling shared CI/CD, AWS, and `EKS`, plus a Solution Architect and Product Owner.
* **Option B (For a ~15-20 Microservice Platform, ~20-25 Total):** We worked across **2 backend/frontend squads** (around 6-8 developers each), **3 QA engineers**, **2 DevOps engineers**, and a Tech Lead / Scrum Master.
* **Option C (For ~25 Microservices With Separate Support, ~35-40 Total):** We had **3-4 dev teams** (~20-24 developers), **4-5 QA engineers**, **3 DevOps engineers** focused on pipelines, `Terraform`, and releases, working closely with a small SRE team managing 24/7 L1/L2 monitoring.

**2. How Work Reaches DevOps (Jira & Agile Sprints)**

Our work is tracked in `Jira` across 2-week sprints and splits roughly 60/40 between planned work and day-to-day tickets:
* **Planned Sprint Tasks:** New service onboarding, Terraform infrastructure changes, Helm chart updates, or Jenkins shared library improvements are planned during sprint grooming with leads/architects and picked up as sprint stories.
* **Day-to-Day Support Tickets:** Developers raise Jira tickets for Git branch/PR permission issues, build/pipeline failures, or lower-environment deployment issues. We triage tickets by severity so any critical build blocker or environment outage gets resolved first.

**3. Release & On-Call Coordination**

During releases, DevOps coordinates directly with QA after dev and UAT (staging) testing passes, schedules the production release window with team leads, and handles rotating weekly on-call coverage among DevOps engineers for critical production alerts.

---

### 28. Explain how you perform EKS Cluster Upgrades without downtime
Category: Kubernetes

Prompt: Use this response when the interviewer asks variations of:
• Have you performed an EKS Kubernetes version upgrade? Walk through the exact steps.
• Does EKS Auto Mode handle everything during an upgrade, or what checks do you still run?
• How would you upgrade a standard EKS cluster without Auto Mode (control plane, add-ons, and worker nodes)?

Visual Diagram: ![Explain how you perform EKS Cluster Upgrades without downtime](diagrams/eks-cluster-upgrades.png)

#### Short Answer (30 Seconds)

* **One Version & Pre-Checks:** We promote one minor version across dev, staging, and prod after checking release notes, scanning APIs with `kubent` or `pluto`, verifying PDBs, and updating Helm tools.
* **EKS Auto Mode Flow:** Updating the EKS control plane in `Terraform` lets AWS automatically upgrade built-in add-ons (VPC CNI, CoreDNS, kube-proxy, EBS CSI, ALB) and rotate nodes safely.
* **Verification:** We monitor pod scheduling and Prometheus/Grafana metrics closely in dev before rolling the upgrade to staging and production.
* **Standard EKS Without Auto Mode:** Upgrade strictly in order: control plane first, then core add-ons and `Karpenter`, then launch new AMI nodes while cordoning and draining old ones.

#### Full Answer

We run **EKS Auto Mode**, which makes upgrades much smoother because once we upgrade the control plane, AWS automatically updates built-in cluster components (VPC CNI, CoreDNS, kube-proxy, EBS CSI, and the built-in ALB controller) and rotates compute nodes safely. That said, we do not rely on Auto Mode blindly; we still run strict pre-checks and promote upgrades **one minor version at a time** across environments (`dev`, `staging`, and `prod`).

**1. Pre-Upgrade Checks (Before Touching Any Cluster)**

* **Release Notes & Deprecated APIs:** We review AWS EKS release notes and scan our manifests and Helm charts for deprecated or removed Kubernetes APIs using `kubent` or `pluto`, fixing any outdated API versions before upgrading.
* **PodDisruptionBudget (PDB) & Multi-AZ Replicas:** Since Auto Mode drains and replaces nodes automatically, we verify critical services run multiple replicas across Availability Zones with **PDB** rules configured so live capacity never drops below minimum healthy pods.
* **Self-Managed Tools:** We check compatibility and update our own cluster add-ons (Prometheus, Grafana, custom operators, and Helm releases) prior to the cluster upgrade.

**2. Running the Upgrade & Verification**

Once pre-checks pass in dev first, we update the cluster version in `Terraform` to upgrade the EKS control plane. EKS Auto Mode then coordinates replacing compute nodes onto the new Kubernetes version while honoring our PDBs, and we monitor pod scheduling and Prometheus/Grafana error metrics closely before promoting the change to staging and then prod.

#### Standard EKS Upgrade Without Auto Mode

On standard EKS clusters without Auto Mode, after running the same pre-checks we upgrade manually in strict order:
1. **Control Plane First:** Upgrade the EKS control plane version in Terraform (AWS updates it without interrupting running pods).
2. **Core Add-ons Next:** Update vpc-cni, coredns, kube-proxy, aws-load-balancer-controller, ebs-csi-driver, and `Karpenter` to compatible versions.
3. **Worker Nodes Last:** Roll out new nodes with the updated AMI, then **cordon and gracefully drain** older nodes one by one respecting PDB limits so pods reschedule cleanly with zero downtime.

---

### 29. Explain Docker Architecture, Networking, Volumes vs Bind Mounts & Docker Compose
Category: CI/CD, Docker & Git

Prompt: Use this response when the interviewer asks variations of:
• How do Docker containers isolate processes (namespaces vs cgroups)?
• What is the difference between Docker Volumes and Bind Mounts?
• Explain Docker network types (bridge, host, none) and when you use Docker Compose.

#### Short Answer (30 Seconds)

* **Container Isolation:** `Docker` containers share the host Linux kernel, isolating processes and networks via **namespaces** while capping CPU and memory with **cgroups**.
* **Volumes vs Bind Mounts:** Docker-managed volumes are preferred for persisting local container data safely, while bind mounts map exact host files or code directories into containers.
* **Network Drivers:** `bridge` isolates single-host container networking, `host` shares the host network stack directly, and `none` disables networking completely.
* **Docker Compose:** Spins up multi-container local dev stacks via `docker-compose.yml`, whereas Helm and EKS orchestrate shared environments.

#### Full Answer

While `EKS` runs our shared environments in AWS, understanding core `Docker` internals helps with local development, agent troubleshooting, and container security.

**1. How Containers Isolate Workloads**

Unlike heavy virtual machines that run a full guest OS and hypervisor, Docker containers share the host Linux kernel and achieve isolation through two kernel features:
* **Namespaces:** Isolate what a container can see (its own process list, network interface, hostname, and filesystem view).
* **cgroups (Control Groups):** Limit what a container can use (capping CPU and memory so one container cannot starve the host).

**2. Volumes vs Bind Mounts**

* **Docker Volumes:** Managed completely by Docker inside its storage area (/var/lib/docker/volumes/). Volumes work independently of host directory layouts, integrate cleanly with backup/storage drivers, and are the recommended option for persisting container data locally.
* **Bind Mounts:** Map an exact file or folder path from the host filesystem directly into the container (for example, mounting local source code during live development or reading a specific host config file).

**3. Docker Networking & Docker Compose**

* **Network Drivers:** `bridge` is the default isolated virtual network on a single host where containers talk by container name; `host` removes network isolation so the container shares the host's IP/ports directly; `none` disables networking completely.
* **Docker Compose:** Uses one `docker-compose.yml` file to spin up an application alongside dependencies (like a local API + database) in a single command for fast local developer testing, whereas `Helm` + EKS handle multi-node orchestration across shared environments.

---

### 30. What Questions Should I Ask the Interviewer at the End?
Category: Scenarios & Behavioral

Prompt: Use these options when the interviewer ends with:
• "Do you have any questions for me?"
• "Before we wrap up, is there anything you would like to know about the team or role?"

Never say "No, I have no questions." Pick 2 or 3 options below depending on whether you are speaking to a Technical Lead or a Hiring Manager.

#### Short Answer (30 Seconds)

* **For Technical Leads (Pick 2):** Ask which cloud and CI/CD tools the team uses currently, any upcoming automation projects, and how often they deploy to production.
* **For Managers / L2 (Pick 2):** Ask how big the DevOps team is, the team's biggest current priorities, and what areas you would start working on first.
* **Golden Rule:** Never answer *"No, I have no questions"*; always ask 2 or 3 crisp questions matched to the interviewer.

#### Full Answer

**For Technical Rounds (Level 1 / Technical Leads)**

1. *"What cloud and CI/CD tools are the team using right now?"*
2. *"Are there any upcoming migrations or new automation projects planned for the team?"*
3. *"How often does the team deploy to production, and what does the release process look like?"*

**For Manager / Level 2 Rounds**

1. *"How big is the DevOps team?"*
2. *"What are the main priorities or challenges the team is focused on right now?"*
3. *"What projects or areas would I be starting with if I join the team?"*
