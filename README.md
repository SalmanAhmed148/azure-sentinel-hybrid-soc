# Azure Sentinel Hybrid SOC (`azure-sentinel-hybrid-soc`)

Hybrid-cloud host exposure detection and human-in-the-loop (HITL) SOAR pipeline connecting an Azure Arc-enabled Ubuntu host (`excitedchamp-Ubuntu-24-04-PC`) running `portdrift v1.3.0` to Microsoft Sentinel (`law-hybrid-soc-02`) and Logic Apps (`la-hybrid-soc-lab`).

## Scope & Boundaries

* **Host & Socket Auditing:** `portdrift v1.3.0` audits live sockets, UFW/firewall state, Docker `iptables` backend state, and empirical bind reachability (`--verify-bind --jsonl`), writing JSONL telemetry to `/var/log/portdrift/portdrift.jsonl`.
* **Ingestion & Detection:** Azure Monitor Agent (AMA) and a Data Collection Rule (DCR) ingest `portdrift` JSONL events into the custom table `PortdriftEvents_CL` in `law-hybrid-soc-02` (`rg-hybrid-soc-lab`). A scheduled analytics rule (`DRIFT-001`) creates high-severity incidents mapped to the `excitedchamp-ubuntu-24-04-pc` Host entity.
* **HITL SOAR Playbook:** An enabled Sentinel automation rule (`DRIFT`) invokes `la-hybrid-soc-lab` on incident creation to send an HITL notification email (`Send an email (V2)`) and post an audit comment on the incident (`Add comment to incident (V3)`).
* **NDR Scope Note:** `portdrift` is a host-socket and firewall-drift auditor, not a full packet-inspection Network Detection and Response (NDR) sensor. Packet-level IDS/NDR (such as Zeek or Suricata) is planned as a separate project baseline.

## Architecture

```mermaid
flowchart LR
    Host["Ubuntu Host<br/>excitedchamp-Ubuntu-24-04-PC<br/>(Azure Arc)"] --> PD["portdrift v1.3.0<br/>portdrift.jsonl"]
    PD --> AMA["AMA + DCR"]
    AMA --> LAW["Log Analytics<br/>law-hybrid-soc-02<br/>PortdriftEvents_CL"]
    LAW --> AR["Analytics Rule<br/>DRIFT-001"]
    AR --> AUTO["Automation Rule<br/>DRIFT"]
    AUTO --> LA["Logic App<br/>la-hybrid-soc-lab"]
    LA --> OUT["Email V2 +<br/>Incident Comment V3"]
```

## Repository Structure

```text
azure-sentinel-hybrid-soc/
├── README.md
├── architecture/
│   └── project_architecture_diagram.png
├── evidence-screenshots/
│   ├── portdrift_terminal.png
│   ├── sentinel_logs.png
│   ├── sentinel_logic_app.png
│   └── sentinel_incident.png
└── scripts/
    ├── sample-portdrift.json
    └── sample-portdrift.jsonl
```

## Proof of Execution

### 1. `portdrift` Audit & JSONL Output on Ubuntu
![portdrift Terminal Output](evidence-screenshots/portdrift_terminal.png)

### 2. Custom Table Query in Sentinel (`PortdriftEvents_CL`)
![Sentinel Logs Query](evidence-screenshots/sentinel_logs.png)

### 3. Logic App Playbook Run History (`la-hybrid-soc-lab`)
![Logic App Run History](evidence-screenshots/sentinel_logic_app.png)

### 4. Sentinel Incident & Host Entity
![Sentinel Incident](evidence-screenshots/sentinel_incident.png)
