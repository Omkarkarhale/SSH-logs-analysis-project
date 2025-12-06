# SSH-logs-analysis-project
# Overview

In this project, I performed a complete analysis of SSH traffic and authentication activity using Splunk. The SSH logs were normalized into structured fields such as event_type, id.orig_h, and id.resp_h, allowing me to run focused detection queries.
The goal of this analysis was to detect failed login attempts, brute-force attacks, successful authentications, and suspicious connections without valid authentication.


# Analysis Queries & Screenshots

1️⃣ Event Type Distribution

Query:
index=ssh_logs | stats count by event_type

Purpose:
This query gives a complete overview of all SSH-related events such as successful logins, failed attempts, brute-force patterns, unauthorized access, etc.

Insight:
Helps to quickly understand the volume and type of SSH activity happening in the environment.

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/82ad999e-22f3-44c0-aaf9-765065ddf9f3" />



2️⃣ Analyze Failed Login Attempts

Query:
index=ssh_logs event_type="Failed SSH Login"| stats count by id.orig_h

Purpose:
Identifies source IPs that attempted to log in and failed.

Insight:
Shows attacker IPs generating failed logins.
Useful for brute-force detection and blocking malicious IPs.

<img width="956" height="540" alt="image" src="https://github.com/user-attachments/assets/d6616d8f-af60-46c5-adb8-e1284ae70039" />



3️⃣ Detect Multiple Failed Authentication Attempts (Brute Force)

Query:
index=ssh_logs event_type="Multiple Failed Authentication Attempts"| stats count by id.orig_h, id.resp_h

Purpose:
Specifically detects brute-force attacks where a single IP is trying multiple authentication attempts rapidly.

Insight:
Shows attacker (id.orig_h)
Shows targeted server (id.resp_h)
Confirms brute-force behavior.

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/e7251379-62d7-4498-82f0-f61059254ed6" />



4️⃣ Track Successful SSH Logins

Query:
index=ssh_logs event_type="Successful SSH Login"| stats count by id.orig_h, id.resp_h

Purpose:
Shows which IPs successfully authenticated into the server.

Insight:
Helps detect if an attacker successfully logged in.
Useful for confirming compromise indicators.

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/a2bbb8c5-1f50-49c9-8057-a96ef4d35b32" />



5️⃣ Detect Suspicious Connections Without Authentication

Query:
index=ssh_logs event_type="Connection Without Authentication"| stats count by id.orig_h

Purpose:
Finds SSH connections where the attacker initiates the session but does NOT attempt authentication.

Insight:
This type of activity is suspicious because it indicates:
Port scanning
SSH service probing
Attackers mapping active hosts before brute-force starts

<img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/9e778448-abf2-4045-8743-91223a0b5d88" />



# Conclusion

This project demonstrates complete SSH forensic analysis using Splunk with event-based detection logic. Using structured fields like event_type, id.orig_h, and id.resp_h, I built accurate detections for brute-force attacks, unauthorized access, and suspicious reconnaissance activity. This approach mirrors real SOC workflows and showcases my ability to analyze logs, write SPL queries, and identify security threats efficiently.
