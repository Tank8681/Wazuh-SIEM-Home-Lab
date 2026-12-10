# Wazuh SIEM Home Lab
### Self-Hosted Security Monitoring, Endpoint Detection & Custom Analytics

A self-hosted Security Information and Event Management (SIEM) environment built using Wazuh, Docker, and OpenSearch. This project explores endpoint security monitoring, Windows event collection, file integrity monitoring, network reconnaissance, threat intelligence integration, custom log processing, and security data visualization.

The environment combines existing security platforms with custom configurations, integrations, Python automation, and Vega-based dashboards to create a centralized security monitoring environment.

---

## Project Overview

This home lab was developed to gain practical experience deploying and managing SIEM infrastructure while exploring endpoint detection, network monitoring, log analysis, and security analytics.

The environment uses a self-hosted Wazuh deployment running through Docker Desktop on Windows. Windows endpoint telemetry is collected through Wazuh agents and Sysmon, while additional integrations and custom processing extend the platform's monitoring capabilities.

Beyond the initial deployment, the project includes custom Python-based application runtime tracking, GeoIP enrichment, Nmap network reconnaissance integration, and custom Vega visualizations for analyzing security and network activity.

### Key Objectives

- Deploy and manage a self-hosted Wazuh SIEM environment.
- Centralize endpoint telemetry and security event collection.
- Configure Windows endpoint monitoring using Sysmon.
- Explore File Integrity Monitoring (FIM).
- Integrate network reconnaissance through Nmap.
- Incorporate file reputation analysis through VirusTotal.
- Develop custom log processing and application runtime tracking.
- Create custom security analytics and visualizations using Vega.
- Explore geographic visualization of network activity using GeoIP enrichment.

---

## Infrastructure & Architecture

The environment is deployed locally using Docker Desktop and Docker Compose.

The Wazuh single-node deployment consists of three primary components:

| Component | Purpose |
|---|---|
| Wazuh Manager | Collects and analyzes endpoint security events, manages agents, and evaluates detection rules. |
| Wazuh Indexer | Stores and indexes security event data for searching and analysis. |
| Wazuh Dashboard | Provides the interface for monitoring, investigating, and visualizing security events. |

Additional components and integrations extend the monitoring environment, including Windows agents, Sysmon, Nmap, Python-based processing, and custom OpenSearch visualizations.

### Infrastructure Architecture

Initial Architecture Diagram Goals (Further Features Were Added and Removed)
<img width="562" height="1002" alt="CFD drawio" src="https://github.com/user-attachments/assets/61dad156-92f9-42cf-8a7f-e57109a22fa3" />

*Overview of the local SIEM deployment and its connected monitoring components.*

### Deployment Technologies

- Docker Desktop
- Docker Compose
- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard
- OpenSearch

---

## Endpoint Monitoring & Windows Telemetry

Windows endpoint monitoring is implemented through the Wazuh agent, allowing endpoint events and security telemetry to be forwarded to the centralized Wazuh environment.

### Wazuh Agent

The Wazuh agent provides endpoint visibility by collecting system events and monitoring configured security-related activity.

Monitoring capabilities explored include:

- Windows security event collection.
- Endpoint activity monitoring.
- Process execution telemetry.
- File integrity monitoring.
- Centralized security event analysis.

<!-- SCREENSHOT PLACEHOLDER: Wazuh agent status and endpoint overview -->

<img width="2553" height="1250" alt="Overview - Dashboard - Redactedpng" src="https://github.com/user-attachments/assets/4f961fb9-86b9-490e-90bd-bc80e3621933" />

### Sysmon Integration

Microsoft Sysmon was integrated to provide additional Windows system telemetry beyond standard endpoint monitoring.

Sysmon event collection provides visibility into activities such as process creation and other system-level events.

The integration was configured to collect and forward relevant telemetry into Wazuh for centralized analysis.

Areas explored include:

- Process creation events (Event ID 1).
- Process termination events (Event ID 5).
- Windows process activity.
- Security event correlation and investigation.


<img width="2538" height="1246" alt="Endpoint Monitoring - Redacted" src="https://github.com/user-attachments/assets/06b5a2c3-a962-4ed6-8e5c-3e69591506e1" />


### File Integrity Monitoring (FIM)

Wazuh File Integrity Monitoring was explored and configured to monitor selected files and directories for changes.

FIM provides visibility into file activity that may be relevant to security investigations, including modifications, additions, and deletions.


<img width="2531" height="1254" alt="File Integrity Monitoring - Redacted" src="https://github.com/user-attachments/assets/d889fba2-c772-4bf1-9df9-138b86673dc5" />


---

## Network Security & Reconnaissance

### Nmap Integration

Nmap was integrated into the monitoring environment to perform network reconnaissance and identify devices and services across the local network.

The integration connects network scanning activity with Wazuh monitoring, allowing scan-related events to be collected and investigated through the SIEM.

Work included:

- Network discovery and scanning.
- Integration of Nmap with Wazuh.
- Customization of the scanning environment to reach the local network.
- Monitoring and investigation of scan-related alerts.


<img width="2542" height="1248" alt="Threat Hunting - VirusTotal - RedactedI" src="https://github.com/user-attachments/assets/08742cb4-6278-41cf-a75a-39bed77f2a34" />


### Network Activity & Geolocation

A custom network visualization environment was developed using OpenSearch, GeoIP enrichment, and Vega.

A custom processing pipeline was configured to enrich destination IP information with geographic metadata. The resulting information was used to populate geographic visualizations of network activity.

This provided a way to explore network connections through geographic context rather than relying exclusively on raw IP addresses and event records.

<img width="2541" height="1261" alt="Geolocation Process Map - Visualization " src="https://github.com/user-attachments/assets/2e55ab11-c7db-4309-95ea-dd07f3652037" />


*Geographic visualization of network activity using enriched destination IP information.*

---

## Threat Intelligence Integration

### VirusTotal

VirusTotal integration was explored to incorporate file reputation information into the security monitoring environment.

The integration provides a way to investigate potentially suspicious files using external threat intelligence and reputation information.

<!-- SCREENSHOT PLACEHOLDER: VirusTotal integration or detection results -->

<img width="2528" height="1251" alt="VirusTotal Database - REDACTED" src="https://github.com/user-attachments/assets/60879b51-fe81-48e0-b1eb-65632a256dd4" />

---

## Custom Application Runtime Tracking

One of the custom software engineering components of this project is a Python-based application runtime tracking system.

The script processes Windows process activity collected through Wazuh archives and uses process creation and termination information to estimate application usage duration.

Rather than relying exclusively on individual process events, the implementation maintains tracking state and records application runtime information into dedicated OpenSearch indices.

### Implementation Details

- Python-based event processing.
- Queries Wazuh archive indices.
- Processes Windows process creation and termination telemetry.
- Maintains application tracking state between polling cycles.
- Calculates application runtime.
- Records application usage data in dedicated monthly indices.
- Integrates with OpenSearch for visualization and analysis.

The resulting data can be used to explore application usage patterns over time.





---

## Custom Vega Visualizations & Dashboards

Custom Vega specifications were developed to extend the visualization capabilities of the OpenSearch dashboard environment.

These visualizations provide additional ways to explore network activity, application usage, and security-related telemetry.

Custom visualization work included:

- Geographic network activity mapping.
- Network connection visualizations.
- Network relationship and activity analysis.
- Application usage analytics.
- Historical application activity.
- Custom tooltips and visualization formatting.

The visualizations use data collected and processed within the monitoring environment.

Network Traffic Sankey (With tooltips)
<img width="1372" height="970" alt="Network Traffic Sankey - Redacted" src="https://github.com/user-attachments/assets/c5df29a2-a0c6-433d-ba85-459b719ab962" />

Network Traffic Graphs
<img width="2541" height="1039" alt="IP Connections Graphs - Redacted" src="https://github.com/user-attachments/assets/b4a28ee0-31f0-4d85-b239-ab31ffa6a676" />


### Visualization Source Files

Custom Vega specifications are included in the `visualizations/` directory where appropriate.

These files provide examples of the custom queries, data transformations, and visualization configurations developed for the project.

---

## Technologies & Tools

| Technology | Application |
|---|---|
| Wazuh | SIEM and endpoint security monitoring |
| Docker Desktop | Local container management |
| Docker Compose | Multi-container deployment |
| OpenSearch | Security event indexing and analytics |
| Windows | Endpoint monitoring environment |
| Sysmon | Windows system telemetry |
| Nmap | Network reconnaissance |
| VirusTotal | File reputation and threat intelligence |
| Python | Custom application runtime tracking |
| Vega | Custom data visualization |
| GeoIP | Geographic enrichment of network data |
| JSON / XML | Configuration, event processing, and visualization definitions |

---

## Repository Structure

```text
Wazuh-SIEM-Home-Lab/
│
├── README.md
│
├── architecture/
│   └── CFD.drawio
│
├── screenshots/
│   ├── Endpoint Monitoring - Redacted.png
│   ├── File Integrity Monitoring - Redacted.png
│   ├── Overview - Dashboard - Redactedpng.png
│   ├── Threat Hunting - VirusTotal - RedactedI.png
│   ├── VirusTotal Database - REDACTED.png
│
├── visualizations/
│   └── VirusTotal Database - REDACTED.png
│   └── Geolocation Process Map - Visualization.png
│   └── IP Connections Graphs - Redacted.png
│   └── Network Traffic Sankey - Redacted.png
│
├── configurations/
│   └── sysmonconfig.xml



```

---

## Security & Privacy Considerations

This project runs in a local home lab environment. Configuration files and screenshots intended for public release are reviewed and sanitized to avoid exposing sensitive information.

Sensitive information excluded from public materials includes:

- Private and public IP addresses.
- Authentication credentials and API keys.
- Hostnames and personal usernames.
- Private certificates and connection information.
- Personal file paths and identifying endpoint information.

The public repository is intended to document the architecture, implementation, configurations, and custom development work without exposing the underlying private environment.

---

## Project Goals & Future Development

Potential areas for continued development include:

- Expanding custom detection rules and event correlation.
- Improving endpoint monitoring coverage.
- Extending application usage analytics.
- Developing additional custom Vega visualizations.
- Improving security event investigation workflows.
- Exploring additional threat intelligence integrations.

---

## Conclusion

This project provided hands-on experience deploying and extending a self-hosted SIEM environment.

By combining Wazuh, Docker, Windows endpoint telemetry, Sysmon, Nmap, OpenSearch, Python, and custom Vega visualizations, the home lab demonstrates practical experience with security infrastructure, endpoint monitoring, log processing, network reconnaissance, and security analytics.

The project also provided an opportunity to develop custom software and data processing components that extend the capabilities of an existing security monitoring platform.
