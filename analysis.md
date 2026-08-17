# Investigation Notes

## Scope
Lab-only packet capture analysis.

## TCP handshake
A normal TCP connection begins with SYN → SYN/ACK → ACK.

## DNS analysis
Review queried domains, response addresses, query frequency, and unusual destinations.

## HTTP analysis
Where HTTP is present, inspect request methods, hosts, URIs, and exposed plaintext data.

## Triage questions
- Is the destination expected?
- Is the protocol appropriate for the port?
- Is there repeated connection behavior?
- Is sensitive information transmitted without encryption?

## Conclusion
Record only observations supported by the PCAP. Do not label traffic malicious without evidence.
