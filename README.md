# Network-Based Intrusion Prevention System (NIPS) Using Suricata

## Project Overview

This project focuses on designing and implementing a Network-Based Intrusion Prevention System (NIPS) using **Suricata** to monitor, detect, and prevent suspicious network activities.

The project uses Kali Linux as the attacker machine and OWASP Broken Web Applications (BWA) as the vulnerable target environment. Suricata is deployed as a network security monitoring and prevention engine to inspect traffic, identify malicious patterns, generate security alerts, and block matching traffic when configured in IPS mode.

The primary objective is to understand how network-based intrusion detection and prevention systems work in real-world security environments.

## Project Objectives

- Deploy Suricata as a network IDS/IPS engine.
- Configure network monitoring and firewall policies.
- Detect suspicious network activities such as port scanning.
- Identify potentially malicious web traffic and attack patterns.
- Develop and configure custom Suricata detection rules.
- Implement inline intrusion prevention and traffic-blocking capabilities.
- Analyse security alerts and network traffic for investigation.

## Technologies & Tools

| Technology | Purpose |
|---|---|
| Suricata | Network IDS/IPS |
| Kali Linux | Security testing and attack simulation |
| OWASP BWA | Vulnerable web application target |
| Ubuntu Server | Suricata gateway |
| Nmap | Network scanning |
| Wireshark | Network packet analysis |
| Linux Firewall / NFQUEUE | Traffic filtering and inline inspection |

## Lab Architecture

The project uses an isolated virtual network consisting of three virtual machines.

```text
             ATTACK-NET
           192.168.10.0/24

        +-------------------+
        |    Kali Linux     |
        |  192.168.10.10    |
        |   Attacker VM     |
        +-------------------+
                  |
                  |
        +-------------------+
        |   Ubuntu Server   |
        | Suricata IDS/IPS  |
        |  Security Gateway |
        |                   |
        | NIC 1: 10.1       |
        | NIC 2: 20.1       |
        +-------------------+
                  |
                  |
             TARGET-NET
           192.168.20.0/24
                  |
        +-------------------+
        |     OWASP BWA     |
        |  192.168.20.10    |
        | Vulnerable Web VM |
        +-------------------+
```

**Network traffic flow:**

1. Kali Linux generates authorised security-testing traffic.
2. Traffic passes through the Ubuntu security gateway.
3. Suricata inspects network packets.
4. Configured rules identify suspicious activity.
5. In IDS mode, Suricata generates alerts.
6. In inline IPS mode, matching traffic can be dropped.

## Implementation Phases

### Phase 1: Lab Environment Setup
- Install and configure the virtual machines.
- Create isolated virtual networks.
- Configure network interfaces and IP addressing.
- Establish communication through the Suricata gateway.

### Phase 2: Suricata Installation and Configuration
- Install Suricata on Ubuntu Server.
- Identify network interfaces.
- Configure HOME_NET and network variables.
- Update and enable detection rules.

### Phase 3: Intrusion Detection Configuration
- Enable IDS monitoring.
- Configure network traffic inspection.
- Detect suspicious network scanning activities.
- Monitor potentially malicious web requests.

### Phase 4: Custom Suricata Rules
- Create custom detection signatures.
- Configure port scanning detection.
- Identify suspicious HTTP request patterns.
- Generate alerts for matching traffic.

### Phase 5: Intrusion Prevention Configuration
- Configure Suricata for inline IPS operation.
- Integrate Suricata with Linux NFQUEUE.
- Configure firewall policies.
- Test traffic-dropping capabilities.

### Phase 6: Attack Simulation and Analysis
- Perform controlled network scanning using Nmap.
- Simulate web security testing against OWASP BWA.
- Analyse Suricata security alerts.
- Inspect network traffic using Wireshark.
- Verify intrusion prevention functionality.

### Phase 7: Documentation and Reporting
- Document network architecture.
- Capture detection and prevention evidence.
- Record attack scenarios and investigation results.
- Prepare the final project report.

## Attack Scenarios

The following scenarios are planned for testing in the isolated lab:

| Test Scenario | Tool | Expected Result |
|---|---|---|
| Port Scanning | Nmap | Detect scanning activity |
| Network Reconnaissance | Nmap | Identify suspicious probes |
| HTTP Attack Patterns | curl / Browser | Generate matching alerts |
| SQL Injection Patterns | curl / Browser | Detect configured signatures |
| Directory Discovery | Gobuster | Monitor HTTP requests |
| Traffic Blocking | Suricata IPS | Drop matching traffic |

*Note: Detection and blocking results will be documented after practical implementation and testing.*

## Suricata Log Analysis

Suricata generates logs that help security analysts investigate suspicious network activities.

| Log File | Description |
|---|---|
| eve.json | Structured security events and alerts |
| fast.log | Human-readable intrusion alerts |
| stats.log | Network and engine statistics |
| suricata.log | Suricata service and configuration logs |

Example command to monitor alerts:

```bash
sudo tail -f /var/log/suricata/fast.log
```

Monitor structured event logs:

```bash
sudo tail -f /var/log/suricata/eve.json
```

Validate the Suricata configuration:

```bash
sudo suricata -T -c /etc/suricata/suricata.yaml
```

## Skills Demonstrated

- Network Security Monitoring
- Intrusion Detection and Prevention (IDS/IPS)
- Firewall Configuration
- Network Traffic Analysis
- Custom IDS/IPS Rule Development
- Security Alert Investigation
- Network Reconnaissance Detection
- Web Application Security Testing
- Linux Administration
- Incident Detection and Analysis

## Project Status

**Status:** In Progress

This project is being developed as a practical network security lab. Implementation, testing, detection results, and IPS validation evidence will be added as each phase is completed.

## Disclaimer

This project is developed strictly for educational and cybersecurity learning purposes. All security testing is performed within an isolated lab environment against intentionally vulnerable virtual machines.

Do not perform scanning, exploitation, or security testing against systems or networks without proper authorisation.

## Author

**Pankaj Shinde**

Cybersecurity Enthusiast | Aspiring SOC Analyst

GitHub: [ShindePankaj26](https://github.com/ShindePankaj26)
