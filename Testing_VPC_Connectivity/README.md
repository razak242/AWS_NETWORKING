Testing VPC Connectivity | AWS Networking Project

📌 Project Overview

This project focuses on testing network connectivity within an Amazon Virtual Private Cloud (VPC) and verifying internet connectivity from an EC2 instance.

The objective was to understand how AWS networking components work together to enable secure communication between resources inside a VPC and external internet services.

🎯 Project Objectives

- Test connectivity between public and private EC2 instances.
- Configure Security Groups and Network ACLs.
- Verify internet connectivity from an EC2 instance.
- Understand Internet Gateways and Route Tables.
- Troubleshoot network connectivity issues.

🛠️ AWS Services and Tools Used

- Amazon VPC
- Amazon EC2
- Security Groups
- Network ACLs (NACLs)
- Internet Gateway
- Route Tables
- EC2 Instance Connect
- Linux commands ("ping", "curl")

🏗️ Network Architecture

Resource| Configuration
VPC| 10.0.0.0/16
Public Subnet| 10.0.0.0/24
Private Subnet| 10.0.1.0/24
Internet Gateway| Attached to VPC
Public EC2| Public Server
Private EC2| Private Server

⚙️ Practical Implementation

1. Connecting to the Public EC2 Instance

- Connected to the public EC2 instance using EC2 Instance Connect.
- Troubleshot SSH connectivity by configuring the required Security Group rule.

2. Testing Public-to-Private Connectivity

- Used "ping" to test communication between public and private EC2 instances.
- Configured inbound and outbound ICMP rules in the private Network ACL.
- Updated the private Security Group to allow ICMP traffic.

3. Testing Internet Connectivity

- Used "curl" to test connectivity to external websites.
- Retrieved website responses and HTML content.
- Observed HTTP redirection responses.
- Verified internet access through the public subnet configuration.

💻 Commands Used

Test connectivity using ping:

ping <private-server-private-ip>

Test internet connectivity:

curl example.com

Test website response:

curl learn.nextwork.org

Retrieve website HTML content:

curl https://learn.nextwork.org/projects/aws-host-a-website-on-s3

📸 Project Screenshots

1. VPC Architecture

![Architecture](Screenshots/Architecture.jpeg)

2. EC2 Instances
![Ec2_Instances](Screenshots/Instances.png)

3. Public-to-Private Connectivity Test

![Ping_Connectivity](Screenshots/ping_command.png)

4. Internet Connectivity Test

![Curl_Connectivity](Screenshots/curl_command.png)

5. Error Message

![Error_Message](Screenshots/Error.png)

📚 Key Learnings

- Understanding Amazon VPC and subnet architecture.
- Configuring public and private subnets.
- Understanding Security Groups and Network ACLs.
- Learning the difference between stateful and stateless security controls.
- Understanding Internet Gateways and Route Tables.
- Testing network connectivity using "ping" and "curl".
- Troubleshooting AWS networking issues.

🚀 Project Outcome

Successfully tested connectivity between public and private EC2 instances and verified internet connectivity from the public EC2 instance.

This project strengthened my practical understanding of AWS networking, VPC architecture, network security, and troubleshooting.
