# 01 - Secure a Compromised VM

## Overview
A Compute Engine VM showed signs of compromise. In this lab I contained the threat, investigated what happened, and secured the VM using Google Cloud tools.

## Skills demonstrated
- Incident response and containment on Google Cloud
- VPC firewall rules and network tags
- VM isolation and investigation
- Log review in Cloud Logging
- Applying least privilege after an incident

## Tools and services used
Compute Engine, VPC firewall rules, Cloud Logging, Cloud Shell, gcloud CLI

## Scenario
[Write in your own words: what was compromised, how it was noticed, and what the risk was.]

## Steps I performed
1. **Identify:** [how you found the affected VM]
2. **Contain:** [firewall rule or isolation you applied]
3. **Investigate:** [what you checked and what you found]
4. **Remediate:** [what you changed to fix it]
5. **Verify:** [how you confirmed the fix worked]

## Key commands
```bash
# Replace with the commands you actually used in the lab
gcloud compute firewall-rules list
gcloud compute instances list
```

## Screenshots
Screenshots will be added in the `screenshots/` folder.

## Security mapping
- **Incident response phases:** detection, containment, eradication, recovery
- **MITRE ATT&CK:** [technique that applies]
- **CIS GCP Benchmark:** [relevant control, e.g. restrict open firewall rules]

## What I learned
- [Point 1]
- [Point 2]

## How I would improve this in production
- Set up alerts in Cloud Monitoring for suspicious firewall or login activity
- Enable Security Command Center
- Automate VM isolation with a script or Cloud Run function
- Use OS Login and avoid broad SSH access
