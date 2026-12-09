# Automated SOC Alerting & VirusTotal Enrichment Pipeline (Wazuh + Python + Discord)

A lightweight, real-time Security Operations Center (SOC) automation pipeline built with **Wazuh SIEM**, **Python**, **VirusTotal API v3**, and **Discord Webhooks**. Whenever a high-severity alert or file change occurs on a monitored endpoint, Wazuh automatically extracts the file's SHA-256 hash, enriches it with VirusTotal threat intelligence, and dispatches an actionable alert to Discord.

## Architecture Flow

```text
[Windows 10 Endpoint]
   │  (Wazuh Agent + Real-Time FIM / Sysmon)
   ▼
[Wazuh SIEM Manager]
   │  (Rule Engine triggers Level 5+ Alert)
   ▼
[Custom Python Integration: /var/ossec/integrations/custom-discord]
   ├──► Extracts SHA-256 Hash ──► [VirusTotal API v3] ──► Malicious / Suspicious Score
   └──► Formats SOC Alert   ──► [Discord Webhook]   ──► Instant Notification in #general
