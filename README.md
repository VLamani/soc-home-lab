# Wazuh SIEM Home Lab

A home SOC lab built on VMware Workstation. It simulates a small network with an attacker machine, a monitored Linux endpoint, and a Wazuh SIEM. The lab detects repeated failed SSH logins with custom Wazuh rules, then investigates the alert the way an L1 SOC analyst would.

> Lab-only environment. All machines run on an isolated Host-Only network with no internet access. IP addresses and credentials are omitted.

## Architecture

![Architecture diagram](Architecture_Diagram.png)

| Component | Role | Version |
|---|---|---|
| Kali Linux | Attacker / test machine | Kali 2026.x |
| Ubuntu 24.04.5 LTS | Monitored endpoint, runs the Wazuh agent | Wazuh agent 4.14.8 |
| Wazuh server | Manager, indexer, and dashboard (all-in-one) | 4.14.8 |
| VMware Workstation | Hypervisor, hosts the Host-Only network (VMnet1) | Windows host |

**Network:** all three VMs are on a Host-Only network with no internet access. Each VM was tested for connectivity, and internet access was confirmed blocked.

## What this lab demonstrates

- Centralized log collection from a Linux endpoint into a SIEM
- Custom detection rules layered on top of Wazuh's built-in rules
- Alert triage and event investigation in the Wazuh dashboard
- Isolated network design for safe security testing
- Recovery after a full power cycle, with the agent reconnecting automatically

## Detection logic

The lab uses two custom rules in `local_rules.xml`:

```xml
<group name="local,custom_detection,">
  <rule id="100010" level="5">
    <if_sid>5503</if_sid>
    <description>Custom: Failed SSH/PAM login attempt</description>
  </rule>

  <rule id="100011" level="10" frequency="3" timeframe="120">
    <if_matched_sid>100010</if_matched_sid>
    <description>Custom: Brute-force - 3+ failed logins within 2 minutes</description>
    <group>authentication_failures,custom_brute_force,</group>
  </rule>
</group>
```

- **Rule 100010** (level 5) labels each failed login. It is chained to Wazuh's built-in PAM failure rule 5503.
- **Rule 100011** (level 10) fires when 3 or more of those failures occur within 120 seconds.

## Testing

1. Ran controlled SSH login attempts from Kali against the Ubuntu endpoint, using a wrong password.
2. Confirmed each attempt was logged as rule 100010 in the dashboard.
3. Confirmed rule 100011 fired once three separate failed logins occurred within 120 seconds.
4. Investigated the alert: source address, target account, timestamp, and raw log.
5. Power-cycled all VMs in order and confirmed the agent reconnected with the same IP.

## Screenshot

**Alert details for rule 100011**

![Alert details](screenshots/02-alert-details.png)

## What I learned

- **sshd groups multiple wrong passwords in one session into a single event.** To generate separate events, each attempt needs its own connection. This is why a rule that counts failures can appear not to work.
- **A frequency rule needs a parent rule.** The first version of rule 100011 chained to the wrong parent, so it never matched. Chaining it to rule 100010 fixed it.
- **Thresholds should match your test speed.** The first rule used 4 failures in 30 seconds, which was too tight for the test machine. Widening the window to 3 failures in 120 seconds made the rule reliable.
- **Rule descriptions must match the logic.** The first description still said "4+ failures in 30 seconds" after the rule changed. Keep them in sync.

## Limitations

- The lab is a single Wazuh all-in-one node, not a production cluster.
- Only one endpoint is monitored.
- Detection covers SSH password failures only. It does not cover key-based login, account lockout, or source reputation.
- Tests were run by hand, not with an automated attack tool.
- Earlier test rules (100001 and 100002) remain in the rules file. Rule 100002 never fired.

## Next steps

- Add an automated test tool (such as Atomic Red Team) to generate repeatable events.
- Add a second endpoint, such as a Windows host with Sysmon.
- Write a playbook for responding to the rule 100011 alert.

## Repository contents

```
README.md                                       this file
Architecture_Diagram.png                        network and detection diagram
SOC_Home_Lab_v1.0_Technical_Documentation.pdf   full technical documentation
screenshots/02-alert-details.png                redacted alert details
```

---

**Author:** Vishal Lamani
