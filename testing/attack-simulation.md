# Attack Simulation & Validation Runbook

This document describes how I generated test telemetry to validate the custom detection rules and the Active Response configuration in this lab. All "attacks" are simulated from my own Windows 11 host against my own Ubuntu VM.

| Scenario | Rule tested | MITRE ATT&CK | Result |
| --- | --- | --- | --- |
| 1. SSH brute force + automated containment | `100101` + `firewall-drop` | T1110 (Brute Force) | Detected, IP blocked |
| 2. Windows Guest account enabled | `100200` | T1078 (Valid Accounts) | Detected (Level 12 alert) |

---

## Lab Context

- **Wazuh manager:** Ubuntu VM in Oracle VirtualBox (NAT mode with port forwarding)
- **Endpoint:** Windows 11 host with the Wazuh agent installed (agent 002)
- **Key networking detail:** traffic from the Windows host reaches the VM through the NAT gateway, so the manager sees the source as `10.0.2.2` (see [lessons-learned.md](../docs/lessons-learned.md))

---

## Before Testing: Validate the Rule Syntax

After editing `local_rules.xml`, check the rules before relying on them:

```bash
# Interactive rule tester: paste a raw log line and see which rules match
sudo /var/ossec/bin/wazuh-logtest

# Apply changes
sudo systemctl restart wazuh-manager
```

Sample line to paste into `wazuh-logtest` (paste it three times in a row to see the frequency rule trigger):

```text
Nov 14 15:36:06 ubuntu-vm sshd-session[11897]: Failed password for subhangi from 10.0.2.2 port 49932 ssh2
```

Keep these two logs open in separate terminals while testing:

```bash
sudo tail -f /var/ossec/logs/ossec.log
sudo tail -f /var/ossec/logs/active-responses.log
```

---

## Scenario 1: SSH Brute Force and Automated Containment

### Objective

Confirm that correlation rule `100101` fires after repeated SSH failures from one source IP, and that Active Response (`firewall-drop`) blocks that IP.

### Execution

From PowerShell on the Windows host, I attempted SSH logins with wrong passwords through the VirtualBox port-forward (host port `2222` to guest port `22`). Each attempt was an `ssh` command with several incorrect password prompts, all within a 120-second window:

```powershell
ssh subhangi@localhost -p 2222
# Enter an incorrect password at each prompt
```

### Expected Behavior

1. Each failed password matches baseline rule `5760`.
2. After 3 matching failures from the same source IP within 120 seconds, rule `100101` fires at level 10 (MITRE T1110).
3. Active Response runs `firewall-drop` against the source IP (`10.0.2.2`).

### Observed Results

- **Detection:** rule `100101` fired with `srcip` `10.0.2.2` and `frequency` 3, as shown in `active-responses.log` and the dashboard's SSH Authentication Activity panel.
- **Response:** `active-responses.log` recorded the `firewall-drop` script starting, receiving the alert for rule `100101`, and adding the block:

```text
2026/11/14 21:06:07 active-response/bin/firewall-drop: Starting
2026/11/14 21:06:07 active-response/bin/firewall-drop: {"version":1,"origin":{"name":"node01",...},"command":"add",...,"rule":{"level":10,"description":"Multiple SSH login failures observed from the same source IP","id":"100101",...}}
2026/11/14 21:06:07 active-response/bin/firewall-drop: Ended
```

- **Side effect:** Because `10.0.2.2` is the VirtualBox NAT gateway, blocking it immediately drops the active SSH session (`2222`) and Dashboard connection (`4433`). With `<timeout>60</timeout>` configured in the `<active-response>` block, the `iptables` rule automatically expires and restores connectivity after 60 seconds (see [lessons-learned.md](../docs/lessons-learned.md)).

### Recovery

Wait 60 seconds for the Active Response timeout to automatically remove the `iptables` block, or open the Ubuntu VM console directly in VirtualBox to flush the firewall rule immediately:

```bash
sudo iptables -F
```

### Evidence

![Active Response firewall-drop log and PowerShell test](../screenshots/03-active-response-firewall-drop.png)

![Custom SOC Activity Overview Dashboard](../screenshots/01-dashboard-overview.png)

---

## Scenario 2: Windows Guest Account Enabled

### Objective

Confirm that rule `100200` detects the built-in Guest account being enabled.

### Execution

From an elevated Command Prompt on the Windows host:

```cmd
net user guest /active:yes
```

Revert the change afterwards:

```cmd
net user guest /active:no
```

### Expected Behavior

1. The Wazuh agent forwards Windows Security event `4722` ("A user account was enabled").
2. Rule `100200` matches: parent rule `60103`, event ID `4722`, target user `Guest`.
3. A level 12 alert appears, tagged MITRE T1078.

### Observed Results

- **Detection:** Rule `100200` (Level 12, MITRE `T1078`) fired at `Nov 14, 2026 @ 19:37` (+0530) with description `"Windows Guest account was enabled."` after running `net user guest /active:yes` on the Windows 11 host.
- **Before-and-After Validation:** Earlier test runs (`18:45` and `19:24`) matched the default parent rule (`60103` — *"User account enabled or created"*), confirming that custom rule `100200` successfully specialized the alert for the built-in `Guest` account.

### Evidence

![Rule 100200 Windows Guest Account Enabled Alert](../screenshots/04-guest-account-alert.png)

## Limitations

- Attacks are simulated from the same host that runs the lab, so there is no real attacker diversity.
- Thresholds (3 attempts in 120 seconds, 60-second block timeout) are chosen for quick lab testing, not tuned against real traffic.
- Only password-based SSH failures are covered; other brute-force methods (for example, key-based or distributed attempts) are not tested.
