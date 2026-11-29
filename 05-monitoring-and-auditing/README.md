
# Monitoring and Auditing

## 1. Overview

This folder documents the monitoring and auditing activities performed across my AWS cloud infrastructure using Amazon CloudWatch and AWS CloudTrail.

The exercise involved reviewing resource metrics, checking infrastructure health, examining application and operating system logs, and investigating AWS account activity.

## 2. Tools Used

- **Amazon CloudWatch:** Reviewed resource metrics, instance health, Lambda execution metrics, and application logs.
- **AWS CloudTrail:** Examined Event History to investigate AWS API activity.
- **Amazon EC2:** Inspected instance health, system activity, and operating system logs.
- **AWS Systems Manager (SSM):** Checked Run Command history.
- **Linux command-line tools:** Used SSH and `grep` to examine and filter system and application logs.

## 3. EC2 Monitoring

Reviewed CloudWatch metrics for the deployed EC2 instances, including:

- CPU utilization
- NetworkIn and NetworkOut
- Instance and system status checks
- ![EC2 CloudWatch CPU and Network Metrics](screenshots/EC2%20CloudWatch%20Metrics.png)

During the review, an unusual inbound network activity spike was identified on:

- **Instance ID:** `i-09a129b3d609c6c82`
- **Date:** 27 November 2026
- **Time:** 02:20 UTC
- **Inbound traffic:** Approximately 1.44 MB
- **CPU utilization:** Brief increase from 0.11% to 2.08%
- ![EC2 Network Spike](screenshots/EC2%20network%20spike.png)
No significant outbound traffic spike or EC2 status check failure was observed.

## 4. EC2 Security Investigation

A systematic investigation was conducted to examine the unusual network activity and identify possible sources.

The investigation included:

- Reviewing CloudTrail Event History for relevant EC2 management events.
- Checking AWS Systems Manager Run Command history.
- Using SSH to access the EC2 instance and investigate activity at the operating system level.
- Using `grep` to search and filter relevant log entries.
- Examining Nginx access logs for incoming application requests and load balancer health checks.
- ![Nginx Access Log](screenshots/Nginx%20Access%20Log.png)
- Reviewing authentication logs for login and access activity.
- Examining system logs, cron activity and scheduled tasks.
- ![Linux System Log Investigation](screenshots/Linux%20System%20Log%20Investigation.png)
- Reviewing kernel logs for system-level events.
- Checking `sysstat` collection and firmware update activity around the time of the spike.
- Reviewing Application Load Balancer metrics and target health.
- Checking EC2 status checks and EBS information.

### Investigation Findings

The investigation established the following:

- No matching manual EC2 management action was identified in CloudTrail Event History.
- ![CloudTrail Event History](screenshots/Cloudtrail%20Event%20History.png)
- No relevant SSM Run Command record was found for the instance.
- Nginx logs showed successful Application Load Balancer health-check requests.
- System logs showed scheduled activity around the time of the spike, including cron execution, `sysstat` collection and firmware update activity.
- No significant outbound network spike or instance health failure was observed.

The scheduled background activities were considered possible contributors to the observed network activity.

### Monitoring Limitation

VPC Flow Logs had not been enabled on the VPC during the period of the observed event.

Consequently, historical network-flow records containing source and destination IP addresses, ports, protocols and traffic details were unavailable.

Although CloudWatch metrics, CloudTrail records and operating system logs were examined systematically, the absence of historical VPC Flow Logs limited the ability to identify the exact source of the inbound network traffic.

This highlighted the importance of enabling appropriate network-level monitoring to support future traffic investigations.

## 5. AWS Lambda Monitoring

Reviewed CloudWatch Logs for:

`CloudSecurity-Lambda-Lab`

The execution log recorded a successful invocation on 17 November 2026.
![Lambda Execution Log](screenshots/Lambda%20Execution%20Log.png)

CloudWatch monitoring metrics were examined using a custom date range covering the execution time.

Observed results:

| Metric | Result |
|---|---:|
| Invocations | 1 |
| Duration | 2.32 ms |
| Errors | 0 |
| Success rate | 100% |
| Throttles | 0 |
| Concurrent executions | 1 |

The execution completed successfully without a recorded error or throttling event.
![Lambda CloudWatch Monitoring Metrics](screenshots/Lambda%20Monitoring%20Metrics.png)

## 6. Monitoring and Auditing Findings

The exercise provided practical experience in:

- Monitoring EC2 performance and network metrics.
- Checking instance health through status checks.
- Investigating unusual network activity.
- Correlating CloudWatch metrics with operating system and application logs.
- Searching and filtering Linux logs using command-line tools.
- Reviewing cron jobs and scheduled system activity.
- Examining authentication, system and kernel logs.
- Reviewing AWS API activity through CloudTrail Event History.
- Checking Systems Manager command history.
- Examining Lambda execution logs and monitoring metrics.
- Understanding the role of VPC Flow Logs in network traffic investigations.

## 7. Conclusion

This exercise demonstrated how AWS monitoring and auditing services can be used alongside Linux command-line tools to examine infrastructure activity, investigate unusual behaviour and assess resource health.

The EC2 investigation involved correlating CloudWatch metrics, CloudTrail records, SSM history, Nginx access logs and operating system logs to examine an unusual inbound network spike.

The investigation also highlighted the importance of combining infrastructure monitoring, system-level logging and network traffic visibility when conducting security investigations.

The Lambda review further demonstrated how execution logs and CloudWatch metrics can be used to verify successful function execution.
