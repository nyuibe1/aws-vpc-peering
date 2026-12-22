# AWS VPC Peering — Practical Learning Lab

**Date:** 22 December 2026 | **Region:** Stockholm (eu-north-1) | **Level:** Beginner

## Overview
I completed this hands-on lab to understand how two separate AWS VPCs can communicate privately. I also practiced Linux administration, SSH troubleshooting, web server deployment and resource cleanup.

## Architecture

```mermaid
flowchart LR
  PC[My computer] -->|SSH| IGW[Internet gateway]
  subgraph A["VPC A — 10.0.0.0/16"]
    IGW --> Bastion["Public subnet: Bastion EC2"]
    Bastion -->|SSH| PA["Private EC2 A: 10.0.2.51"]
  end
  subgraph B["VPC B — 10.200.0.0/16"]
    PB["Private EC2 B: 10.200.1.202"]
  end
  PA <-->|VPC peering / ICMP| PB
```

The private instances had no public IPv4 addresses. I used the bastion to access the private instance in VPC A.

## Implementation
1. Configured two VPCs with non-overlapping CIDR ranges, subnets, route tables and security groups.
2. Launched Ubuntu EC2 instances and deployed a sample static website on the public bastion using Apache.
3. Accessed Private-EC2-A through the bastion using SSH ProxyCommand, keeping my private key on my computer.
4. Tested connectivity from Private-EC2-A to Private-EC2-B before peering.
5. Created and accepted the peering connection, Peering-A-B.
6. Added reciprocal routes to the private subnet route tables.
7. Repeated the ping test to verify connectivity.

## Route tables

| Route table | Destination | Target |
| --- | --- | --- |
| Private A | 10.0.0.0/16 | local |
| Private A | 10.200.0.0/16 | Peering-A-B |
| Private B | 10.200.0.0/16 | local |
| Private B | 10.0.0.0/16 | Peering-A-B |

## Connectivity results

Command executed on Private-EC2-A:

```bash
ping -c 4 10.200.1.202
```

| Metric | Before peering | After peering |
| --- | --- | --- |
| Packets sent | 4 | 4 |
| Replies received | 0 | 4 |
| Packet loss | 100% | 0% |
| Average latency | — | 0.250 ms |

This demonstrated successful ICMP request and reply traffic across the two VPCs using private addresses. It did not independently establish B-initiated connectivity or cross-VPC SSH access.

## Challenges and how I addressed them

### 1. SSH connection failure
My public IP address had changed, so the SSH security group rule no longer matched my computer. I updated the rule to my current public IP with a /32 prefix and successfully connected. I learned why restricting SSH to a trusted source matters.

### 2. Website not loading
Apache was not installed because my EC2 user-data script failed with an Exec format error. I inspected the cloud-init logs and discovered that the script was missing its interpreter declaration.

```bash
#!/bin/bash
set -e
apt-get update
apt-get install -y apache2 git
```

I installed Apache and Git manually, cloned the sample website, and copied its HTML, CSS and images into the web root. The website then loaded successfully. The corrected script header is a lesson for future launches, not a claim that the original launch script was rerun.

### 3. Accessing a private instance
I tested TCP port 22 from the bastion using Netcat:

```bash
nc -vz -w 5 10.0.2.51 22
```

I then used SSH ProxyCommand from my computer and verified the private instance's host fingerprint against its EC2 system log before accepting it. This allowed me to log in without copying my private key onto the bastion.

### 4. Reachability Analyzer
I encountered an authorization error when attempting to analyze an SSH network path. I checked CloudTrail but did not establish the exact cause. I continued troubleshooting through EC2 status checks, security groups and direct connectivity tests.

### 5. Resource cleanup
I discovered that a custom route table cannot be deleted while it has subnet associations. I removed the associations rather than deleting individual routes, then deleted the custom route tables. Disassociated subnets fall back to the main route table. The main route table is removed with its VPC.

I also deleted the peering connection and learned that a deleted connection may remain visible temporarily in the console. Full cleanup should include checking for remaining EC2 instances, volumes, public IP allocations, gateways and other billable resources.

## Practical use cases
- Private communication between application and database environments in separate VPCs.
- Connecting separate departmental networks with controlled routing.
- Sharing internal services between environments without exposing those services to the public internet.

VPC peering is non-transitive, requires non-overlapping CIDR ranges, and does not replace security groups or network ACLs.

## What I learned
- The difference between public and private subnets.
- How route tables determine where network traffic goes.
- How security groups affect connectivity independently of routing.
- How to troubleshoot SSH and cloud-init failures systematically.
- How to verify connectivity before and after a network change.
- Why resource dependencies matter during cleanup.

## Evidence
I captured screenshots during the lab. They can be added to this repository after reviewing them for sensitive information. No credentials, private keys or raw system logs are included here.

## Reflection
This was a practical learning exercise, not a production deployment. The troubleshooting was particularly valuable because it helped me understand why the configurations work instead of simply following instructions. My next learning goals include deeper security group and network ACL testing, Reachability Analyzer and automated infrastructure deployment.

**Result:** Main VPC peering learning objective achieved. Full resource cleanup and additional protocol tests are not independently verified.
