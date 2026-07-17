# Ransomware IOC Review

## Overview

This document reviews indicators of compromise observed during analysis of a CryptoLocker ransomware sample using ANY.RUN.

This was added as an extension to my Wazuh security monitoring lab. The main Wazuh project focused on setting up a Windows agent and reviewing authentication events. This IOC review adds a malware-analysis and incident-response component by documenting ransomware behavior from an online sandbox report.

## Sample Context

* Malware family: CryptoLocker
* Sample archive: `CryptoLocker_22Jan2014.zip`
* Source: theZoo
* Sandbox used: ANY.RUN
* Analysis type: Dynamic sandbox behavior review

The malware sample is not included in this repository.

## IOC Summary

| IOC Type          | Indicator                           | Notes                                                             |
| ----------------- | ----------------------------------- | ----------------------------------------------------------------- |
| C2 domain         | `cabin.su`                          | Observed as attempted outbound command-and-control communication. |
| C2 domain         | `hips.su`                           | Observed as attempted outbound command-and-control communication. |
| C2 domain         | `yot.su`                            | Observed as attempted outbound command-and-control communication. |
| Process           | `TASKKILL.EXE`                      | Used to terminate processes during sample execution.              |
| Registry behavior | Autorun registry value modification | Indicates possible persistence behavior.                          |

## Command-and-Control Domains

The sample attempted outbound communication to the following domains:

```text
cabin.su
hips.su
yot.su
```

These domains were treated as command-and-control indicators because they appeared during sandbox analysis of a known ransomware sample.

### Why This Matters

Command-and-control communication can allow malware to:

* Report that a host is infected
* Receive configuration data
* Retrieve additional instructions
* Support follow-on activity
* Communicate with attacker-controlled infrastructure

### Defensive Use

A defender could use these indicators to:

* Search DNS logs
* Search proxy logs
* Search firewall logs
* Search endpoint network telemetry
* Identify other hosts attempting to contact the same domains
* Build an investigation timeline around first contact
* Block the domains if confirmed malicious in the environment

### False Positive Considerations

Not every outbound connection is malicious. However, these domains are suspicious in this review because they were observed during analysis of a known ransomware sample.

Before taking action in a real environment, an analyst should review:

* The process responsible for the connection
* The timestamp of the connection
* The host that made the request
* DNS resolution history
* Whether other suspicious activity happened around the same time

## Process IOC: TASKKILL.EXE

The sample used:

```text
TASKKILL.EXE
```

This behavior was mapped to:

```text
MITRE ATT&CK T1489 - Service Stop
```

### Why This Matters

`TASKKILL.EXE` is a legitimate Windows utility, but malware can abuse it to terminate processes.

Ransomware may attempt to stop processes that interfere with:

* File encryption
* Backup access
* Recovery tools
* Security tools
* Databases
* Browsers
* Productivity applications

### Detection Idea

Potential detection logic:

```text
Alert when TASKKILL.EXE is executed by an unusual parent process, executed repeatedly, or used against security, backup, database, browser, or productivity processes.
```

### Fields to Review

Useful fields include:

* Process name
* Parent process name
* Command line
* Target process
* User
* Host
* Timestamp
* Related process tree

### False Positive Considerations

`TASKKILL.EXE` can be used legitimately by:

* Administrators
* Troubleshooting scripts
* Software installers
* IT automation tools
* Users closing frozen applications

It becomes more suspicious when:

* The parent process is unusual
* The command targets security tools
* The activity occurs near other suspicious indicators
* The process execution is connected to malware sandbox behavior

## Persistence IOC: Autorun Registry Modification

The sample modified an autorun registry value.

This behavior was mapped to:

```text
MITRE ATT&CK T1547.001 - Registry Run Keys / Startup Folder
```

### Why This Matters

Autorun registry keys are commonly used to start programs when a user logs in or when the system starts.

Malware may modify these locations to maintain persistence after reboot or user logon.

### Registry Locations to Review

Common autorun locations include:

```text
HKCU\Software\Microsoft\Windows\CurrentVersion\Run
HKCU\Software\Microsoft\Windows\CurrentVersion\RunOnce
HKLM\Software\Microsoft\Windows\CurrentVersion\Run
HKLM\Software\Microsoft\Windows\CurrentVersion\RunOnce
```

### Detection Idea

Potential detection logic:

```text
Alert when an unusual process creates or modifies autorun registry values, especially if the value points to a user-writable path or suspicious executable.
```

### Fields to Review

Useful fields include:

* Registry key path
* Registry value name
* Registry value data
* Process responsible for the change
* Parent process
* User
* Host
* Timestamp

### False Positive Considerations

Autorun registry changes can happen during normal software installation, updater configuration, or user application setup.

The behavior becomes more suspicious when:

* The process responsible is unknown
* The executable path is unusual
* The file is stored in a user-writable directory
* The change occurs near other suspicious activity
* The registry value uses a random or misleading name

## MITRE ATT&CK Mapping

| Observed Behavior                                             | Technique                                      | Tactic                             | Explanation                                                                                              |
| ------------------------------------------------------------- | ---------------------------------------------- | ---------------------------------- | -------------------------------------------------------------------------------------------------------- |
| Use of `TASKKILL.EXE` to terminate processes                  | T1489 - Service Stop                           | Impact                             | The malware attempted to stop processes, which may interfere with normal system activity or recovery.    |
| Autorun registry value modification                           | T1547.001 - Registry Run Keys / Startup Folder | Persistence / Privilege Escalation | The malware modified a startup-related registry location that may allow execution after reboot or logon. |
| Outbound communication to `cabin.su`, `hips.su`, and `yot.su` | Command and Control behavior                   | Command and Control                | The malware attempted to communicate with external infrastructure.                                       |

## Recommended Defensive Actions

If these indicators were found in a real environment, recommended actions would include:

1. Isolate the affected endpoint.
2. Preserve relevant logs and forensic artifacts.
3. Search for the C2 domains across DNS, proxy, firewall, and endpoint logs.
4. Review process creation events around `TASKKILL.EXE`.6
5. Review registry modification events related to autorun keys.
6. Identify the parent process responsible for suspicious behavior.
7. Check for the same indicators on other hosts.
8. Block known malicious domains if appropriate.
9. Reimage or restore the host from a known-good backup if compromise is confirmed.

## Analyst Assessment

The combination of C2 connection attempts, process termination, and autorun registry modification strongly supports a malicious assessment.

While each behavior can have legitimate explanations on its own, the combined pattern is consistent with ransomware activity:

* C2 communication suggests external coordination or reporting.
* `TASKKILL.EXE` usage suggests process interference.
* Autorun registry modification suggests persistence.

## Connection to the Wazuh Lab

This IOC review connects back to the main Wazuh project because the same types of behaviors could be useful to monitor in a SIEM environment.

For example, a Wazuh-based investigation could look for:

* Windows process execution involving `TASKKILL.EXE`
* Registry modifications to autorun locations
* Endpoint connections to known suspicious domains
* Related alerts grouped by host and timestamp

The ANY.RUN analysis helped provide realistic suspicious behavior to think about after learning the basics of Wazuh and Windows event review.

## Conclusion

The ANY.RUN analysis of the CryptoLocker sample showed several useful ransomware indicators: attempted communication with `cabin.su`, `hips.su`, and `yot.su`, use of `TASKKILL.EXE`, and autorun registry modification.

These findings support the security monitoring lab by showing how malware behavior can be translated into IOCs, detection ideas, MITRE ATT&CK mappings, and analyst investigation questions.
