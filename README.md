# AWS IAM Role-Based Access Control (RBAC)

## Project Overview
This project demonstrates how to implement **least-privilege access control using AWS Identity and Access Management (IAM)**.

Four IAM users were created, each with a custom policy that grants permissions based on their assigned responsibility. Access was tested using AWS CLI on a local Windows machine.

## Project Objectives
- Create IAM users for different job functions.
- Design and attach custom IAM policies.
- Apply the principle of least privilege.
- Configure AWS CLI profiles for each user.
- Test permitted and restricted actions.

## Technologies Used

| Technology | Purpose |

| AWS IAM | Identity and access management |
| AWS CLI | Access and permission testing |
| AWS Management Console | IAM resource configuration |
| Windows Terminal | Running CLI commands |
| AWS Region | `eu-north-1` |

## IAM Users and Access Policies

| IAM User | Assigned Role | Policy |

| `alice-network` | Network Administrator | `NetworkAdminPolicy` |
| `stella-dbadmin` | Database Administrator | `DBAdminPolicy` |
| `bo-developer` | Developer | `DeveloperPolicy` |
| `dave-auditor` | Security Auditor | `SecurityAuditorPolicy` |

## Permissions Overview

| User | Permissions Granted | Restrictions |

| Alice – Network Admin | EC2 network resources, VPCs, subnets, route tables, security groups, NAT and Internet Gateways, NACLs | Restricted to applicable requests in `eu-north-1`; no access granted to RDS, IAM, S3 or Lambda |
| Stella – Database Admin | RDS, DynamoDB, selected Secrets Manager and KMS actions | No access granted to EC2, IAM, S3 or Lambda |
| Bob – Developer | EC2 Describe, Start and Stop; Lambda; selected S3 actions; RDS Describe; CloudWatch and CloudWatch Logs | IAM actions explicitly denied |
| Dave – Security Auditor | Read-only CloudTrail, IAM, EC2, CloudWatch Logs and AWS Config actions | Write and modification actions denied |

## Implementation Process

1. Created four IAM users with individual responsibilities.
2. Designed custom JSON policies for each user.
3. Attached the appropriate policies to each user.
4. Initially attempted console access, but it was restricted in the account environment.
5. Switched to programmatic access by generating individual access keys.
6. Configured separate AWS CLI profiles on my local Windows machine.
7. Tested each user's permissions using AWS CLI commands.

## AWS CLI Testing

Used named profiles to verify each user's identity:

```bash
aws sts get-caller-identity --profile alice-network

aws sts get-caller-identity --profile stella-dbadmin

aws sts get-caller-identity --profile bo-developer

aws sts get-caller-identity --profile dave-auditor
```

I also tested service-specific actions to confirm that users could perform permitted operations and were restricted from unauthorized ones.

## Key Concepts Learned

| Concept | What I Learned |
|---|---|
| Least Privilege | Granting users only the permissions required for their responsibilities |
| IAM Policies | Defining what users can and cannot do |
| Explicit Deny | Deny overrides an Allow permission |
| Region Restrictions | Limiting applicable requests to a specified AWS region |
| IAM Access Keys | Enabling programmatic access through AWS CLI |
| Named Profiles | Managing and testing multiple IAM identities locally |

## Challenges and Solutions

| Challenge | Solution |

| Console access was restricted | Switched to programmatic access using individual access keys |
| Managing multiple users | Configured separate AWS CLI named profiles |
| Verifying permissions | Tested allowed and restricted actions for each user |
| Preventing excessive permissions | Applied least-privilege policies and explicit Deny statements where required |

## Project Outcome

Successfully implemented and tested an IAM access-control structure for four users with different responsibilities.

The project demonstrated how AWS IAM policies can enforce access boundaries, reduce unnecessary permissions and improve security in a multi-user cloud environment.

## Skills Demonstrated
- AWS Identity and Access Management (IAM)
- IAM Policy Design (JSON)
- Role-Based Access Control concepts
- AWS CLI
- Least-Privilege Security
- Access Control Testing
- Cloud Security Fundamentals

## Author
**Korole Oluwatomiwa**

*Cloud Engineering Project | December 2026*
