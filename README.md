# Wazuh SOC Home Lab

A small Security Operations Center (SOC) lab running on a MacBook Air. It collects logs from my own machine, detects suspicious activity, and raises alerts in a SIEM dashboard.

## Architecture
- **Wazuh 4.14.7** single-node stack (manager, indexer, dashboard) running in Docker Desktop on Apple silicon
- **Docker memory capped at 4 GB** to fit an 8 GB laptop
- **Wazuh agent** installed on the MacBook (macOS 15.3.1, arm64), reporting to the manager over localhost

## Setup summary
1. Installed Docker Desktop and set the memory limit to 4 GB
2. Cloned the official wazuh-docker repo at tag v4.14.7
3. Generated TLS certificates with the provided generator
4. Started the stack with `docker compose up -d`
5. Logged in to the dashboard at https://localhost
6. Deployed the macOS agent from the dashboard's deploy wizard

## Detections

### 1. CIS benchmark scan (Security Configuration Assessment)
Wazuh scanned the Mac against the CIS Apple macOS 15 Sequoia Benchmark and scored it **63%**, flagged as below 80%. Failed checks included XProtect status and a missing login window banner.

### 2. Repeated failed sudo attempts (Rule 5404, level 10)
I entered a wrong sudo password three times. Wazuh raised "Three failed attempts to run sudo" as a level 10 alert, with the raw log, user, command, and agent name. 

## Lessons learned
- The agent only reports events after it starts, so earlier activity never appears
- The dashboard time range matters: a narrow range hid my alert at first
- Default rules cover authentication and configuration checks with no extra setup

## Next steps
- File integrity monitoring test
- Active Directory home lab, then feed its logs into Wazuh

## Screenshots
![CIS benchmark scan](01%20-%20cis%20benchmark-scan.png)
![Failed sudo alerts](02%20sudo-alerts.png)
![Alert details](03-sudo-alert-details.png)
