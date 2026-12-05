# 01 - Secure a Compromised VM

## Overview
A client's VM (`compromised-vm`) inside a VPC (`client-vpc`) was compromised. In this hands-on Google Cloud lab I contained the threat with firewall rules, set up a bastion host as the only way in for investigators, and turned on VPC Flow Logs for network visibility.

## Skills demonstrated
- Incident response: containment and secure investigation access
- VPC firewall rules (ingress allow/deny, network tags, priorities)
- Bastion host (jump box) access pattern
- VPC Flow Logs for network monitoring and auditing
- Network micro-segmentation to limit lateral movement

## Tools and services used
VPC firewall rules, Compute Engine, VPC Flow Logs, Cloud Shell, gcloud CLI

## Architecture
```
Internet --(SSH 22)--> bastion-host --(SSH 22 only)--> compromised-vm
Internet --(HTTP 80)--> compromised-vm   [BLOCKED by critical-fw-rule]
```

## What I did

### 1. Contain the threat
- Created `critical-fw-rule`: **deny** ingress TCP 80 from `0.0.0.0/0` to VMs tagged `compromised-vm`.
- Created `bastion-fw-rule`: **allow** ingress TCP 22 to VMs tagged `bastion`.

### 2. Allow limited access for investigation
- Created `allow-ssh-from-bastion`: **allow** TCP 22 to `compromised-vm` only from the bastion host's IP.

### 3. Enable network telemetry
- Enabled VPC Flow Logs on the subnet `my-subnet`.

### 4. Verify access
- Connected to `bastion-host` over SSH, then from the bastion to `compromised-vm`, confirming the isolated VM is reachable only through the jump box.

## Commands (CLI equivalent)

The lab created the firewall rules in the console. These gcloud commands create the same rules.

### Set variables
```bash
export REGION=<your-region>
export ZONE=<your-zone>
export BASTION_IP=<bastion-external-ip>
```

### 1. Contain the threat
```bash
# Deny external HTTP to the compromised VM
gcloud compute firewall-rules create critical-fw-rule \
  --network=client-vpc \
  --direction=INGRESS \
  --priority=1000 \
  --action=DENY \
  --rules=tcp:80 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=compromised-vm

# Allow SSH to the bastion host
gcloud compute firewall-rules create bastion-fw-rule \
  --network=client-vpc \
  --direction=INGRESS \
  --priority=1000 \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=0.0.0.0/0 \
  --target-tags=bastion
```

### 2. Allow SSH to the compromised VM only from the bastion
```bash
gcloud compute firewall-rules create allow-ssh-from-bastion \
  --network=client-vpc \
  --direction=INGRESS \
  --priority=1000 \
  --action=ALLOW \
  --rules=tcp:22 \
  --source-ranges=$BASTION_IP/32 \
  --target-tags=compromised-vm
```

### 3. Enable VPC Flow Logs
```bash
gcloud compute networks subnets update my-subnet \
  --region=$REGION \
  --enable-flow-logs
```

### 4. Verify the setup
```bash
# List firewall rules on the VPC
gcloud compute firewall-rules list --filter="network:client-vpc"

# Inspect one rule
gcloud compute firewall-rules describe allow-ssh-from-bastion

# Confirm flow logs are on (should print True)
gcloud compute networks subnets describe my-subnet \
  --region=$REGION \
  --format="value(logConfig.enable)"

# SSH into the bastion host
gcloud compute ssh bastion-host --zone=$ZONE

# From the bastion, SSH to the compromised VM (use its internal IP)
ssh <compromised-vm-internal-ip>
```

## Screenshots
| Step | Screenshot |
|---|---|
| All firewall rules | ![Firewall rules](screenshots/01-firewall-rules-list.png) |
| Deny HTTP rule | ![critical-fw-rule](screenshots/02-critical-fw-rule.png) |
| Bastion SSH rule | ![bastion-fw-rule](screenshots/03-bastion-fw-rule.png) |
| SSH from bastion only | ![allow-ssh-from-bastion](screenshots/04-allow-ssh-from-bastion.png) |
| Flow logs enabled | ![Flow logs](screenshots/05-flow-logs-enabled.png) |
| Bastion to VM SSH | ![SSH test](screenshots/06-ssh-bastion-to-vm.png) |
| CLI verification | ![CLI verify](screenshots/08-cli-verify.png) |

## Security mapping
- **Incident response phases:** containment (firewall deny), secure investigation (bastion), detection and audit (flow logs)
- **Zero trust / micro-segmentation:** the VM accepts SSH only from one trusted source
- **MITRE ATT&CK:** relates to limiting Lateral Movement and spotting Exfiltration over network
- **CIS GCP Benchmark:** restrict open firewall rules, enable VPC Flow Logs

## What I learned
- Google Cloud firewall rules work at the VM level, so a compromised OS can't switch them off.
- A bastion host gives one controlled, loggable entry point instead of exposing every VM.
- Flow logs show who talked to what, which is key for tracing attackers and data exfiltration.
- Network tags let one rule target specific VMs.
- [Add one line of your own: what surprised you or went wrong]

## How I would improve this in production
- Limit bastion SSH to my own IP range instead of `0.0.0.0/0`
- Use IAP TCP forwarding or OS Login instead of a public bastion
- Send flow logs to BigQuery or a SIEM and alert on unusual traffic
- Snapshot the compromised disk for forensics before any changes
- Automate the isolation steps with a script or Terraform
