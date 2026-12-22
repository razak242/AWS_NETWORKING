AWS VPC Monitoring with Flow Logs

Project Overview

This project demonstrates how to monitor, capture, and analyze network traffic within Amazon Virtual Private Cloud (VPC) using VPC Flow Logs and Amazon CloudWatch.

I created two isolated VPCs, deployed EC2 instances, established VPC Peering for private communication, and configured VPC Flow Logs to capture network traffic. I then used Amazon CloudWatch Logs Insights to analyze network activity and investigate traffic patterns.

Objectives

- Create and configure two isolated Amazon VPCs.
- Launch EC2 instances in separate VPCs.
- Establish private communication using VPC Peering.
- Configure route tables for communication between VPCs.
- Enable VPC Flow Logs to capture network traffic.
- Configure IAM roles and policies for CloudWatch log delivery.
- Analyze network traffic using CloudWatch Logs Insights.

AWS Services Used

AWS Service| Purpose
Amazon VPC| Create isolated virtual networks
Amazon EC2| Host virtual machines
VPC Peering| Enable private communication between VPCs
Internet Gateway| Provide internet connectivity
Route Tables| Control network traffic routing
Security Groups| Control inbound and outbound traffic
VPC Flow Logs| Capture network traffic metadata
AWS IAM| Manage permissions for Flow Logs
Amazon CloudWatch| Store and analyze flow log data

Architecture

The project consists of two VPCs connected through a VPC Peering connection.

- VPC 1: "10.1.0.0/16"
- VPC 2: "10.2.0.0/16"
- One EC2 instance deployed in each VPC.
- VPC Peering configured for private communication.
- VPC Flow Logs configured to send traffic records to Amazon CloudWatch.

Implementation Steps

1. Create VPCs

- Created two separate VPCs with non-overlapping CIDR blocks.
- Configured public subnets and networking settings.

2. Launch EC2 Instances

- Launched Amazon Linux 2023 EC2 instances in both VPCs.
- Configured security groups to allow ICMP traffic for connectivity testing.

3. Configure VPC Peering

- Created and accepted a VPC Peering connection.
- Updated both VPC route tables to enable private communication.
- Verified connectivity using private IP addresses and ping.

4. Configure VPC Flow Logs

- Created a CloudWatch log group named "NextWorkVPCFlowLogsGroup".
- Created an IAM policy and role for Flow Logs.
- Configured VPC Flow Logs to capture all traffic with a 1-minute aggregation interval.
- Sent flow log records to Amazon CloudWatch.

5. Analyze Network Traffic

- Opened CloudWatch Logs Insights.
- Selected the VPC Flow Logs log group.
- Executed a custom query to retrieve recent log events.
- Reviewed timestamps and network traffic information.

CloudWatch Logs Insights Query

SOURCE "RazakVPCFlowLogsGroup" START=-3600s END=0s
| fields @timestamp, @message
| sort @timestamp desc
| limit 7

Query Explanation:

- Retrieves log events from the specified log group for the last hour.
- Displays timestamps and log messages.
- Sorts events in descending timestamp order.
- Returns only the latest seven events.

Screenshots

The following screenshots demonstrate the AWS resources configured and tested during this project.

1. Architecture Diagram

![Architecture](screenshots/architecture.png)

2. EC2 Connectivity Test

![EC2_Connectivity_Test](screenshots/ping.png)

3. VPC Flow Log

![VPC_Flow_Log](screenshots/log.png)

4. cloudWatch Logs Insights

![cloudWatch_Logs_Insights](screenshots/queryInsights.png)


Key Learnings

Through this project, I gained practical experience in:

- Understanding VPC networking and subnet configuration.
- Establishing private communication between separate VPCs.
- Troubleshooting network connectivity using route tables.
- Understanding IAM roles, policies, and service permissions.
- Monitoring network traffic using VPC Flow Logs.
- Analyzing log data using CloudWatch Logs Insights queries.

Conclusion

This project strengthened my understanding of AWS networking, monitoring, and troubleshooting. It provided hands-on experience with connecting isolated VPCs and analyzing network traffic using Amazon CloudWatch.

