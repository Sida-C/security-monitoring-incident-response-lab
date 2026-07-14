# Security Monitoring & Incident Response Lab

A beginner defensive cybersecurity lab focused on learning Wazuh, Windows endpoint monitoring, authentication event review, and ransomware IOC analysis.

The main purpose of this project was to practice using Wazuh as a SIEM-style platform with a Windows agent. After setting up the lab and reviewing Windows authentication events, I extended the project by analyzing a CryptoLocker ransomware sample in ANY.RUN and documenting related indicators of compromise.

## Repository Files

### `writeup.md`

Main project writeup.

This file documents the Wazuh lab setup, Windows agent configuration, authentication events reviewed, issues encountered, findings, false positive considerations, and what I learned while using Wazuh for endpoint monitoring.

### `ransomware-ioc-review.md`

Ransomware IOC review.

This file documents the additional ANY.RUN malware sandbox analysis. It focuses on CryptoLocker-related indicators, including command-and-control domains, `TASKKILL.EXE` usage, autorun registry modification, MITRE ATT&CK mapping, detection opportunities, and analyst notes.

## Project Focus

This project demonstrates:

* Wazuh lab setup
* Windows agent configuration
* Windows authentication event review
* Understanding Wazuh rule fields and Windows Event IDs
* Basic SIEM investigation workflow
* Ransomware IOC review using ANY.RUN
* MITRE ATT&CK mapping
* Defensive documentation

## Safety Notice

This repository does not include malware binaries, extracted samples, archive passwords, or instructions for executing malware.

The ransomware analysis was performed through ANY.RUN as an online sandbox. The indicators listed in the IOC review are included only for defensive documentation and should not be visited or interacted with.
