
# Task 1: Basic Network Scanning with Nmap

## Objective
Perform a basic network scan using Nmap to identify open ports and running services on a local machine, and explain the security significance of each open port.

## Tools Used
- Nmap version 7.98 (Windows)
- Target: Localhost (127.0.0.1)

## Steps Performed

### 1. Verified Nmap Installation
Command used: `nmap --version`

Output confirmed Nmap version 7.98 was installed and working.

### 2. Performed the Scan
Command used: `nmap -sV 127.0.0.1 -oN nmap_scan_results.txt`

Flag breakdown:
- `-sV` : Detects the service and version running on each open port
- `-oN nmap_scan_results.txt` : Saves the output to a text file

### 3. Saved Results
The scan output was automatically saved to `nmap_scan_results.txt`, included in this repository.

## Scan Results

| Port | State | Service | Version |
|------|-------|---------|---------|
| 135 | open | msrpc | Microsoft Windows RPC |
| 445 | open | microsoft-ds | SMB (file/printer sharing) |
| 7070 | open | ssl/realserver | Streaming/media service |

Host: 127.0.0.1 (localhost)
Scan duration: ~13 seconds
Open ports found: 3

## Explanation of Open Ports

### Port 135 - msrpc (Microsoft Windows RPC)
Used by Windows for communication between programs and services (Remote Procedure Call).

Security significance: This port has historically been targeted by malware (e.g., the Blaster worm). If exposed to the internet without protection, it can allow remote attackers to exploit system services.

### Port 445 - microsoft-ds (SMB)
Used for Windows file and printer sharing (SMB protocol).

Security significance: One of the most commonly exploited ports. The WannaCry ransomware (2017) spread using an SMB vulnerability on this port. It should never be exposed to the public internet.

### Port 7070 - ssl/realserver
Typically associated with streaming media services.

Security significance: Less critical than the above, but any unnecessary open port increases the system's attack surface and should be reviewed/closed if not needed.

## Key Takeaways
- Even a personal computer runs background services that open network ports.
- Open ports are not dangerous by themselves, but they can be entry points if the service has vulnerabilities.
- Regular scanning helps identify and close unnecessary open ports, reducing security risk.

## Repository Contents
- `nmap_scan_results.txt` - Raw scan output
- `README.md` - This documentation file
- Screenshots - Proof of installation and scan execution

## Conclusion
This task provided hands-on experience using Nmap to scan a system, identify open ports and services, and understand their security implications - a foundational skill in network security.