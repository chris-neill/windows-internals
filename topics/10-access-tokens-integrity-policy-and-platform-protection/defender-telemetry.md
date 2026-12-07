# Interpreting Defender detection and action records

[Chapter 10 — Access Tokens, Integrity Policy, and Platform Protection](../../10-access-tokens-integrity-policy-and-platform-protection.md)

The `Microsoft-Windows-Windows Defender/Operational` channel records what Defender Antivirus detected and what action it took. Begin with event 1116 to identify the reported threat, resource path, and detection time. A decision about the resource requires the corresponding action record. [Defender Antivirus event reference](https://learn.microsoft.com/en-us/defender-endpoint/troubleshoot-microsoft-defender-antivirus)

| Event ID | What to read |
| --- | --- |
| 1116 | Defender reports a detection. The threat name and ID identify the classification. The path identifies the affected resource. |
| 1117 | Defender reports an action. Read the action field to distinguish, for example, allowing a resource from quarantining it. |
| 1118 | Defender reports a noncritical error taking an action. Read the action, error code, and error description to identify what failed. |

A kernel provider can report a [memory read by the Defender service](defender-process-inspection.md), and the engine can report a [scan request](defender-engine-scan-events.md). To attribute an Operational-channel detection to either observation, look for a common resource or process lifetime and identifiers that link the records. Timestamp proximity alone cannot identify which scan produced a detection.

### Following a detection into the user session

A Defender detection record identifies the threat and resource. To investigate whether Windows displayed a notification, follow the matching notification into the affected user session. A call to the WinRT method `ToastNotifier.Show`, if captured for that notification, identifies a request to present it. To establish that a banner appeared, look for a shell-side observation of that banner in the session, such as a contemporaneous screen recording showing its contents. Defender’s notification settings also affect which messages a user receives. [ToastNotifier.Show](https://learn.microsoft.com/en-us/uwp/api/windows.ui.notifications.toastnotifier.show) · [Defender notification settings](https://learn.microsoft.com/en-us/defender-endpoint/configure-notifications-microsoft-defender-antivirus)

Windows Security Center has a separate meaning of *notification*. A client that calls `WscRegisterForChanges` registers a callback for changes that could affect security-provider health. Seeing that callback run gives the client a reason to query health again. It supplies neither a Defender detection ID nor a record of a banner appearing. [Windows Security Center change callback](https://learn.microsoft.com/en-us/windows/win32/api/wscapi/nf-wscapi-wscregisterforchanges)
