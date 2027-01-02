# Phase 3: DNS and DHCP Administration

## Project Overview

This phase demonstrates the configuration, administration, and verification of Domain Name System (DNS) and Dynamic Host Configuration Protocol (DHCP) services in a Windows Server 2022 Active Directory lab environment.

The objective was to configure reliable name resolution and automated IP address allocation for domain-connected client computers, perform administrative verification using PowerShell, and generate an audit report.

## Lab Environment

| Component | Configuration |
|---|---|
| Server OS | Windows Server 2022 |
| Server Hostname | LAB1 |
| Active Directory Domain | hasib.local |
| Server IP Address | 192.168.1.30 |
| Client Hostname | CLIENT1 |
| Client OS | Windows 10 Pro |
| Client IP Address | 192.168.1.100 |
| DNS Server | 192.168.1.30 |
| DHCP Scope | 192.168.1.0/24 |
| DHCP Address Pool | 192.168.1.100 – 192.168.1.200 |
| DHCP Lease Duration | 8 Days |

## 1. DNS Administration

Configured and verified DNS services on Windows Server 2022 to support Active Directory domain name resolution.

### Tasks Completed

- Verified that the DNS Server service was running.
- Configured and verified the `hasib.local` forward lookup zone.
- Verified the `1.168.192.in-addr.arpa` reverse lookup zone.
- Verified DNS A records for LAB1 and CLIENT1.
- Verified PTR records for reverse name resolution.
- Checked Active Directory service location records (SRV).
- Tested DNS name resolution from the server and domain-connected client.

### Important DNS Records

| Record Type | Host / Service | Value |
|---|---|---|
| A | LAB1 | 192.168.1.30 |
| A | CLIENT1 | 192.168.1.100 |
| PTR | 192.168.1.30 | LAB1.hasib.local |
| PTR | 192.168.1.100 | CLIENT1.hasib.local |
| SRV | LDAP | Port 389 |
| SRV | Kerberos | Port 88 |

### PowerShell Verification Commands

```powershell
Get-Service DNS

Get-DnsServerZone

Get-DnsServerResourceRecord -ZoneName "hasib.local"

Get-DnsServerResourceRecord -ZoneName "1.168.192.in-addr.arpa"

Resolve-DnsName lab1.hasib.local

Resolve-DnsName client1.hasib.local

Resolve-DnsName _ldap._tcp.dc._msdcs.hasib.local -Type SRV

Resolve-DnsName _kerberos._tcp.dc._msdcs.hasib.local -Type SRV
```

## 2. DHCP Administration

Configured and verified the DHCP Server role to provide automatic IPv4 address allocation to domain-connected client computers.

### Tasks Completed

- Verified that the DHCP Server service was running.
- Verified DHCP server authorization in Active Directory.
- Configured and activated the `Office-LAN-Scope`.
- Configured the DHCP address pool.
- Set the DHCP lease duration to 8 days.
- Configured DHCP scope options for DNS server and DNS domain.
- Verified active DHCP leases.
- Created a DHCP reservation for a fictional office network printer.
- Verified that the reserved IP address was excluded from available dynamic addresses.

### DHCP Configuration

| Setting | Value |
|---|---|
| Scope Name | Office-LAN-Scope |
| Network | 192.168.1.0/24 |
| Start IP | 192.168.1.100 |
| End IP | 192.168.1.200 |
| Lease Duration | 8 Days |
| DNS Server | 192.168.1.30 |
| DNS Domain | hasib.local |
| Reserved IP | 192.168.1.101 |
| Reservation Name | Office Network Printer |

**Note:** The printer reservation uses a fictional MAC address for demonstration purposes. It does not represent a physical printer.

### PowerShell Verification Commands

```powershell
Get-Service DHCPServer

Get-DhcpServerInDC

Get-DhcpServerv4Scope

Get-DhcpServerv4OptionValue -ScopeId 192.168.1.0

Get-DhcpServerv4Lease -ScopeId 192.168.1.0

Get-DhcpServerv4Reservation -ScopeId 192.168.1.0

Get-DhcpServerv4FreeIPAddress -ScopeId 192.168.1.0
```

## 3. Client-Side DHCP and DNS Verification

Verified network configuration and connectivity from the Windows 10 domain-connected client (CLIENT1).

### Tasks Completed

- Checked the client's assigned IPv4 address.
- Verified that the DNS server address was received from DHCP.
- Released and renewed the DHCP lease.
- Confirmed successful DHCP address allocation.
- Tested DNS resolution for LAB1 and CLIENT1.

### Client-Side Commands

```cmd
ipconfig /all

ipconfig /release

ipconfig /renew

ipconfig /flushdns

nslookup lab1.hasib.local

nslookup client1.hasib.local
```

**Verification Result:** CLIENT1 successfully received its DHCP configuration and resolved the domain server's hostname through DNS.

## 4. Audit Report

Generated a PowerShell-based DNS and DHCP audit report in CSV format to document the configuration and verification results.

**Report File:** `DNS-DHCP-Audit-Report.csv`

The report includes:

- DNS service status.
- Configured DNS zones.
- DNS A and PTR records.
- DHCP service status and authorization.
- DHCP scope configuration.
- DHCP scope options.
- Active client lease information.
- DHCP reservation information.

## 5. Screenshots and Evidence

The `Screenshots` directory contains evidence of the DNS and DHCP configuration and verification.

| Screenshot | Description |
|---|---|
| 01-DNS-Forward-Lookup.png | DNS forward lookup configuration |
| 02-DNS-Reverse-Lookup.png | DNS reverse lookup configuration |
| 03-DHCP-Scope.png | DHCP scope and address pool |
| 04-DHCP-Scope-Options.png | DHCP DNS scope options |
| 05-DHCP-Reservation.png | DHCP reservation configuration |

## 6. Skills Demonstrated

- Windows Server 2022 DNS administration.
- Forward and reverse DNS lookup configuration.
- DNS A, PTR, and SRV record verification.
- Windows DHCP Server administration.
- DHCP scope and lease management.
- DHCP reservation configuration.
- Active Directory DHCP authorization.
- Client-side IP configuration and troubleshooting.
- DNS and DHCP verification using PowerShell.
- Technical documentation and audit reporting.

## Conclusion

Successfully configured and verified DNS and DHCP services in a Windows Server 2022 Active Directory lab environment.

This phase demonstrates practical experience with centralized DNS management, automated IP address allocation, DHCP reservations, client network configuration, and PowerShell-based administrative verification.
