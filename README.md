# it-helpdesk-toolkit
Practical IT troubleshooting checklists, Microsoft 365 onboarding guides, and CompTIA study notes.
## Overview

`it-helpdesk-toolkit` is an open-source collection of practical IT administration resources maintained by Mohammed Sufi. It is designed to serve as a working reference for day-to-day helpdesk troubleshooting, Microsoft 365 user onboarding, and CompTIA certification preparation.

This is a new repository just starting out. Contributions, corrections, and suggestions are welcome as new guides and checklists are added over time.

## IT Helpdesk Troubleshooting Checklist

A structured 6-step troubleshooting workflow based on industry best practices:

1. **Identify the problem**
   - Gather information from the user and question them about recent changes.
   - Replicate the issue if possible and check system, application, and event logs.
   - Determine whether the issue affects a single user or multiple systems.

2. **Establish a theory of probable cause**
   - Start with the most common and obvious causes first (power, cables, network, credentials).
   - Consider both hardware and software factors, as well as internal vs. external dependencies.
   - Question the obvious and avoid overlooking simple configuration mistakes.

3. **Test the theory**
   - Test your hypothesis systematically, changing one variable at a time.
   - If the theory is confirmed, proceed to determine the next steps to resolve the issue.
   - If the theory is not confirmed, re-establish a new theory or escalate the ticket with documented findings.

4. **Establish a plan of action**
   - Outline the exact steps required to resolve the issue and implement the solution.
   - Assess potential impact on users, downtime, and data; notify stakeholders if needed.
   - Confirm rollback steps and backups before making significant configuration changes.

5. **Verify full system functionality**
   - Confirm the original issue is fully resolved from the user's perspective.
   - Verify related services and applications continue to operate normally.
   - Implement preventive measures if applicable to avoid recurrence.

6. **Document findings**
   - Record the symptoms, root cause, troubleshooting steps, and final resolution in the ticketing system.
   - Note any follow-up actions, patches, or configuration changes made.
   - Update internal knowledge base articles when the fix could help resolve future incidents.

## CompTIA Certification Study Roadmap

A progressive study roadmap covering core IT support, networking, cybersecurity, server administration, and cloud infrastructure:

- **CompTIA A+ (220-1201 / 220-1202)**
  - Core 1 (220-1201): Mobile devices, networking fundamentals, hardware, virtualization & cloud computing, and hardware/network troubleshooting.
  - Core 2 (220-1202): Operating systems (Windows, macOS, Linux), security fundamentals, software troubleshooting, and operational procedures.

- **CompTIA Network+ (N10-009)**
  - Networking concepts (OSI model, TCP/IP, subnetting, DNS, DHCP).
  - Network implementation, routing, switching, wireless standards, and cabling.
  - Network operations, monitoring, security, and systematic troubleshooting.

- **CompTIA Security+ (SY0-701)**
  - General security concepts, threats, vulnerabilities, and mitigations.
  - Security architecture, identity and access management (IAM), and network security.
  - Security operations, incident response, governance, risk, and compliance (GRC).

- **CompTIA Server+ (SK0-005)**
  - Server hardware installation, storage architectures (RAID, SAN, NAS), and maintenance.
  - Server administration, virtualization, scripting basics, and high availability.
  - Security, disaster recovery, backups, and server troubleshooting.

- **CompTIA Cloud+ (CV0-004)**
  - Cloud architecture, design, deployment models, and automation.
  - Cloud security controls, identity management, and compliance.
  - Cloud operations, resource optimization, scaling, and troubleshooting.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
