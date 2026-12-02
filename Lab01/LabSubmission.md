Week 11 Lab 01 — Bright Ntow
ITMS 544 — Cloud Computing Security
Part A: Run the Tests Locally

Q1
I ran ran the tests in Docker, and all 256 unit tests and 13 integration tests passed. I would include these tests in the CI/CD pipeline before merging or deploying any changes. This would help catch changes that could weaken the security of the application before they reach production.
However, passing all the tests does not mean the application is completely secure. The tests may not detect new software vulnerabilities or changes made manually in the AWS environment.

IAM Access Analyzer helps identify issues with IAM policies, while policy-as-code tools help check whether configurations meet security requirements. Secret scanning checks for exposed passwords, tokens, and access keys in the source code. I would use these tools together to improve security. [1]
Part B: IAM Groups and Policies

Q2
The reason for using BoolIfExists instead of Bool is that the aws:MultiFactorAuthPresent condition key may not always be present in a request. For example, requests made using long-term access keys may not include this condition. Using BoolIfExists in the Deny statement ensures that these requests are also denied when MFA is not present.

Q3
Even though the TechTeam policy does not grant IAM access, another policy could grant that access later. Having an explicit Deny prevents this from happening because an explicit Deny takes priority over an Allow. This adds another layer of protection against privilege escalation.

Q4
I would consider SecurityTeam the most valuable group to an attacker because it has access to IAM information and can perform certain policy management activities. An attacker could use this access to learn more about the security environment.

A permissions boundary limits the maximum permissions a user can receive. Restricting the group ARNs in the onboarding policy would also prevent the service from adding users to unauthorized groups. An SCP would enforce additional restrictions across AWS accounts within an organization.

For this lab, I would restrict which groups the onboarding service can assign users to and use permissions boundaries for additional protection. [2]
Part C: Buckets, Secrets and Data Protection

Q5
Without Secrets Manager, the administrator password could have been stored in the source code, configuration files, or Docker images.
Storing it in the source code could expose it when the code is uploaded to GitHub. Configuration files could be accessed by unauthorized users, while Docker images could contain passwords in their image layers.

Using Secrets Manager is a better option because it allows the password to be stored securely and accessed only by authorized identities.

Q6
Block Public Access prevents the S3 bucket from being publicly accessible, but it does not stop an authorized user from making an unencrypted request. The TLS-only bucket policy prevents access through insecure HTTP connections. This helps protect data while it is being transmitted.

I tested this control by sending an HTTP request to the S3 bucket, which returned an AccessDenied error. I then repeated the request using HTTPS, and it was successful. This confirmed that the bucket policy was working as intended.

Q7
Customer-managed KMS keys give an organization more control over its encryption keys compared to the default encryption used in this lab.
I would separate the key administrators from the users of the key. The administrators would manage the key, while authorized application roles would have permission to encrypt or decrypt data as needed.

One disadvantage is the additional cost of maintaining the keys and making KMS requests. There is also a risk of losing access to data if a key is deleted, disabled, or configured incorrectly. [3]

Part D: One IAM Role per Microservice

Q8
The purpose of the three simulations was to determine what the onboarding service was allowed to do.

In the first simulation, the principal was the Nimbus onboarding service role, the action was iam:AttachUserPolicy, and the resource was the Nimbus user Alice. The request context specified AdministratorAccess. The expected result was implicitDeny because the onboarding service was not permitted to attach this policy.

In the second simulation, everything remained the same except that AdministratorAccess was replaced with Nimbus-RequireMFA. The expected result was allowed because the onboarding policy specifically permits the MFA policy.

In the third simulation, the action was iam:CreateLoginProfile, and the resource was a user outside the /nimbus/ path. The same onboarding role was used. The expected result was implicitDeny because the user was outside the resource scope allowed by the policy.

Q9
One weakness I noticed in this lab is that all four containers run on the same EC2 instance, even though each service has its own IAM role. The hop limit of 2 allows the containers to access the instance metadata service. Since the instance role can assume all four service roles, a compromised container could potentially gain access to another service's permissions.

Using a separate EC2 instance for each service would improve isolation but increase costs. ECS task roles would allow each container task to have its own permissions. Kubernetes could also provide isolation through pod-level identity, but it would require more configuration and maintenance.

I would choose ECS task roles because they provide better separation without having to maintain four separate EC2 instances. [4]


Part E: Logging and Alerts

Q10
The two types of alerts configured in this lab were risky IAM activities and successful console sign-ins without MFA.

Creating access keys or modifying IAM policies could be a sign of unauthorized activity. Signing in without MFA also increases the risk of account compromise.

The purpose of sending alerts instead of just storing logs is to help the security team identify and respond to suspicious activities before more damage is done.

Q11
Two activities that the existing rules could miss are creating a login profile for an existing IAM user and using stolen credentials from an unusual location.

I would create an additional EventBridge rule to detect when a login profile is created for an existing IAM user. The event pattern would look like this:

    {
      "source": ["aws.iam"],
      "detail-type": ["AWS API Call via CloudTrail"],
      "detail": {
        "eventSource": ["iam.amazonaws.com"],
        "eventName": ["CreateLoginProfile"]
      }
    }

Too many alerts can make it difficult for the security team to identify which ones need immediate attention. GuardDuty can help by detecting unusual activity that the existing EventBridge rules may miss. [5]


Part F: Launch the Hardened Server

Q12
The reason for not enabling SSH or creating a key pair was to reduce the attack surface of the EC2 instance. Since port 22 was not opened, attackers would not have that remote access point to target.

If there was a problem with the server, I could review CloudWatch Logs or the EC2 system logs. AWS Systems Manager could also be used if it was properly configured.

Q13
The purpose of egress filtering in this lab was to limit outbound traffic from the EC2 instance. If the web container was compromised, the attacker would not be able to communicate through ports that were blocked.

However, the attacker could still use an allowed port such as 443 to communicate with an external system or transfer data. This is why egress filtering alone is not enough to protect the application.

Q14
When I opened the Nimbus application in Safari, the browser displayed a security warning because the application was using a self-signed certificate.

Comparing the certificate fingerprint with a trusted copy helps confirm that the connection is going to the correct server. This protects against man-in-the-middle attacks. Some users may ignore this step because they do not understand the warning or know how to verify the certificate.

In a production environment, I would use a publicly trusted certificate through AWS Certificate Manager and configure it on a load balancer. This would allow the browser to verify the certificate without requiring users to compare fingerprints manually.

HSTS helps prevent browsers from using insecure HTTP connections, while certificate transparency helps identify certificates that may have been issued improperly. [6

Part H: Security Experiments

Q15
The HTTPS and plain HTTP tests were used to check whether the application enforced encryption in transit. The security headers also provided additional protection against insecure browser connections and other web-based attacks.

Checking ports 22 and 8080, reviewing the security group rules, and examining the VPC Flow Logs were ways to determine whether the attack surface was reduced.

The failed login test was used to check protection against password guessing. After five unsuccessful attempts, the application was expected to return HTTP status code 429.

I was able to access the application through HTTPS and retrieve VPC Flow Logs. However, I did not retain the individual results of all six network checks.

Q16
The difference between the two results was the MFA condition in the Nimbus-RequireMFA policy.

The condition key used was aws:MultiFactorAuthPresent.

Without MFA, the explicit Deny prevents the user from performing restricted actions. With MFA, the Deny condition no longer applies, allowing the user to perform actions permitted by the assigned group policy.

I also confirmed on the Nimbus Dashboard that James had successfully enrolled in MFA.

Q17
Mallory was created by the cloud-computing-lab IAM user on November 18, 2026, at 10:45:06 PM CST.

I identified the account that created Mallory by searching CloudTrail for the CreateUser event in the us-east-1 region.

Mallory appeared on the Nimbus Dashboard as an untracked user because the account was created directly in IAM rather than through the Nimbus onboarding application.

This explains why CloudTrail recorded the activity while the S3 application audit trail did not contain a matching entry.

Q18
Using AWS IAM Identity Center with an external identity provider would reduce the need to create individual IAM users, temporary passwords, and long-term access keys.

MFA would still be important, but it could be enforced through the identity provider. The offboarding process would involve removing account assignments, disabling the user's identity, and revoking sessions where possible.

Drift detection would still be necessary to identify differences between approved access and actual permissions.

One risk with this approach is that if the identity provider is compromised, WS accounts and applications could be affected. I would require strong MFA, monitor changes to access assignments, and maintain protected emergency access accounts. [7]

Q19
Token rotation works without restarting the services because AWS Secrets Manager keeps both the current and previous versions of the token.

During the lab, I ran the token rotation script and confirmed that the new version was assigned AWSCURRENT while the old version was assigned AWSPREVIOUS.

I was also able to access the Nimbus Dashboard after the rotation.

If the services accepted only the current token, requests using the old cached token could fail during the transition. Accepting both versions gives the services time to refresh their credentials without interrupting communication.

Q20
During the incident response exercise, I created an access key for James to simulate unauthorized credential creation.

CloudTrail recorded the CreateAccessKey event on December 1, 2026, at 9:10:02 PM CST. The caller was the cloud-computing-lab IAM user.

I offboarded James through Nimbus, which attached the DenyAll policy, deactivated the access key, removed group membership, and deleted the login profile.

I then permanently deleted the access key and confirmed that no access keys remained. A replacement account named james2 was successfully onboarded into TechTeam.

Restricting iam:CreateAccessKey to approved identities and requiring MFA for privileged access would help prevent this incident. The DenyAll policy and key deactivation limited the impact after the key had already been created.

One additional control I would implement is an IAM policy that prevents the creation of long-term access keys unless there is an approved business requirement.

The alert email receipt was not confirmed. I retrieved VPC Flow Logs during the post-incident review.

Q21
The simulated incident can be related to the MITRE ATT&CK Cloud Matrix. The use of compromised credentials relates to Valid Accounts (T1078), while creating an additional AWS access key relates to Additional Cloud Credentials (T1098.001).

The containment process involved disabling the affected account's access, removing its permissions, and deleting the unauthorized credential.

Three controls from NIST SP 800-53 that relate to this lab are:

AC-2: Account Management. The onboarding and offboarding processes support the management of user accounts throughout their lifecycle.

IA-2: Identification and Authentication. The MFA requirement provides additional protection when users access AWS resources.

AU-6: Audit Record Review, Analysis, and Reporting. CloudTrail, CloudWatch, and the investigation script support the review of security-related activities.

One area where the lab could be improved is AU-9, Protection of Audit Information. The logs are stored within the same AWS account, meaning a sufficiently privileged administrator could potentially modify or delete the evidence. [8] [9]


Part I: From 10 to 100 People

Q22
The application can support an increase from 10 to 100 employees without requiring major changes. However, additional improvements would be needed as the organization continues to grow.

| Area | Limitation | Recommended Change |
| --- | --- | --- |
| Permissions | IAM user and group limits | Use IAM Identity Center and group-based access assignments. |
| Registry | Listing thousands of S3 objects during each refresh | Use DynamoDB or introduce pagination and indexing. |
| Dashboard | Increased IAM API requests and throttling | Use credential reports, caching, and more efficient API calls. |
| Service Identity | All four containers share one EC2 instance | Use ECS task roles to separate service permissions. |
| Sign-in | A shared administrator password becomes difficult to manage | Replace the shared password with individual SSO accounts. |
| Logging | Increased log volume and short retention periods | Centralize logs in a dedicated account and integrate them with a SIEM. |

Q23

At an organizational level, I would use Service Control Policies to prevent administrators in member accounts from disabling important security controls.

The following are three examples of preventive SCPs.

CloudTrail protection:

    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Deny",
          "Action": [
            "cloudtrail:StopLogging",
            "cloudtrail:DeleteTrail",
            "cloudtrail:UpdateTrail"
          ],
          "Resource": "*"
        }
      ]
    }

DenyAll policy protection:

    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Deny",
          "Action": [
            "iam:DeletePolicy",
            "iam:CreatePolicyVersion",
            "iam:SetDefaultPolicyVersion",
            "iam:DeletePolicyVersion"
          ],
          "Resource": "arn:aws:iam::*:policy/nimbus/Nimbus-DenyAll"
        },
        {
          "Effect": "Deny",
          "Action": "iam:DetachUserPolicy",
          "Resource": "arn:aws:iam::*:user/nimbus/*",
          "Condition": {
            "ArnLike": {
              "iam:PolicyARN": "arn:aws:iam::*:policy/nimbus/Nimbus-DenyAll"
            }
          }
        }
      ]
    }

S3 Block Public Access protection:

    {
      "Version": "2012-10-17",
      "Statement": [
        {
          "Effect": "Deny",
          "Action": [
            "s3:PutAccountPublicAccessBlock",
            "s3:PutBucketPublicAccessBlock"
          ],
          "Resource": "*"
        }
      ]
    }

The S3 settings would need to be enabled before applying the SCP because it would also prevent authorized users from changing those settings.

SCPs do not grant permissions. They define the maximum permissions available to identities in member accounts. They do not apply to the management account or service-linked roles.

These policies would need to be tested before implementation to ensure they do not interfere with legitimate administrative activities or approved recovery procedures. [10]


Part J: Clean Up

Q24
CloudTrail log file validation helps determine whether log files have been modified or deleted after delivery.

The digest files contain hashes of the delivered log files and are digitally signed. The digest files also form a chain that helps verify the integrity of the logging history.

I would use the following AWS CLI command to validate the logs, replacing the example values with the actual trail ARN and investigation start time:

    aws cloudtrail validate-logs --trail-arn TRAIL_ARN --start-time START_TIME

Although log validation can help detect tampering, it does not prevent someone with administrator permissions from deleting the logs or stopping CloudTrail.

A separate log archive account would reduce this risk by separating application administration from log administration.

S3 Object Lock would help prevent log objects from being deleted or overwritten during their retention period. MFA Delete would provide additional protection against permanent deletion of object versions and changes to the bucket's versioning configuration.

In a production environment, I would preserve security logs according to the organization's retention requirements rather than delete them during application cleanup. [11]


References

[1] AWS. IAM Access Analyzer policy validation.
https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-policy-validation.html

[2] AWS. Permissions boundaries for IAM entities.
https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html

[3] AWS. AWS KMS key policies.
https://docs.aws.amazon.com/kms/latest/developerguide/key-policies.html

[4] AWS. Amazon ECS task IAM role.
https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-iam-roles.html

[5] AWS. Amazon EventBridge event patterns and Amazon GuardDuty.
https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-event-patterns.html
https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html

[6] AWS. AWS Certificate Manager.
https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html

[7] AWS. IAM Identity Center.
https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html

[8] MITRE ATT&CK. Additional Cloud Credentials.
https://attack.mitre.org/techniques/T1098/001/

[9] NIST. Security and Privacy Controls for Information Systems and Organizations. Special Publication 800-53, Revision 5.
https://doi.org/10.6028/NIST.SP.800-53r5

[10] AWS. Service Control Policies.
https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html

[11] AWS. Validating CloudTrail log file integrity.
https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-log-file-validation-intro.html
