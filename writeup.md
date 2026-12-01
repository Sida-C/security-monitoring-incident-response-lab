# Security Monitoring & Incident Response Lab Writeup

## Goal

The goal of this project was to build a beginner security monitoring lab using Wazuh and a Windows agent.

I wanted to practice using a SIEM-style platform to collect endpoint data, review Windows authentication events, understand how Wazuh organizes alerts, and document findings in an analyst-style format.

This project also included an additional ransomware IOC review using ANY.RUN to strengthen the security monitoring and investigation side of the lab.

## Setup Summary

The lab was built in two ways: first by installing Wazuh directly on an Ubuntu virtual machine in Oracle VirtualBox, then by deploying it with Docker Compose.

In both setups, a Windows endpoint was connected to the Wazuh manager using the Wazuh Windows agent.

The basic lab setup was:
```text
Windows Endpoint  --->  Wazuh Agent  --->  Wazuh Manager / Dashboard
```

The purpose of this setup was to practice collecting and reviewing Windows endpoint security data from a central dashboard.

## Windows Agent Setup

The Windows agent was installed on the Windows endpoint and configured to connect to the Wazuh manager.

During setup, I ran into an issue where the agent manager IP was not properly configured during command installation. The manager IP was set to:

```text
0.0.0.0
```

Because of this, the agent would not properly start or communicate with the Wazuh manager.

After troubleshooting, I corrected the manager IP configuration so the Windows agent could connect to the Wazuh manager successfully.

This helped me understand that agent-manager communication depends heavily on correct network configuration, especially the manager IP address.

## Authentication Events Reviewed

After the Windows agent was connected, I focused on reviewing Windows authentication-related events.

The main Windows Event IDs reviewed were:

| Event ID | Meaning                     |
| -------- | --------------------------- |
| 4624     | Successful logon            |
| 4625     | Failed logon                |
| 4672     | Special privileges assigned |
| 4648     | Explicit credential use     |

These events were chosen because authentication activity is useful for security monitoring. Successful logons, failed logons, privileged logons, and explicit credential use can all provide useful context during an investigation.

## Findings

At first, I had trouble finding the expected Windows Event IDs in Wazuh.

I expected to search directly for normal Windows Event IDs such as:

```text
4624
4625
4672
4648
```

However, while reviewing Wazuh, I discovered that Wazuh also uses its own `rule.id` system. This is separate from the normal Windows Event ID system.

This caused confusion at first because I was looking for Windows authentication activity using the wrong assumptions about how Wazuh organizes events.

After checking online sources and reading through Wazuh documentation, I found the threat hunting panel and learned that I could add Windows Event IDs as a visible field.

The field I used was:

```text
data.win.system.eventID
```

By adding this field as a row, I was able to view the original Windows Event IDs inside Wazuh while still using Wazuh's alert and rule system.

I also observed that Wazuh assigns alerts a `rule.level`. Higher rule levels generally indicate more suspicious or higher-priority activity. Most of the Windows authentication events I reviewed were logged around:

```text
rule.level: 3
```

This showed me that normal authentication events may be collected and categorized by Wazuh, but they are not always treated as highly suspicious on their own.

## Wazuh Field Lessons

One of the most important lessons from this project was understanding the difference between Wazuh rule fields and Windows event fields.

Important fields included:

| Field                     | Meaning                              |
| ------------------------- | ------------------------------------ |
| `rule.id`                 | Wazuh's internal rule identifier     |
| `rule.level`              | Wazuh's severity level for the alert |
| `data.win.system.eventID` | Original Windows Event ID            |
| `agent.name`              | Endpoint that generated the event    |
| `timestamp`               | Time the event was recorded          |

This was an important SIEM lesson because tools like Wazuh do not always display logs the same way they appear in Windows Event Viewer. The analyst needs to understand both the original log source and the SIEM's normalized fields.

## False Positive Considerations

The authentication events reviewed in this lab were not automatically malicious.

For example:

* Event ID 4624 can represent a normal successful login.
* Event ID 4625 can be caused by a mistyped password or stale credentials.
* Event ID 4672 can appear during normal administrator activity.
* Event ID 4648 can appear when explicit credentials are used for legitimate reasons.

This means authentication events require context before they should be treated as suspicious.

Useful context includes:

* Which user account was involved
* Which endpoint generated the event
* Whether the logon was expected
* Whether the activity happened at an unusual time
* Whether there were repeated failures
* Whether a failed login was followed by a successful login
* Whether privileged activity occurred afterward

## Alert Tuning and Noise Reduction

After reviewing the events collected by Wazuh, I identified several routine Windows events that appeared frequently and cluttered the events page. I created targeted suppression rules to reduce this noise and make potentially important activity easier to identify.

The events tuned during this process included:

* Routine non-network and non-service local logons
* System time change events caused by verified Windows time synchronization
* Successful Software Protection Service scheduling events
* Windows Error Reporting summary events

Routine local logon events were suppressed when they matched expected local account activity. These events were common on the endpoint and did not need to appear as alerts when they were associated with normal user or system behavior.

System time change events were suppressed only when they matched verified Windows time synchronization activity. Unexpected system time changes were not broadly suppressed because modifying the system clock could be suspicious and could affect event timestamps or investigation timelines.

Successful Software Protection Service scheduling events were also suppressed because they represented routine Windows licensing activity and appeared frequently without indicating a security issue.

Windows Error Reporting summary events were treated as log-only telemetry instead of actionable alerts. These events sometimes contained potentially useful information, including crash report details and dump-file paths, so I did not want to completely discard them. Keeping them as logs preserved the information for future searches or troubleshooting while preventing routine crash reports from cluttering the alerts page.

These were selected because they were among the most common benign events cluttering the Wazuh events page. The goal was not to suppress every event with the same name, but to suppress only activity that matched a verified routine pattern.

This tuning improved the signal-to-noise ratio of the dashboard and made more relevant events easier to identify. It also demonstrated that SIEM tuning requires balancing alert visibility with the need to retain useful security telemetry.

## Malware Sandbox Extension

After completing the Wazuh and Windows agent portion of the lab, I extended the project by reviewing ransomware behavior using ANY.RUN.

This was added to strengthen the SIEM and incident-response side of the project. Instead of only reviewing normal Windows authentication events, I also wanted to practice identifying indicators of compromise from suspicious malware behavior.

The sample reviewed was a CryptoLocker ransomware sample from theZoo.

The ANY.RUN analysis showed:

* Attempted communication with three command-and-control domains
* Use of `TASKKILL.EXE` to terminate processes
* Autorun registry modification for persistence

The detailed IOC review is documented in:

```text
ransomware-ioc-review.md
```

## What I Learned

This project helped me understand several important security monitoring concepts.

First, I learned that setting up the agent is only one part of the process. The analyst also needs to understand how to search, filter, and interpret the data after it arrives in the SIEM.

Second, I learned that Wazuh has its own rule system. Windows Event IDs still exist in the logs, but they may need to be added as fields, such as `data.win.system.eventID`, before they are easy to review.

Third, I learned that low-severity events can still be useful. Even if authentication events are only logged at a lower Wazuh rule level, they can still provide important context during an investigation.

I also learned that SIEM tuning should be based on verified context rather than only an event's name. Routine activity can be suppressed when fields such as the user account, process, service, or event source match an expected baseline. Unusual versions of the same event should remain visible so that tuning does not create unnecessary monitoring gaps.

Finally, the ANY.RUN ransomware IOC review helped connect endpoint behavior to real security investigation concepts, including C2 communication, process termination, persistence, and MITRE ATT&CK mapping.

## Next Steps

Possible future improvements include:

* Add Sysmon telemetry directly into Wazuh
* Create a custom Wazuh rule for suspicious authentication behavior
* Build a detection around repeated failed logons
* Compare Wazuh alerts against raw Windows Event Viewer logs
* Add screenshots showing the Wazuh threat hunting panel and `data.win.system.eventID`
* Expand the ransomware IOC review with Sigma or YARA detection ideas
* Add a short incident report based on the ransomware IOC findings

## Conclusion

This project started as a Wazuh SIEM learning lab using a Windows agent and Windows authentication events. The main technical challenge was learning how Wazuh organizes alerts differently from raw Windows Event Viewer logs.

The most important Wazuh lesson was understanding the difference between Wazuh `rule.id` values and original Windows Event IDs, and learning to use `data.win.system.eventID` to view the Windows Event ID inside the Wazuh threat hunting workflow.

The project also introduced practical SIEM tuning by suppressing verified routine local logons, Windows time synchronization events, Software Protection Service scheduling events, and treating Windows Error Reporting summaries as log-only telemetry. This reduced event clutter while preserving visibility into unexpected or potentially useful activity.

The project was extended with an ANY.RUN ransomware IOC review to connect the SIEM lab to a more realistic security investigation scenario.

-
