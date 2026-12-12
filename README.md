# FortiGate Small Office Internet Gateway Lab

A hands-on lab that builds a small office network protected by a FortiGate next-generation firewall. The FortiGate gives LAN users internet access with source NAT, hands out IP addresses with DHCP, blocks social media with a web filter, and logs all traffic. Every step is verified with logs, the packet sniffer and debug flow, and one fault (NAT disabled) is broken on purpose and troubleshot.

Built while studying for **Fortinet NSE 4 – FortiOS Administrator**.

![Network diagram](screenshots/00-network-diagram.png)

---

## Contents

1. [Lab environment](#1-lab-environment)
2. [Topology and IP plan](#2-topology-and-ip-plan)
3. [Configuration](#3-configuration)
4. [Client tests](#4-client-tests)
5. [Traffic verification](#5-traffic-verification)
6. [Web filtering](#6-web-filtering)
7. [Administrator security](#7-administrator-security)
8. [Break and fix: NAT disabled](#8-break-and-fix-nat-disabled)
9. [Lab notes and limitations](#9-lab-notes-and-limitations)
10. [Skills demonstrated](#10-skills-demonstrated)
11. [Next steps](#11-next-steps)

---

## 1. Lab environment

| Item | Details |
|---|---|
| Platform | EVE-NG running in VMware Workstation |
| Firewall | FortiGate VM (KVM), FortiOS **7.4.13**, permanent evaluation license |
| Internet access | EVE-NG **Cloud0**, bridged to VMware NAT (VMnet8) |
| Clients | Windows 7 (`Win`), Debian 7 Linux (`Linux-PC`), VPCS |
| Management | Admin laptop browser and SSH to port1 |

**License status and version**

![License status](screenshots/02-license-status.png)

---

## 2. Topology and IP plan

![EVE-NG topology](screenshots/01-eve-ng-topology.png)

| Device | Interface | IP address | Role |
|---|---|---|---|
| FGT-LAB | port1 (WAN) | 192.168.74.129/24 (DHCP) | Internet side |
| FGT-LAB | port2 (LAN) | 10.0.1.254/24 | LAN gateway, DHCP server |
| FGT-LAB | port3 | — | Not used (reserved for a DMZ lab) |
| VMware NAT | — | 192.168.74.2 | Upstream gateway and DNS ("ISP") |
| VPCS | eth0 | 10.0.1.100 (DHCP) | Test client |
| Linux-PC | e0 | 10.0.1.101 (DHCP) | Test client (curl) |
| Win | e0 | 10.0.1.102 (DHCP) | Test client (cmd) |

---

## 3. Configuration

### 3.1 Interfaces

port1 is the WAN and gets its IP address from DHCP. port2 is the LAN gateway. Each interface has a role and an alias.

![Interfaces](screenshots/03-interfaces.png)

```
config system interface
    edit "port1"
        set alias "WAN"
        set mode dhcp
        set role wan
    next
    edit "port2"
        set alias "LAN"
        set ip 10.0.1.254 255.255.255.0
        set allowaccess ping https ssh
        set role lan
    next
end
```

### 3.2 DHCP server on the LAN

Clients receive an address from 10.0.1.100–10.0.1.200, with the FortiGate as their gateway and DNS from the system DNS.

![DHCP server](screenshots/04-dhcp-server.png)

### 3.3 Default route

Because port1 uses DHCP, the FortiGate learns its default route automatically. No static route was needed. The route has distance 5, the default for DHCP-learned routes.

![Routing table](screenshots/05-routing-table.png)

### 3.4 Firewall policy

One policy allows the LAN to reach the internet. It follows least privilege (only HTTP, HTTPS, DNS and ICMP), uses source NAT, applies the web filter with certificate inspection, and logs all sessions.

![Firewall policy GUI](screenshots/06-firewall-policy-gui.png)

![Firewall policy CLI](screenshots/07-firewall-policy-cli.png)

---

## 4. Client tests

All three clients received an address from the FortiGate DHCP server, reached the internet and resolved names.

**Windows 7:** `ipconfig`, `ping 8.8.8.8`, `nslookup www.google.com`

![Windows client tests](screenshots/08-win-client-tests.png)

**Debian Linux:** `ping` and `curl -I https://google.com` (HTTP 301 = the web request succeeded)

![Linux client tests](screenshots/09-linux-client-tests.png)

**VPCS:** `ip dhcp`, `show ip`, `ping 8.8.8.8`

![VPCS client test](screenshots/10-vpcs-client-test.png)

---

## 5. Traffic verification

### 5.1 Forward traffic log

Every session from the three clients matches policy **LAN-to-Internet (1)** and is accepted.

![Forward traffic log](screenshots/11-forward-traffic-log.png)

### 5.2 Packet sniffer: source NAT in action

```
diagnose sniffer packet any "icmp and host 8.8.8.8" 4 6
```

The ping enters **port2** from the private address 10.0.1.101 and leaves **port1** with the FortiGate's WAN address 192.168.74.129. The reply comes back to the WAN address and is translated back to the client.

![Packet sniffer](screenshots/12-packet-sniffer-nat.png)

### 5.3 Debug flow: how the FortiGate decides

```
diagnose debug flow filter addr 8.8.8.8
diagnose debug flow show function-name enable
diagnose debug flow trace start 2
diagnose debug enable
```

The trace shows each step for one packet:

1. Packet received on port2 from 10.0.1.100 and a new session created
2. Route lookup: `find a route ... gw-192.168.74.2 via port1`
3. Policy check: `Allowed by Policy-1: SNAT`
4. Source NAT: `SNAT 10.0.1.100->192.168.74.129`
5. Reply matched to the existing session and translated back (`DNAT 192.168.74.129 -> 10.0.1.100`)

![Debug flow](screenshots/13-debug-flow.png)

---

## 6. Web filtering

A web filter profile, **Block Social**, uses a static URL filter to block `*facebook.com` and `*tiktok.com` (wildcard, action Block). It is applied to the LAN-to-Internet policy with the **certificate-inspection** SSL profile, so HTTPS sites can be filtered by domain name without decrypting them (see the policy in section 3.4).

**Test from the Linux client:**

![Web filter test](screenshots/14-web-filter-https-test.png)

The same client opens `https://google.com` normally (section 4), but the HTTPS request to facebook.com fails with a certificate error. When the FortiGate blocks an HTTPS site, it answers with its own block page and certificate, which the client does not trust, so curl refuses the connection. An HTTP request to `http://www.facebook.com` returns **HTTP 403 Forbidden** from the FortiGate block page.

A static URL filter was used because FortiGuard web filtering categories need a FortiGuard license, which the evaluation license does not include.

---

## 7. Administrator security

A separate super_admin account, **netadmin**, was created so that changes can be traced to a person. Login is restricted to **trusted hosts**: the admin laptop's network (192.168.74.0/24) and the LAN (10.0.1.0/24).

![Admin trusted hosts](screenshots/15-admin-trusted-hosts.png)

Good practice applied or noted:
- Personal admin accounts instead of sharing `admin`
- Trusted hosts on admin accounts (they fully protect the login page only when **every** admin account has them)
- Idle timeout for admin sessions
- Configuration backed up before testing

---

## 8. Break and fix: NAT disabled

**Fault:** NAT was disabled on the LAN-to-Internet policy.

```
config firewall policy
    edit 1
        set nat disable
    next
end
```

**Symptom:** the Windows client could no longer ping 8.8.8.8 (100% loss).

![Ping fails](screenshots/16-breakfix-nat-disabled-ping.png)

**Diagnosis:** the packet sniffer shows requests leaving port1 with the **private** source address 10.0.1.102, and no replies come back.

![Sniffer without NAT](screenshots/17-breakfix-nat-disabled-sniffer.png)

**Root cause:** 10.0.1.0/24 is a private network. The upstream router (VMware NAT, acting as the ISP) has no route back to it, so replies are never delivered. Traffic to the internet needs source NAT to the WAN address.

**Fix and verification:** NAT re-enabled with `set nat enable`. The sniffer now shows the source translated to 192.168.74.129 and echo replies returning to the client.

![NAT fixed](screenshots/18-breakfix-nat-fixed.png)

---

## 9. Lab notes and limitations

- **Evaluation license:** limited to 1 vCPU, 2 GB RAM, and 3 interfaces, 3 firewall policies and 3 routes; no FortiGuard services. The lab was designed to fit these limits.
- **Admin access on the WAN interface:** the FortiGate is managed from the laptop through port1, because the lab clients have no modern browser. This is a lab-only exception. In a real network, WAN admin access should be disabled (HTTP should never be allowed), and remote administration should go through a VPN or a dedicated management network.
- **Old client operating systems:** Windows 7 and Debian 7 cannot open many modern HTTPS sites, so some tests use HTTP or the command line.
- **DNS:** clients use the system DNS, which is the VMware NAT DNS server learned through DHCP on port1.

---

## 10. Skills demonstrated

- FortiGate VM deployment in EVE-NG and evaluation licensing
- Interface configuration with roles and aliases; DHCP client and DHCP server
- Default route learned from DHCP; reading the routing table
- Firewall policy design with least privilege, source NAT and logging
- Web filtering with a static URL filter and certificate inspection
- Administrator hardening with personal accounts and trusted hosts
- Verification with forward traffic logs, `diagnose sniffer packet` and `diagnose debug flow`
- Structured troubleshooting: symptom, diagnosis, root cause, fix, verification

---

## 11. Next steps

- **Lab 2:** add a DMZ on port3 and publish the Debian web server to the internet with a Virtual IP (DNAT)
- **Lab 3:** separate department networks (VLANs) with inter-VLAN firewall policies
- **Lab 4:** IPsec site-to-site VPN between two FortiGates
