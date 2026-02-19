# AI SRE: Self-Healing Infrastructure Demo

This project demonstrates an AI-driven SRE workflow on AWS.
It provisions an EC2 Auto Scaling Group running Nginx + FastAPI, monitors it with CloudWatch, and uses an AI-powered Lambda to automatically remediate incidents.

## Architecture

1.  **Infrastructure**: Terraform provisions VPC, ASG, ALB, S3, IAM, and Lambda.
2.  **App**: A simple FastAPI app behind Nginx.
3.  **Observability**: CloudWatch Agent sends Memory/Disk metrics. Alarms trigger SNS.
4.  **AI Brain**: Lambda ("SRE Brain") receives SNS alerts, queries the instance via SSM, asks GenAI for a fix, and executes it.

## Prerequisites

1.  Terraform installed.
2.  AWS CLI configured (`aws configure`).
3.  (Optional) Google Gemini API Key if you uncomment the real AI logic.

## Deployment

1.  Navigate to `infra/`:
    ```bash
    cd infra
    terraform init
    terraform apply -auto-approve
    ```
2.  Note the `alb_dns_name` output. Visit `http://<alb_dns_name>` to see the app.
3.  Note the `bucket_name` for log archives.

## Running Chaos Scenarios

1.  **Connect to the Instance**:
    Use Session Manager (SSM) from the AWS Console -> EC2 -> Connect.
    OR SSH if you added a key (The current launch template uses SSM Access, so Session Manager is preferred).
    
    ```bash
    # Find instance ID from ASG
    aws autoscaling describe-auto-scaling-groups --auto-scaling-group-name sre-demo-asg
    # Start Session
    aws ssm start-session --target <INSTANCE_ID>
    ```

2.  **Trigger Incidents**:
    Switch to root (scripts are in `/home/ubuntu`):
    ```bash
    sudo -i
    python3 /home/ubuntu/chaos_master.py --mode disk-fill
    ```
    
    *   **Scenario A (Disk Full)**:
        *   Run `--mode disk-fill`.
        *   Watch CloudWatch Alarm "Disk-Critical-ASG" go RED.
        *   Lambda triggers, inspects logs (SSM), and moves/truncates them.
        *   Alarm returns to GREEN.
        
    *   **Scenario B (Nginx Down)**:
        *   Run `--mode kill-nginx`.
        *   Watch CloudWatch Alarm "Nginx-Down-ALB".
        *   Lambda restarts Nginx.
        
    *   **Scenario C (Memory)**:
        *   Run `--mode oom`.
        *   Watch CloudWatch Alarm "Memory-Exhaustion-ASG".
        *   Lambda kills the stress process.

## AI Configuration
The file `sre-brain/handler.py` contains a simulated AI for reliability. To use real Gemini:
1.  Uncomment `import google.generativeai`.
2.  Add your API key to the Lambda Environment Variable `GEMINI_API_KEY` in `infra/main.tf` or AWS Console.
3.  Ensure the Lambda execution environment has the `google-generativeai` library (e.g., via a Lambda Layer).

