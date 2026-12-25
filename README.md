# AWS Network Architecture Using Custom VPC

## Project Overview

Designed and implemented a secure AWS network architecture for a web application using a custom VPC, two Availability Zones, public and private subnets, Internet Gateway, NAT Gateway, route tables and Security Groups.

## Architecture Diagram

![AWS Network Architecture](screenshots/architecture.png)

## Network Configuration

| Component | Configuration |
|---|---|
| Region | US East (N. Virginia) |
| VPC Name | MYvpc |
| VPC CIDR | 10.0.0.0/16 |
| Private Subnet | us-east-1a |
| Public Subnet | us-east-1b |
| Internet Gateway | Internet-Gateway |
| NAT Gateway | Nat-Gateway |
| Public Route Table | PUBLIC_RT |
| Private Route Table | PRIVATE_RT |

## Networking Components and Implementation

### 1. Virtual Private Cloud (VPC)

Created a custom VPC named `MYvpc` in the `us-east-1` region with the IPv4 CIDR block `10.0.0.0/16`.

**Configuration and Connectivity:**
- Created public and private subnets within the VPC.
- Attached an Internet Gateway to establish internet connectivity.
- Configured separate route tables and Security Groups to manage network traffic and access.

**Use Case:** Provides an isolated virtual network for securely deploying web servers, application servers and databases within AWS.

### 2. Availability Zones and Subnets

Created two subnets across different Availability Zones to establish network segmentation.

#### Public Subnet — us-east-1b

- Created within `MYvpc`.
- Associated with `PUBLIC_RT`.
- Configured the default route (`0.0.0.0/0`) to the Internet Gateway.
- Hosted the public NAT Gateway.

**Use Case:** Suitable for hosting internet-facing web servers, bastion hosts and other publicly accessible resources.

#### Private Subnet — us-east-1a

- Created within the same VPC.
- Associated with `PRIVATE_RT`.
- Configured the default route (`0.0.0.0/0`) to the NAT Gateway.
- Restricted direct internet access.

**Use Case:** Suitable for hosting backend application servers and other resources that should not be directly accessible from the internet.

### 3. Internet Gateway (IGW)

Created an Internet Gateway named `Internet-Gateway` and attached it to `MYvpc`.

**Configuration and Connectivity:**
- Attached the Internet Gateway to the custom VPC.
- Added a default route (`0.0.0.0/0`) in `PUBLIC_RT` pointing to the Internet Gateway.
- Associated `PUBLIC_RT` with the public subnet.

**Traffic Flow:**

```text
Internet ↔ Internet Gateway ↔ Public Subnet Resources
```

**Use Case:** Enables inbound and outbound internet communication for resources with public IP addresses, subject to security rules.

### 4. NAT Gateway

Created a public NAT Gateway named `Nat-Gateway` inside the public subnet in `us-east-1b`.

**Configuration and Connectivity:**
- Selected the public subnet for NAT Gateway placement.
- Associated an Elastic IP address with the NAT Gateway.
- Added a default route (`0.0.0.0/0`) in `PRIVATE_RT` pointing to the NAT Gateway.
- Associated `PRIVATE_RT` with the private subnet.
- Used the public subnet's Internet Gateway route to establish outbound internet connectivity.

**Traffic Flow:**

```text
Private Subnet Resources
          ↓
      PRIVATE_RT
          ↓
      NAT Gateway
     (Public Subnet)
          ↓
       PUBLIC_RT
          ↓
    Internet Gateway
          ↓
        Internet
```

**Use Case:** Allows private application servers to download software packages, install security updates and access external APIs without exposing them to unsolicited inbound internet connections.

### 5. Route Tables

Created two separate route tables to control public and private subnet traffic.

#### Public Route Table (PUBLIC_RT)

Associated with the public subnet in `us-east-1b`.

| Destination | Target |
|---|---|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | Internet Gateway |

#### Private Route Table (PRIVATE_RT)

Associated with the private subnet in `us-east-1a`.

| Destination | Target |
|---|---|
| 10.0.0.0/16 | Local |
| 0.0.0.0/0 | NAT Gateway |

The local route enables internal communication within the VPC, while the default route provides internet connectivity through the respective gateway.


### 6. Security Groups

Designed resource-level security rules using two Security Groups.

**PUBLIC-SG**

- HTTP: Port 80
- HTTPS: Port 443
- SSH: Port 22, restricted to My IP if required.

Security Groups act as stateful virtual firewalls for associated AWS resources.

## Network Traffic Flow

**Public internet access:**

```text
Internet ↔ Internet Gateway ↔ Public Subnet Resources
```

**Private outbound internet access:**

```text
Private Subnet Resources
          ↓
     PRIVATE_RT
          ↓
     NAT Gateway
          ↓
      PUBLIC_RT
          ↓
   Internet Gateway
          ↓
       Internet
```

**Internal application communication:**

```text
Public Resources → Private Resources
         Via local VPC routing
         Subject to Security Group rules
```

## Project Screenshots

### VPC Resource Map

![VPC Resource Map](screenshots/vpc-resource-map.png)


## Key Features

- Custom isolated virtual network
- Network segmentation across two Availability Zones
- Public and private network separation
- Secure outbound internet connectivity
- Resource-level traffic control
- Infrastructure ready for web application deployment

## Learning Outcomes

- VPC design and CIDR addressing
- Subnet configuration
- Internet and NAT Gateway integration
- Route table management
- Network traffic flow
- Security Group configuration

## Conclusion

Designed a foundational AWS network architecture suitable for web application deployment. This project focuses on networking infrastructure rather than application deployment. The single NAT Gateway and two-subnet design are suitable for practice but do not provide full application-level high availability.
