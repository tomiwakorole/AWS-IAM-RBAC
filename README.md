# AWS-IAM-RBAC
# Project Overview
This project demonstrates the implementation of IAM (Identity and Access Management) least privilege access control on AWS. Each user was created with only the permissions required for their specific role, simulating a real-world multi-team cloud environment.

# Project Objectives
Create IAM users with role-based access control
Create the policies for each IAM user
Attach the privilege policies to each user
Test permissions using AWS CLI on a local machine
Verify that each user can only access their designated services

## Technologies Used
AWS IAM|
AWS CLI|
AWS Management Console|
eu-north-1 Region

## Users Created
User	              Role	                  Policy Attached	            Access Type
alice-network	 |Network Administrator	  |  NetworkAdminPolicy	      |  Programmatic
stella-dbadmin |Database Administrator	|  DBAdminPolicy  	        |  Programmatic
bo-developer   |Developer	              |  DeveloperPolicy          |  Programmatic
dave-auditor	 |Security Auditor	      | SecurityAuditorPolicy  	  |  Programmatic


## TROUBLESHOOTING

When the project was first started, the goal was simple — give each user console access (username + password) so they could log into the AWS Management Console and work from there. This made sense at the time because:

The AWS Console is visual and easy to use
Each user could log in and see only what their policy allowed
No CLI setup would be needed on any local machine
So initially, alice-network, stella-dbadmin, bo-developer and dave-auditor were all set up with console access only.

The Problem We Hit
Once the users were created with console access, the next step was to test and verify that each user's permissions were correctly applied and that they truly could not access services outside their role.

Testing permissions through the console alone had a major limitation:

The console hides certain errors visually
Some services simply show a blank page or a loading spinner instead of a clear AccessDenied error
It was difficult to confirm with certainty that a permission was truly denied versus just not loading
There was no clean, repeatable way to document the test results
This meant that relying on the console for testing was unreliable and inconclusive.

The Decision to Switch to Access Keys
To properly test and verify each user's permissions, the decision was made to:

Create programmatic access keys for each user
Configure AWS CLI profiles on the local machine for each user
Run CLI commands that would return a clear and definitive response — either a successful result or an explicit AccessDenied error
This approach was far superior for testing because:

The CLI returns exact, unambiguous responses — you either get data back or you get AccessDenied
Results are reproducible — you can run the same command multiple times and get the same result
It is documentable — the exact commands and their outputs can be recorded and shared
It mirrors real-world scenarios — in actual companies, developers and admins interact with AWS programmatically, not just through the console

## Why This Was the Right Call
## Factor	Console Testing	CLI with Access Keys
Error Clarity	❌ Vague — blank pages or spinners	✅ Clear AccessDenied message
Reproducibility	❌ Hard to repeat exactly	✅ Same command, same result every time
Documentation	❌ Screenshots only	✅ Commands and outputs easily recorded
Real World Accuracy	❌ Console masks some restrictions	✅ Mirrors actual programmatic access
Speed of Testing	❌ Slow — navigate menus manually	✅ Fast — one command per test
The Security Trade-off We Accepted
Access keys are long-term credentials, meaning they remain valid until manually deleted or deactivated. This carries risks:

If a key is accidentally committed to GitHub, anyone can use it
If a key is leaked in a screenshot or shared file, it is compromised
Unlike console sessions, access keys do not expire automatically.

To mitigate this, the following best practices were followed:
Access keys were never hardcoded in any script or file
Keys were stored only in the AWS CLI credentials file on the local machine
Each key was tied to a least privilege policy — so even if leaked, the damage would be limited to only that user's restricted permissions
Keys can be deactivated or deleted immediately after testing if no longer needed

## The Final Outcome
Switching to access keys for testing was the correct decision. It allowed:

✅ Clear and definitive confirmation that each user's permissions were correctly applied
✅ Explicit AccessDenied errors proving restrictions were working
✅ A fully documented and repeatable test process
✅ A professional, real-world approach to IAM permission verification
This is exactly how AWS permissions are tested and verified in real production environments by cloud engineers and security teams.


# Permissions Matrix
## alice-network — NetworkAdminPolicy
Service	Action	                                                           Access
EC2	describe-vpcs	                                                       ✅ Allowed
EC2	describe-subnets                                                     ✅ Allowed
EC2	describe-security-groups	                                           ✅ Allowed
EC2	Route Tables, IGW, NAT Gateway, NACLs, Flow Logs	                   ✅ Allowed
EC2	All Describe actions	                                               ✅ Allowed
All actions	Restricted to eu-north-1 only	                               ✅ Region Locked
RDS	All actions	                                                         ❌ Denied
IAM	All actions	                                                         ❌ Denied
S3	All actions                                                        	 ❌ Denied
Lambda	All actions	❌ Denied


## stella-dbadmin — DBAdminPolicy
Service	Action	                                                          Access
RDS	Full access	                                                          ✅ Allowed
DynamoDB	Full access	                                                    ✅ Allowed
Secrets Manager	Get, Describe, List secrets	                              ✅ Allowed
KMS	Decrypt, DescribeKey	                                                ✅ Allowed
EC2	All actions	                                                          ❌ Denied
IAM	All actions	                                                          ❌ Denied
S3	All actions	                                                          ❌ Denied
Lambda	All actions	                                                      ❌ Denied

## bo-developer — DeveloperPolicy
Service	Action	                                                            Access
EC2	Describe, Start, Stop instances                                      	✅ Allowed
Lambda	Full access	                                                      ✅ Allowed
S3	GetObject, PutObject, ListBucket	                                    ✅ Allowed
RDS	Describe actions	                                                    ✅ Allowed
CloudWatch	Full access	                                                  ✅ Allowed
CloudWatch Logs	Full access                                              	✅ Allowed
IAM	All actions	                                                          ❌ Explicitly Denied

## dave-auditor — SecurityAuditorPolicy
Service	Action                                                              	Access
CloudTrail	Describe, Get, List	                                            ✅ Allowed
IAM	Get, List, GenerateCredentialReport	                                    ✅ Allowed
EC2	All Describe actions	                                                  ✅ Allowed
CloudWatch Logs	Describe, FilterLogEvents	                                  ✅ Allowed
AWS Config	Describe, Get                                                  	✅ Allowed
Any write/mutate actions	All services	                                    ❌ Denied (read-only)

 to console access (username + password). Only users requiring CLI/programmatic access were given access keys.



## Technologies Used
AWS IAM
AWS CLI
AWS Management Console
eu-north-1 Region

## Key Learnings
Least Privilege Principle — Always give users only the permissions they need. Nothing more.
Access Keys vs Console Access — Use console access for manual users and access keys only for programmatic/CLI access.
Explicit Deny Overrides Allow — In IAM, an explicit Deny always overrides any Allow, as demonstrated in the DeveloperPolicy where IAM actions are explicitly denied.
Region Locking — Policies can be restricted to specific regions using the aws:RequestedRegion condition, as demonstrated in the NetworkAdminPolicy.
Testing is Critical — Always test both what a user CAN and CANNOT do to confirm policies are correctly applied.
Named Profiles — AWS CLI named profiles allow you to test multiple users from the same local machine without switching credentials manually.
AccessDenied is a Success — When a restricted command returns AccessDen



## Project Outcome
All users were successfully created with the correct least privilege permissions.

Testing confirmed:
✅ alice-network can only access network/VPC resources in eu-north-1
✅ stella-dbadmin can only access RDS, DynamoDB and related secrets
✅ bo-developer can access developer tools but is explicitly denied IAM access
✅ dave-auditor has read-only access across CloudTrail, IAM, EC2 and Config
✅ All users were denied access to services outside their role
✅ AWS CLI profiles were correctly configured for all users
✅ Least privilege access control was successfully implemented

Author
Korole Oluwatomiwa, December 9,2026.
