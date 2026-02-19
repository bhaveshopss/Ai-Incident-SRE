# AI SRE: Self-Healing Infrastructure — Architecture Guide

> **An AI-powered Site Reliability Engineering platform that automatically detects, diagnoses, and remediates infrastructure incidents on AWS.**

---

## Table of Contents

1. [Project Overview (Why)](#1-project-overview-why)
2. [High-Level Architecture](#2-high-level-architecture)
3. [Component Deep Dive (What)](#3-component-deep-dive-what)
4. [Incident Lifecycle (When & How)](#4-incident-lifecycle-when--how)
5. [Data Flow Diagrams](#5-data-flow-diagrams)
6. [Chaos Engineering](#6-chaos-engineering)
7. [Directory Structure](#7-directory-structure)
8. [Deployment Guide](#8-deployment-guide)

---

## 1. Project Overview (Why)

### The Problem

Traditional SRE workflows require human operators to:

- Monitor dashboards 24/7 for alerts
- SSH into servers to diagnose issues
- Manually run remediation commands
- Document post-incident reports

This is **slow** (5–30 min MTTR), **error-prone**, and **doesn't scale**.

### The Solution

This project builds an **AI-powered self-healing loop**:

| Step | Traditional SRE | AI SRE (This Project) |
|------|-----------------|----------------------|
| **Detect** | Human checks dashboard | CloudWatch Alarm → SNS auto-trigger |
| **Diagnose** | SSH + manual commands | Lambda runs diagnostics via SSM |
| **Plan Fix** | Engineer decides | Google Gemini AI suggests remediation |
| **Execute** | Manual SSH command | SSM auto-executes (or human approves via dashboard) |
| **Report** | Manual write-up | Auto-generated post-incident report |

**Result**: MTTR drops from minutes to **seconds**, with full audit trails.

---

## 2. High-Level Architecture

```mermaid
graph TB
    subgraph "👤 Operator"
        DASHBOARD["SRE Command Center<br/>(FastAPI + WebSocket)"]
    end

    subgraph "☁️ AWS Cloud — ap-south-1"

        subgraph "Compute Layer"
            ALB["Application Load Balancer"]
            ASG["Auto Scaling Group<br/>(1–2 instances)"]
            EC2["EC2 Instance<br/>(Ubuntu 22.04)"]
            NGINX["Nginx<br/>(Reverse Proxy)"]
            FASTAPI_APP["FastAPI App<br/>(Port 8000)"]
        end

        subgraph "Observability Layer"
            CW_AGENT["CloudWatch Agent<br/>(Disk & Memory Metrics)"]
            CW_ALARMS["CloudWatch Alarms<br/>(3 Alarms)"]
            CW_LOGS["CloudWatch Logs"]
        end

        subgraph "AI Brain Layer"
            SNS["SNS Topic<br/>(sre-incident-alerts)"]
            LAMBDA["Lambda Function<br/>(sre-brain-handler)"]
            GEMINI["Google Gemini API<br/>(AI Analysis)"]
        end

        subgraph "Data & Storage Layer"
            DYNAMO["DynamoDB<br/>(sre-incidents)"]
            S3["S3 Bucket<br/>(Log Archives)"]
        end

        subgraph "Remote Execution"
            SSM["AWS SSM<br/>(RunShellScript)"]
        end
    end

    DASHBOARD -->|"Approve / Reject"| DYNAMO
    DASHBOARD -->|"Trigger Chaos"| SSM
    ALB --> ASG --> EC2
    EC2 --> NGINX --> FASTAPI_APP
    EC2 --> CW_AGENT --> CW_ALARMS
    CW_ALARMS -->|"ALARM State"| SNS
    SNS -->|"Trigger"| LAMBDA
    LAMBDA -->|"1. Diagnose"| SSM
    SSM -->|"Run on"| EC2
    LAMBDA -->|"2. Ask AI"| GEMINI
    LAMBDA -->|"3. Write Incident"| DYNAMO
    LAMBDA -->|"4. Execute Fix"| SSM
    LAMBDA -->|"Archive Logs"| S3
    LAMBDA -->|"Execution Logs"| CW_LOGS
    DASHBOARD -->|"Read Incidents"| DYNAMO
    DASHBOARD -->|"Read Logs"| CW_LOGS
    DASHBOARD -->|"Read Archives"| S3

    style GEMINI fill:#4285F4,color:#fff
    style LAMBDA fill:#FF9900,color:#000
    style DYNAMO fill:#4053D6,color:#fff
    style SNS fill:#D6336C,color:#fff
    style DASHBOARD fill:#00C49F,color:#000
```

---

## 3. Component Deep Dive (What)

### 3.1 Infrastructure (Terraform)

> **File**: `infra/main.tf` + `infra/variables.tf`

All AWS resources are provisioned via Terraform:

| Resource | Purpose |
|----------|---------|
| **VPC + Subnets** | Default VPC networking |
| **Security Group** | Allow HTTP (80) and SSH (22) |
| **Launch Template** | EC2 config: AMI, instance type, IAM role, user data |
| **Auto Scaling Group** | Maintains 1–2 `t3.micro` instances |
| **ALB + Target Group** | Load balances traffic to ASG on port 80 |
| **IAM Roles** | EC2 role (SSM, CW, S3, DynamoDB) + Lambda role |
| **Lambda Function** | AI SRE Brain — triggered by SNS |
| **SNS Topic** | Bridges CloudWatch Alarms → Lambda |
| **CloudWatch Alarms** | 3 alarms: Disk, Memory, Nginx |
| **DynamoDB Table** | `sre-incidents` — incident tracking |
| **S3 Bucket** | `sre-incident-logs-archive-*` — log archival |

### 3.2 Application (EC2 Instance)

> **Files**: `vm-image/user_data.sh`, `vm-image/app.py`

Each EC2 instance is bootstrapped via `user_data.sh` which installs:

```mermaid
graph LR
    subgraph "EC2 Instance Stack"
        A["Nginx :80"] -->|"proxy_pass"| B["FastAPI :8000"]
        C["CloudWatch Agent"] -->|"Sends metrics"| D["CloudWatch"]
        E["chaos_master.py"] -->|"Simulates failures"| A
        E -->|"Simulates failures"| C
    end
```

| Component | Role |
|-----------|------|
| **Nginx** | Reverse proxy on port 80, forwards to FastAPI |
| **FastAPI** | Simple health-check app (`/` and `/health`) |
| **CloudWatch Agent** | Reports `disk_used_percent` and `mem_used_percent` every 60s |
| **chaos_master.py** | Chaos engineering script (disk fill, OOM, Nginx crash) |

### 3.3 AI SRE Brain (Lambda)

> **File**: `sre-brain/handler.py`

The core intelligence layer. Triggered by SNS when a CloudWatch alarm fires.

```mermaid
flowchart TD
    A["SNS delivers alarm payload"] --> B{"Classify alarm type"}
    B -->|"Disk"| C["Diagnostics: df -h, ls /var/log"]
    B -->|"Nginx"| D["Diagnostics: systemctl status nginx"]
    B -->|"Memory"| E["Diagnostics: free -m, ps aux"]
    C --> F["Run diagnostics via SSM"]
    D --> F
    E --> F
    F --> G["Send context to Gemini AI"]
    G --> H{"Approval Mode?"}
    H -->|"Yes"| I["Write to DynamoDB<br/>status: pending_approval"]
    H -->|"No"| J["Auto-execute via SSM"]
    J --> K["Update DynamoDB<br/>status: completed / failed"]
    I --> L["Operator reviews in Dashboard"]
```

**AI Integration**: The Lambda calls Google Gemini's REST API with diagnostic output and asks for a JSON response containing `reasoning` and `command`. If Gemini is unavailable, a deterministic fallback provides safe remediation.

### 3.4 SRE Command Center (Dashboard)

> **Files**: `dashboard/app.py`, `dashboard/static/`

A real-time web dashboard for operators:

```mermaid
graph TB
    subgraph "Dashboard (FastAPI :3000)"
        UI["Web UI<br/>(HTML/CSS/JS)"]
        WS["WebSocket /ws"]
        API["REST API"]
    end

    subgraph "API Endpoints"
        E1["GET /api/incidents"]
        E2["POST /api/approve/:id"]
        E3["POST /api/reject/:id"]
        E4["GET /api/health"]
        E5["GET /api/logs"]
        E6["GET /api/archives"]
        E7["POST /api/chaos/:mode"]
        E8["GET /api/incidents/stats"]
        E9["GET /api/incidents/:id/report"]
    end

    UI --> API
    UI --> WS
    API --> E1 & E2 & E3 & E4 & E5 & E6 & E7 & E8 & E9
```

| Feature | Description |
|---------|-------------|
| **Incident List** | View all incidents with status filters |
| **Approve / Reject** | Human-in-the-loop for remediation commands |
| **Custom Commands** | Override AI suggestion with your own command |
| **System Health** | Live ASG, alarm, and instance status |
| **Lambda Logs** | Real-time CloudWatch log viewer |
| **Chaos Panel** | Trigger chaos scenarios from the UI |
| **Stats & Metrics** | MTTR, success rate, daily incident counts |
| **Post-Incident Reports** | Auto-generated markdown reports |
| **WebSocket** | Real-time status updates pushed to all clients |

---

## 4. Incident Lifecycle (When & How)

### Complete End-to-End Flow

```mermaid
sequenceDiagram
    participant CW as CloudWatch
    participant SNS as SNS Topic
    participant Lambda as SRE Brain (Lambda)
    participant SSM as AWS SSM
    participant EC2 as EC2 Instance
    participant AI as Google Gemini
    participant DB as DynamoDB
    participant Dash as Dashboard
    participant Op as Operator

    Note over CW: Metric exceeds threshold
    CW->>SNS: Alarm fires (ALARM state)
    SNS->>Lambda: Invoke with alarm payload

    rect rgb(255, 243, 224)
        Note over Lambda: Phase 1 — Diagnose
        Lambda->>Lambda: Classify alarm (Disk/Memory/Nginx)
        Lambda->>SSM: Send diagnostic commands
        SSM->>EC2: Execute (df -h, free -m, etc.)
        EC2-->>SSM: Return diagnostic output
        SSM-->>Lambda: Return results
    end

    rect rgb(224, 242, 255)
        Note over Lambda: Phase 2 — AI Analysis
        Lambda->>AI: Send diagnostics + issue type
        AI-->>Lambda: Return {reasoning, command}
    end

    rect rgb(224, 255, 234)
        Note over Lambda: Phase 3 — Decide
        alt Approval Mode ON
            Lambda->>DB: Write incident (status: pending_approval)
            DB-->>Dash: Dashboard polls for new incidents
            Dash->>Op: Show incident with AI suggestion
            Op->>Dash: Approve / Reject / Custom command
            Dash->>SSM: Execute approved command
            SSM->>EC2: Run remediation
            EC2-->>SSM: Return result
            Dash->>DB: Update status (completed/failed)
        else Approval Mode OFF
            Lambda->>SSM: Auto-execute AI command
            SSM->>EC2: Run remediation
            EC2-->>SSM: Return result
            Lambda->>DB: Update status (completed/failed)
        end
    end

    Note over CW: Metric returns to normal
    CW->>SNS: Alarm resolves (OK state)
    SNS->>Lambda: Invoke (ignored — not ALARM)
```

### Three Monitored Scenarios

| # | Alarm Name | Trigger Condition | Diagnostics Run | AI Fallback Remediation |
|---|-----------|-------------------|-----------------|------------------------|
| 1 | **Disk-Critical-ASG** | `disk_used_percent > 85%` | `df -h /`, `ls -lRh /var/log/` | Archive `garbage.log` to S3, truncate file |
| 2 | **Memory-Exhaustion-ASG** | `mem_used_percent > 90%` | `free -m`, `ps aux --sort=-%mem` | `pkill -f stress-ng` |
| 3 | **Nginx-Down-ALB** | `UnHealthyHostCount > 0` | `systemctl status nginx`, `journalctl -u nginx` | `systemctl restart nginx` |

---

## 5. Data Flow Diagrams

### 5.1 Approval Mode Flow

```mermaid
stateDiagram-v2
    [*] --> pending_approval: Alarm fires → Lambda writes incident
    pending_approval --> executing: Operator approves
    pending_approval --> rejected: Operator rejects
    executing --> completed: SSM command succeeds
    executing --> failed: SSM command fails
    executing --> timeout: SSM command times out
    completed --> [*]
    failed --> [*]
    rejected --> [*]
    timeout --> [*]
```

### 5.2 DynamoDB Incident Record

```json
{
  "incident_id": "1708300000_Disk-Critical-ASG_i-0abc123",
  "alarm_name": "Disk-Critical-ASG",
  "alarm_description": "Disk Usage > 85%",
  "instance_id": "i-0abc123def456",
  "status": "pending_approval",
  "diagnostics": "Filesystem  Size  Used Avail Use% ...",
  "ai_suggestion": "aws s3 cp /var/log/garbage.log s3://...",
  "ai_reasoning": "Disk usage critical. Archiving garbage.log to S3.",
  "remediation_output": "",
  "created_at": "2026-02-19T08:30:00+00:00",
  "updated_at": "2026-02-19T08:30:00+00:00",
  "timeline": [
    {"event": "created", "timestamp": "...", "detail": "Incident created from alarm"},
    {"event": "diagnostics", "timestamp": "...", "detail": "Diagnostics executed"},
    {"event": "ai_analysis", "timestamp": "...", "detail": "AI generated remediation plan"},
    {"event": "approved", "timestamp": "...", "detail": "Operator approved command"},
    {"event": "completed", "timestamp": "...", "detail": "Remediation succeeded"}
  ]
}
```

---

## 6. Chaos Engineering

> **Files**: `chaos-scripts/chaos_master.py`, `dashboard/app.py` → `/api/chaos/:mode`

Chaos scenarios can be triggered in two ways:

| Method | How |
|--------|-----|
| **Dashboard UI** | Click a chaos button → API call → SSM runs `chaos_master.py` on EC2 |
| **Manual SSH/SSM** | `sudo python3 /home/ubuntu/chaos_master.py --mode <mode>` |

```mermaid
flowchart LR
    subgraph "Chaos Trigger"
        A["Dashboard /api/chaos/disk-fill"]
        B["SSH / SSM Manual"]
    end

    subgraph "Chaos Script"
        C["disk-fill: dd → /var/log/garbage.log (fill to 85%+)"]
        D["oom: stress-ng → 95% memory for 600s"]
        E["nginx-crash: systemctl stop nginx"]
    end

    subgraph "Detection"
        F["CloudWatch Alarm fires"]
    end

    subgraph "Response"
        G["AI SRE Brain heals the issue"]
    end

    A --> C & D & E
    B --> C & D & E
    C --> F --> G
    D --> F
    E --> F
```

---

## 7. Directory Structure

```
Ai-Incident-SRE/
├── .env                          # 🔒 Secrets (git-ignored)
├── .gitignore                    # Excludes .env, .tfvars, .terraform/
├── README.md                     # Quick-start guide
├── ARCHITECTURE.md               # This file
│
├── infra/                        # Terraform IaC
│   ├── main.tf                   # All AWS resources
│   ├── variables.tf              # Variable definitions (sensitive)
│   └── terraform.tfvars          # 🔒 Secret values (git-ignored)
│
├── sre-brain/                    # AI Lambda function
│   ├── handler.py                # Lambda handler + Gemini AI integration
│   └── lambda_function.zip       # Auto-generated deployment package
│
├── dashboard/                    # SRE Command Center
│   ├── app.py                    # FastAPI backend (REST + WebSocket)
│   ├── requirements.txt          # Python dependencies
│   └── static/
│       ├── index.html            # Dashboard UI
│       ├── css/styles.css        # Styling
│       └── js/app.js             # Frontend logic
│
├── vm-image/                     # EC2 bootstrapping
│   ├── app.py                    # Simple FastAPI health-check app
│   └── user_data.sh              # Full instance setup script
│
└── chaos-scripts/                # Chaos engineering
    └── chaos_master.py           # Disk fill, OOM, Nginx crash
```

---

## 8. Deployment Guide

### Prerequisites

- Terraform ≥ 1.0
- AWS CLI configured
- Google Gemini API Key

### Steps

```bash
# 1. Clone and configure secrets
cp .env.example .env               # Edit with your API key
cp infra/terraform.tfvars.example infra/terraform.tfvars  # Edit

# 2. Deploy infrastructure
cd infra
terraform init
terraform apply -auto-approve
# Note the alb_dns_name output

# 3. Deploy dashboard (on an EC2 or locally)
cd ../dashboard
pip install -r requirements.txt
python3 app.py
# Visit http://localhost:3000

# 4. Trigger chaos & watch AI heal
# Use the Dashboard Chaos panel or:
# ssh into instance → sudo python3 /home/ubuntu/chaos_master.py --mode disk-fill
```

---

> *This document was auto-generated for the AI SRE Self-Healing Infrastructure project.*
