# Mini-SOC-BruteForce-Detection

## Project Overview
This is a practical Mini SOC (Security Operations Center) project that demonstrates the simulation of a brute force attack using Kali Linux as the attacker, Ubuntu as the victim, and Wazuh as the Security Information and Event Management (SIEM) system. The goal is to showcase how brute force attacks can be detected and analyzed in a SOC environment through log collection, alerting, and incident response.

---

## Objectives
- Simulate a brute force SSH attack from Kali Linux to an Ubuntu victim machine.
- Configure Wazuh as the SIEM platform to collect logs from the victim.
- Detect brute force attack attempts using Wazuh alert rules.
- Analyze alerts and logs to understand attack patterns.
- Demonstrate incident response steps after detection.

---

## Tools Used
- **Kali Linux:** Attacker machine for launching brute force attacks using tools like Hydra or Ncrack.
- **Ubuntu:** Victim machine targeted for brute force SSH login attempts.
- **Wazuh:** Open-source SIEM for log collection, monitoring, and alerting.
- **SSH:** Protocol targeted in brute force attack simulation.

---

## Environment Setup
1. **Kali Linux**: Set up with tools such as Hydra or Ncrack installed.
2. **Ubuntu Victim**: SSH service enabled and accessible.
3. **Wazuh Server**: Installed and configured to receive logs from the Ubuntu victim agent.
4. **Wazuh Agent**: Installed on Ubuntu to forward logs to the Wazuh server.

---

## Attack Methodology
- Launch brute force SSH attack from Kali Linux targeting the Ubuntu machine.
- Use Hydra or Ncrack with a username and password list to attempt multiple login attempts.
- The victim machine logs all SSH login attempts.
- Wazuh collects these logs and applies detection rules for brute force activities.

---

## Detection and Monitoring
- Wazuh generates alerts based on failed SSH login attempts and identifies brute force attack patterns.
- Alerts include details such as source IP, attempted usernames, and timestamps.
- Dashboard or Kibana interface (if configured) can be used for real-time monitoring and alert visualization.

---

## Incident Response
- Investigate the alert details to confirm brute force attack.
- Block the attacker IP address using firewall rules or fail2ban.
- Review system logs for any successful intrusions.
- Update detection rules or thresholds as necessary to reduce false positives.

---

## How to Use This Project
1. Clone this repository.
2. Follow the environment setup instructions.
3. Execute the brute force attack from Kali Linux.
4. Monitor the alerts generated in Wazuh.
5. Analyze logs and take appropriate incident response actions.

---

## Screenshots
*Add screenshots here of your attack commands, Wazuh alerts, Kibana dashboards, etc.*

---

## References
- [Wazuh Documentation](https://documentation.wazuh.com/)
- [Hydra Tool Guide](https://tools.kali.org/password-attacks/hydra)
- [Fail2ban Configuration](https://www.fail2ban.org/wiki/index.php/Main_Page)

---

## Author
Ningaraju S

---

## License
This project is licensed under the MIT License.
