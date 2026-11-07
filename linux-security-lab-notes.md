# Linux Security Lab Notes

Owner: Jeremy<br>
Date started: 11/6/26<br>
Host computer: Windows 11 HP Laptop<br>
Virtualization tool: Oracle Virtual Box

## Lab Boundary

I will only perform lab tasks on systems I own or systems explicitly assigned to me for this lab.<br>
I will not scan, test, probe, or attack public systems, school networks, employer networks, or third-party websites.<br>
My first target system will be an Ubuntu Server virtual machine.<br>
Kali Linux, when introduced later, will only be used against my own lab VMs.

## In Scope

| Asset | Role | Why it is allowed |
| --- | --- | --- |
| My host computer (Windows 11, `Jeremy`, `192.168.1.245`)  | Runs the lab | I own or control it |
| Ubuntu Server VM | Defensive target | Created only for this lab |
| Windows 11 VM | Defensive target | Created only for this lab |
| Private lab network | VM connectivity | Used only by lab VMs |

## Out of Scope

| Asset or activity | Why it is not allowed |
| --- | --- |
| Public websites | No permission to test them |
| Random internet IP addresses | No permission to scan them |
| School or employer networks | Not part of my personal lab |
| Real credentials or production data | Unsafe to store in a training lab |
| Real malware samples | Not appropriate for this beginner lab path |
| Home network | Discovery is not ownership or authorization. Keep to systems only YOU can control |

## Evidence I Will Capture

For each lab, I will capture one or more of:

- the command I ran;
- the configuration file or setting I changed;
- the relevant output;
- the log line or event I reviewed;
- the checklist result;
- a short explanation of what the result proves.

Host computer<br>
  |<br>
  +-- Ubuntu Server VM  (core target)<br>
  |<br>
  +-- Kali Linux VM     (later validation workstation, not used yet)<br>
  |<br>
  +-- Windows 11 VM     (later validation workstation, not used yet)<br>
All testing must stay inside this lab boundary. (Use Cisco Packet Tracer for detailed diagram)

## Checkpoint 001

I can explain what a cybersecurity lab is, what systems are in scope, what systems are out of scope, and why Kali Linux will only be used later against my own lab targets.
