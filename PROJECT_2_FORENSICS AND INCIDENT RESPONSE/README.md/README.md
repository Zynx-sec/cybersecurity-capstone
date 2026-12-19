# Project 2: Digital Forensics and Incident Response

This investigation reuses the genuinely compromised machines from Project 1
(the SOC project) rather than staging a separate scenario. The Ubuntu Lab VM
was brute-forced via SSH, and the Windows host had an unauthorized admin
account created on it. This project investigates both after the fact.

## Tools
Autopsy, Linux command-line tools (grep), Windows Event Viewer, SHA-256 hashing,
VirtualBox

## Contents
- `screenshots/` — evidence acquisition, Autopsy analysis, Windows Event Viewer
findings, and hash verification