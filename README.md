# Network Incident Analysis – TCP SYN Flood (DoS) Attack
Overview

This project documents the investigation of a TCP SYN Flood (Denial of Service) attack targeting a web server.

The analysis was performed using Wireshark to examine captured network traffic, identify suspicious TCP connection patterns, and assess their impact on service availability.

Key Findings

Repeated TCP SYN requests from the observed source IP.

Incomplete connection attempts following the initial successful handshake.

TCP RST/ACK responses from the target server.

Connection resets and HTTP 504 Gateway Timeout responses affecting legitimate clients.

Mitigation Recommendations

Enable TCP SYN Cookies.

Configure connection rate limiting.

Implement firewall and IDS/IPS rules.

Monitor suspicious network traffic.

Apply progressive blocking based on repeated suspicious activity.

Tools Used

Wireshark

TCP/IP Protocol Analysis

Project Report

Refer to the PDF report in this repository for the complete investigation, packet evidence, impact assessment, and recommendations.

Disclaimer

This project is intended for educational purposes and is based on a simulated network incident.
