# Why is this important?

Finding and identifying an attack as well as reading how it was exactly displayed can give you a larger grasp of how an attack works as an example.

## What were the three commands used for the attack?

• Get Credentials - First command when executed obtained security
credentials known as ****-WAF-Role account (an IAM account) for an
elevated role access AWS Web Application Firewall (WAF)

• List Buckets - Second command, when executed, used the security
credentials *****-WAF-Role account to list files and folders (aka S3 buckets)

• Download Files - Third command, when executed used the *****-WAF-Role
account to download files that were accessible by the credentials

## What misconfiguration of AWS components allowed the attacker to access sensitive data?

The attacker identified a misconfigured WAF that enabled accessing the corresponding AWS EC2 instance/
ECS task *metadata* using Server-side Request Forgery (SSRF) and call the metadata service endpoint using
http://169.254.169.254/iam/security-credentials command
The endpoint must have returned a role (according to the indictment ‘*****-WAF-Role’)

## What are two of the AWS Governance practices that could have prevented such attack?

1. 	 Review all access paths and permissions from human identities or non-human identities (e.g., ec2
	 machine) to data storages (e.g., S3 buckets). Use Cloud Infrastructure Entitlement Management 		
	 (CIEM) solutions to automate the detection of over-privileged identities and over-exposed data.
2. 	 Use CloudTrail, CloudWatch, and/or AWS lambda services to review and automate specific actions
	 taken on S3 resources

## Things I want to know more about

I wonder how the hacker found this out, it reminds me of one of the power hours, where the person was talking about they will have patience waiting for a leak to come in. The attack isn't anything you just randomly find you know?

## Resources:

https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf
