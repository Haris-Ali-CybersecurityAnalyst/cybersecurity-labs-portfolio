![Haris Ali: Security Operations and Linux Engineering Labs](assets/banner.png)

# Security Operations and Linux Engineering Labs

Hands-on labs by **Haris Ali**, a Security+ certified analyst with nearly three years in IT and security. The finished labs build something, test it, and report what happened, including the parts that did not work.

## Start here

| If you are hiring for | Read these first |
|---|---|
| SOC or security analyst | [Lab 01: Enterprise Cloud SOC](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-01-enterprise-cloud-soc), then [Lab 05: Cloud Security Posture](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-05-cloud-security-posture) |
| Linux or systems administrator | [Lab 07: High-Availability Linux](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-07-high-availability-linux), then [Lab 06: Linux Fleet Management](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-06-linux-fleet-management) |
| Cloud security | [Lab 02: Zero Trust and IAM](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-02-zero-trust-iam), then [Lab 05: Cloud Security Posture](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-05-cloud-security-posture) |
| AI security | [Lab 03: AI Runtime Security](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-03-ai-runtime-security), then [Lab 04: AI Model Security](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-04-ai-model-security) |

## Security operations and cloud

| Lab | What it does | Recorded result | Status |
|---|---|---|---|
| [Lab 01: Enterprise Cloud SOC](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-01-enterprise-cloud-soc) | Detects commands run in VMs through the Azure control plane and automates the first response | 6 incidents, 29 alerts, and the cause of the duplicates | Completed |
| [Lab 02: Zero Trust and IAM](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-02-zero-trust-iam) | Workload access to data with no passwords and no public endpoint | 8/8 access tests | Completed |
| [Lab 05: Cloud Security Posture](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-05-cloud-security-posture) | Python scanner with 14 Azure controls | Pass rate from 37.04% to 96.77% | Completed |

## AI security

| Lab | What it does | Recorded result | Status |
|---|---|---|---|
| [Lab 03: AI Runtime Security](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-03-ai-runtime-security) | Prompt screening and default-deny control of AI tool use | 8/8 policy tests, 75% recall on 8 prompts | Completed |
| [Lab 04: AI Model Security](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-04-ai-model-security) | Evasion attacks, poisoned labels and signed models | FGSM accuracy from 13.60% to 64.10% | Completed |

## Linux and infrastructure

| Lab | What it does | Recorded result | Status |
|---|---|---|---|
| [Lab 06: Linux Fleet Management](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-06-linux-fleet-management) | Server hardening, access tests, and drift repair with Ansible | 16/16 access tests | Completed |
| [Lab 07: High-Availability Linux](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-07-high-availability-linux) | HAProxy and Nginx with TLS, failover and rolling upgrades | 303/303 requests during an upgrade | Completed |
| [Lab 08: Observability](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-08-enterprise-observability) | Prometheus and Grafana for three Linux nodes | Three nodes, six panels | In progress |
| [Lab 09: Storage and Disaster Recovery](https://github.com/Haris-Ali-CybersecurityAnalyst/lab-09-storage-disaster-recovery) | PostgreSQL backup and measured recovery | Design only | Planned |
| Lab 10: Secure Linux Platform | Capstone delivery path | Design only | Planned |

## How the results are reported

- **Results have files behind them.** Labs 01 to 07 each have an `evidence/` folder with logs, data exports or screenshots. Private details were removed first.
- **Original work comes first.** Labs 01, 02, 03, 05, 06 and 07 include the scripts, rules and configuration used in the lab, in `original/`. The rest of the code is a later reference version with example names and addresses.
- **Numbers are recounted.** In labs 01, 02, 03, 05 and 07, automated tests recalculate the results from the evidence on every change.
- **Weak results are kept.** Examples are the request lost during failover, the test run that created 14 incidents, the attack that the prompt filter missed, and the hardened model that PGD still defeats.
- **Planned means planned.** Labs 09 and 10 contain a design and no results.

## Contact

[LinkedIn](https://www.linkedin.com/in/harisali-infosec) · [Portfolio](https://haris-ali-cyber-analyst.netlify.app) · Islamabad, Pakistan · Open to remote roles
