# Wireshark Network Traffic Analysis

A beginner-friendly SOC analyst lab focused on packet capture analysis, TCP handshakes, DNS queries, HTTP traffic, and suspicious-traffic triage.

## Objective
Analyze a PCAP file in Wireshark and document useful observations that a Tier-1 SOC analyst could make during initial network investigation.

## Tools
- Wireshark
- TCP/IP fundamentals
- DNS, HTTP and TCP analysis

## Investigation workflow
1. Open the supplied/locally captured PCAP in Wireshark.
2. Identify the TCP three-way handshake.
3. Review DNS queries and responses.
4. Inspect HTTP traffic where available.
5. Use display filters to isolate traffic.
6. Record suspicious or unusual observations.
7. Document findings in `investigation/analysis.md`.

## Useful Wireshark filters

```text
dns
http
tcp
tcp.flags.syn == 1 && tcp.flags.ack == 0
http.request
http.response
ip.addr == 192.168.1.10
tcp.port == 80
```

## What to document
- Source and destination IPs
- Protocol and ports
- DNS domains queried
- HTTP hosts/URIs where visible
- TCP handshake observations
- Any plaintext credentials or sensitive data visible in a lab capture
- Unusual traffic patterns

> Only analyze traffic you own or have explicit permission to inspect.

## Evidence
Put screenshots in `screenshots/` and reference them from the investigation report.

## Resume bullet
- Analyzed network traffic in Wireshark, using TCP/DNS/HTTP filters to investigate communication patterns and document suspicious observations in an incident-style report.
