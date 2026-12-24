# Wazuh SIEM Home Lab
A home lab for real-time log collection, File Integrity Monitoring (FIM) and alert validation.

## Architecture
```mermaid
flowchart LR
  A[Windows agent] -->|events| B[Wazuh manager on Ubuntu] --> C[Dashboard]
```

## Environment
Wazuh [version], Ubuntu [version], Windows [version]

## Results
| Scenario | Rule ID | Outcome |
|---|---|---|
| File tampering | [ID] | [Detected / Missed] |
