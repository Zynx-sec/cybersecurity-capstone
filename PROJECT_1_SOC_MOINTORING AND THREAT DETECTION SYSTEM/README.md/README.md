A small SOC built with Splunk Enterprise, monitoring a Windows host (with Sysmon)
and an Ubuntu Lab VM (via the Splunk Universal Forwarder), with Kali Linux used
to simulate attacks.

## Contents
- `inputs.conf` — Splunk input configuration for Windows log collection
- `detection-rules.txt` — all 6 SPL detection rules used
- `architecture-diagram.png` — lab architecture diagram
- `screenshots/` — evidence of setup, attacks, detections, dashboard

## Tools
Splunk Enterprise, Sysmon, Windows Event Viewer, Ubuntu (Cisco CyberOps Lab VM),
Kali Linux, Nmap, Hydra, VirtualBox
