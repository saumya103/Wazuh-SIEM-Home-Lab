# Wazuh SIEM Home Lab
A home lab for real-time log collection, File Integrity Monitoring (FIM) and alert validation.

## Architecture
```mermaid
flowchart LR
  A[Windows agent] -->|events| B[Wazuh manager on Ubuntu] --> C[Dashboard]
```

## Environment
Wazuh [agents 5.0.0], Ubuntu [24.04.4], Windows [11]

## Dashboard

![Wazuh dashboard](screenshots/dashboard.png)
