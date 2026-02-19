# AI SRE: Self-Healing Infrastructure on AWS

> **An AI-powered Site Reliability Engineering platform that automatically detects, diagnoses, and remediates infrastructure incidents — reducing MTTR from minutes to seconds.**

---

## How It Works

```mermaid
graph TD
    EC2[EC2 Instance] -->|metrics every 60s| CW[CloudWatch Alarms]
    CW -->|alarm fires| SNS[SNS Topic]
    SNS -->|triggers| LAMBDA[Lambda SRE Brain]
    LAMBDA -->|1. diagnose| SSM[AWS SSM]
    SSM -->|run commands| EC2
    LAMBDA -->|2. ask AI| GEMINI[Google Gemini]
    LAMBDA -->|3. save incident| DYNAMO[DynamoDB]
    DASH[SRE Dashboard] -->|read incidents| DYNAMO
    DASH -->|approve and execute| SSM
```

**The self-healing loop:**

1. **Detect** — CloudWatch Agent monitors disk, memory, and Nginx health on EC2
2. **Alert** — When thresholds breach, CloudWatch Alarm fires to SNS
3. **Diagnose** — Lambda runs diagnostic commands on the server via SSM
4. **Plan** — Google Gemini AI analyzes diagnostics and suggests a fix
5. **Act** — Operator approves via dashboard (or auto-executes in auto mode)
6. **Heal** — Remediation command runs on the server, incident closes

---

## Monitored Scenarios

| Scenario | Trigger | What AI Does |
|----------|---------|-------------|
| **Disk Full** | `disk_used_percent > 85%` | Archives log files to S3 and truncates them |
| **Memory Exhaustion** | `mem_used_percent > 90%` | Kills the runaway process (e.g. stress-ng) |
| **Nginx Down** | ALB reports unhealthy hosts | Restarts the Nginx service |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Infrastructure | Terraform, AWS (EC2, ASG, ALB, Lambda, DynamoDB, S3, SNS, SSM, CloudWatch) |
| AI Engine | Google Gemini API (via Lambda) |
| Dashboard | Python FastAPI + WebSocket + HTML/CSS/JS |
| Application | Nginx reverse proxy + FastAPI health-check app |
| Chaos Testing | Custom Python scripts (disk fill, OOM, Nginx crash) |

---

## Project Structure

```
├── infra/                  # Terraform — all AWS resources
│   ├── main.tf
│   └── variables.tf
├── sre-brain/              # Lambda function — AI incident handler
│   └── handler.py
├── dashboard/              # SRE Command Center — web UI
│   ├── app.py
│   └── static/
├── vm-image/               # EC2 bootstrap script
│   └── user_data.sh
├── chaos-scripts/          # Chaos engineering tools
│   └── chaos_master.py
└── ARCHITECTURE.md         # Detailed architecture docs
```

---

## Quick Start

### Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) >= 1.0
- AWS CLI configured (`aws configure`)
- Google Gemini API Key ([get one here](https://aistudio.google.com/apikey))

### 1. Configure Secrets

Create a `.env` file in the project root:

```bash
GEMINI_API_KEY=your-gemini-api-key-here
GEMINI_MODEL=gemini-3-pro-preview
```

Create `infra/terraform.tfvars`:

```hcl
gemini_api_key = "your-gemini-api-key-here"
gemini_model   = "gemini-3-pro-preview"
```

> **Note**: Both `.env` and `terraform.tfvars` are git-ignored. Never commit secrets.

### 2. Deploy Infrastructure

```bash
cd infra
terraform init
terraform apply -auto-approve
```

Note the `alb_dns_name` output — visit `http://<alb_dns_name>` to see the app.

### 3. Run the Dashboard

```bash
cd dashboard
pip install -r requirements.txt
python3 app.py
```

Visit `http://localhost:3000` to access the SRE Command Center.

### 4. Trigger Chaos and Watch AI Heal

**From the Dashboard UI**: Use the Chaos Panel to trigger disk-fill, OOM, or Nginx crash.

**Or manually via SSM**:

```bash
# Find instance ID
aws autoscaling describe-auto-scaling-groups --auto-scaling-group-name sre-demo-asg

# Start SSM session
aws ssm start-session --target <INSTANCE_ID>

# Trigger chaos
sudo python3 /home/ubuntu/chaos_master.py --mode disk-fill
```

Then watch the CloudWatch Alarm fire, Lambda diagnose the issue, and the AI suggest a fix in the dashboard.

---

## Dashboard Features

| Feature | Description |
|---------|-------------|
| Incident List | View all incidents filtered by status |
| Approve / Reject | Human-in-the-loop for AI-suggested commands |
| Custom Commands | Override AI with your own remediation |
| System Health | Live ASG, alarm, and instance status |
| Lambda Logs | Real-time CloudWatch log viewer |
| Chaos Panel | Trigger chaos scenarios from the UI |
| Metrics | MTTR, success rate, daily incident counts |
| Reports | Auto-generated post-incident reports |

---

## Architecture Deep Dive

See [ARCHITECTURE.md](./ARCHITECTURE.md) for detailed component diagrams, data flow, incident lifecycle sequence diagram, and DynamoDB schema.

---

## License

This project is for demonstration and educational purposes.
