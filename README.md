# Multi-Region AWS VPC Peering Architecture

**Project:** Inter-Region VPC Peering Between Mumbai and Osaka  
**Cloud Provider:** Amazon Web Services (AWS)  
**Category:** Cloud Networking / AWS Infrastructure

---

## 1. Project Overview

This project demonstrates the implementation of a multi-region AWS networking architecture using VPC Peering.

Two independent Virtual Private Clouds (VPCs) were created in different AWS regions: Mumbai (`ap-south-1`) and Osaka (`ap-northeast-3`).

Each VPC contains:
- One public subnet
- One private subnet
- Public and private route tables
- Internet Gateway (IGW)
- NAT Gateway
- Bastion Host
- Public and private EC2 instances

An inter-region VPC Peering connection was established to enable private communication between resources in both VPCs using their private IP addresses.

## 2. Architecture Design

### AWS Region 1: Mumbai

- Region: `ap-south-1`
- VPC CIDR: `31.0.0.0/16`
- Public subnet
- Private subnet
- Internet Gateway
- NAT Gateway
- Bastion Host
- Public EC2 instance
- Private EC2 instance

### AWS Region 2: Osaka

- Region: `ap-northeast-3`
- VPC CIDR: `41.0.0.0/16`
- Public subnet
- Private subnet
- Internet Gateway
- NAT Gateway
- Bastion Host
- Public EC2 instance
- Private EC2 instance

### Architecture Diagram

```text
                  AWS CLOUD

       MUMBAI REGION (ap-south-1)
       VPC: 31.0.0.0/16
       --------------------------
       |                        |
       |    Public Subnet       |
       |    Public EC2          |
       |    Bastion Host        |
       |    NAT Gateway         |
       |         |              |
       |    Private Subnet      |
       |    Private EC2         |
       |                        |
       --------------------------
                  |
                  |
          VPC PEERING CONNECTION
                  |
                  |
       --------------------------
       |                        |
       |    Public Subnet       |
       |    Public EC2          |
       |    Bastion Host        |
       |    NAT Gateway         |
       |         |              |
       |    Private Subnet      |
       |    Private EC2         |
       |                        |
       --------------------------

       OSAKA REGION (ap-northeast-3)
       VPC: 41.0.0.0/16
```

## 3. Network Configuration

| Configuration | Mumbai | Osaka |
|---|---|---|
| AWS Region | ap-south-1 | ap-northeast-3 |
| VPC CIDR | 31.0.0.0/16 | 41.0.0.0/16 |
| Public Subnet | Existing | Existing |
| Private Subnet | Existing | Existing |
| Internet Gateway | Configured | Configured |
| NAT Gateway | Configured | Configured |
| Bastion Host | Configured | Configured |
| Public EC2 | Deployed | Deployed |
| Private EC2 | Deployed | Deployed |

## 4. Implementation Steps

### Step 1: Create VPCs

Created two independent VPCs in different AWS regions.

- Mumbai VPC: `31.0.0.0/16`
- Osaka VPC: `41.0.0.0/16`

Both CIDR ranges are non-overlapping, making them suitable for VPC Peering.

### Step 2: Create Subnets

Created two subnets in each VPC:

- Public Subnet
- Private Subnet

The public subnet is used for internet-facing resources, while the private subnet hosts internal resources.

### Step 3: Configure Route Tables

Created separate public and private route tables in each VPC.

**Public Route Table:**
- Local VPC route
- Default route (`0.0.0.0/0`) to Internet Gateway

**Private Route Table:**
- Local VPC route
- Default route (`0.0.0.0/0`) to NAT Gateway

### Step 4: Configure Internet Gateway

Created and attached an Internet Gateway to each VPC.

Configured public route tables to direct internet-bound traffic through the respective Internet Gateway.

### Step 5: Configure NAT Gateway

Created a NAT Gateway in the public subnet of each VPC.

Configured private route tables to use the NAT Gateway for outbound internet connectivity.

### Step 6: Deploy EC2 Instances

Launched two EC2 instances in each region:

- One public EC2 instance
- One private EC2 instance

Configured a Bastion Host to securely access private EC2 instances through SSH.

Validated private instance internet connectivity through the NAT Gateway.

### Step 7: Create Inter-Region VPC Peering

Created one VPC Peering connection from Mumbai to Osaka.

Configuration:

| Parameter | Value |
|---|---|
| Connection Name | mumbai-osaka-peering |
| Requester Region | ap-south-1 |
| Accepter Region | ap-northeast-3 |
| Requester CIDR | 31.0.0.0/16 |
| Accepter CIDR | 41.0.0.0/16 |

Accepted the peering request from the Osaka region.

Verified that the peering connection reached the Active state.

### Step 8: Configure Route Tables for Peering

Added routes to all four route tables.

| Region | Route Table | Destination | Target |
|---|---|---|---|
| Mumbai | Public | 41.0.0.0/16 | VPC Peering |
| Mumbai | Private | 41.0.0.0/16 | VPC Peering |
| Osaka | Public | 31.0.0.0/16 | VPC Peering |
| Osaka | Private | 31.0.0.0/16 | VPC Peering |

These routes enable traffic destined for the opposite VPC to travel through the peering connection.

### Step 9: Configure Security Groups

Configured the EC2 Security Groups to allow the required internal communication.

Example:

**Mumbai EC2 Security Group**
- Allow ICMP IPv4 from `41.0.0.0/16`
- Allow SSH from approved Mumbai/Osaka private network sources as required

**Osaka EC2 Security Group**
- Allow ICMP IPv4 from `31.0.0.0/16`
- Allow SSH from approved Mumbai/Osaka private network sources as required

Security Group rules were configured according to the connectivity requirements.

## 5. Connectivity Testing and Validation

The main objective was to validate private communication between EC2 instances across two AWS regions.

### Test 1: Mumbai Public EC2 to Osaka Private EC2

Executed:

```bash
ping -c 4 <OSAKA-PRIVATE-IP>
```

**Result:** Successful.

Verified that the Mumbai public-subnet EC2 instance could communicate with the Osaka private-subnet EC2 instance using its private IP address.

### Additional Tests to Perform

| Source | Destination | Status |
|---|---|---|
| Mumbai Public EC2 | Osaka Private EC2 | Successful |
| Mumbai Public EC2 | Osaka Public EC2 | Pending |
| Mumbai Private EC2 | Osaka Private EC2 | Pending |
| Mumbai Private EC2 | Osaka Public EC2 | Pending |
| Osaka to Mumbai | Reverse connectivity | Pending |

These additional tests should be completed before declaring full bidirectional connectivity validation.

## 6. Key AWS Networking Concepts Learned

1. VPC architecture and CIDR allocation
2. Public and private subnet configuration
3. Internet Gateway and internet routing
4. NAT Gateway and private subnet outbound connectivity
5. Bastion Host and SSH access
6. Public and private route tables
7. Inter-Region VPC Peering
8. Private IP communication across AWS regions
9. Security Group configuration
10. Network troubleshooting and connectivity validation

## 7. Important Technical Observations

- VPC Peering supports private communication between two VPCs.
- One peering connection supports bidirectional communication.
- Both VPCs must have non-overlapping CIDR ranges.
- Routes must be configured on both sides.
- Security Groups and Network ACLs must permit the required traffic.
- Public subnet resources can also communicate through private IP addresses.
- NAT Gateway handles outbound internet connectivity, not VPC-to-VPC peering traffic.
- VPC Peering does not provide transitive routing.

## 8. Real-World Applications

This architecture can be useful for:

- Multi-region application communication
- Cross-region database connectivity
- Disaster recovery infrastructure
- Distributed application environments
- Centralized internal services
- Multi-region cloud networking

## 9. Future Enhancements

Potential improvements to this infrastructure:

- Implement VPC Flow Logs for network traffic analysis.
- Configure CloudWatch monitoring.
- Implement private DNS resolution using Route 53.
- Automate infrastructure provisioning using Terraform.
- Explore Transit Gateway for connecting multiple VPCs.
- Implement multi-region application deployment.

## 10. Conclusion

Successfully designed and implemented a multi-region AWS networking environment using VPC Peering between Mumbai and Osaka.

Established independent networking infrastructure in both regions with public and private subnets, Internet Gateways, NAT Gateways, Bastion Hosts and EC2 instances.

Created an inter-region VPC Peering connection and configured routing to enable private communication between the two VPC networks.

Successfully validated connectivity from a Mumbai public-subnet EC2 instance to an Osaka private-subnet EC2 instance using private IP addressing.

This project provided practical experience in AWS networking, infrastructure configuration, inter-region connectivity and cloud troubleshooting.

---

**Project Status:** Implemented; additional connectivity validation pending.

**Technologies:** AWS VPC, EC2, Internet Gateway, NAT Gateway, VPC Peering, Route Tables, Security Groups and SSH.
