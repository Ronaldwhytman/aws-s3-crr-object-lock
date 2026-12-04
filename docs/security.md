
# Infrastructure Security and Data Protection

## 1. Security Overview

This document describes the security architecture,
identity management, access controls, encryption,
credential management and data protection mechanisms
implemented during the Amazon S3 Cross-Region
Replication and Object Lock project.

The primary security objectives were:

- Protect stored data.
- Prevent unauthorized infrastructure operations.
- Reduce accidental permanent data deletion.
- Preserve historical object versions.
- Maintain geographically separated data copies.
- Protect authentication credentials.
- Establish secure documentation practices.

## 2. AWS Identity and Access Management

AWS Identity and Access Management (IAM) was used
to control access to AWS resources.

The implementation included:

- A dedicated IAM user.
- An IAM group.
- AWS managed IAM policies.
- A dedicated S3 replication service role.
- An inline IAM PassRole policy.
- Temporary AWS CLI authentication.

Routine S3 operations were performed using the
dedicated IAM identity rather than the AWS root
account.

Administrative access was used when configuring
resources that required elevated IAM permissions.

## 3. IAM User Configuration

A dedicated laboratory IAM user was configured
for infrastructure operations.

IAM username:

devops-lab-user

AWS CLI profile:

devops-iam

The IAM identity was verified using:

```bash
aws sts get-caller-identity \
  --profile devops-iam
```

This command confirmed the identity associated
with the active AWS CLI credentials.

## 4. IAM Group and Permission Management

The laboratory IAM user was associated with
a dedicated IAM group.

The group was configured with the following
AWS managed policies:

- AmazonS3FullAccess
- SignInLocalDevelopmentAccess

These policies supported S3 infrastructure
operations and local development authentication.

AmazonS3FullAccess provides broad S3 permissions
and was used for laboratory convenience.

A production implementation should replace
unnecessarily broad permissions with narrowly
scoped policies restricted to the required
resources and operations.

The laboratory configuration should not be
represented as a fully least-privilege design.

## 5. Authentication and Authorization

Authentication establishes the identity of
a user or service.

Authorization determines which operations
that identity is permitted to perform.

During implementation, the laboratory IAM
user encountered an AccessDenied error when
attempting to list IAM roles.

This demonstrated that successful authentication
does not automatically grant permission to
perform every AWS operation.

The required administrative configuration was
performed using an appropriately privileged
identity.

## 6. Multi-Factor Authentication

Multi-factor authentication was configured
as part of the AWS authentication setup.

MFA provides an additional authentication
factor beyond a password.

Security recommendations include:

- Enable MFA for privileged identities.
- Protect authenticator devices.
- Maintain secure recovery options.
- Never share MFA codes.
- Avoid disabling MFA to resolve routine
  authentication problems.

The current MFA configuration should be
reverified before final project closure.

## 7. Temporary Credential Management

AWS CLI authentication was established using
browser-based AWS login.

```bash
aws login --remote \
  --profile devops-iam \
  --region us-east-1
```

The authenticated identity was verified using:

```bash
aws sts get-caller-identity \
  --profile devops-iam
```

An expired authentication session was encountered
during the project.

The session was restored through reauthentication.

Temporary credentials reduce dependence on
long-lived access keys but must still be
protected against unauthorized disclosure.

Authentication codes, session tokens and
credential files must never be published.

Production workloads should use appropriate
IAM roles or workload identities rather than
depending on interactive human authentication.

## 8. S3 Replication Service Role

A dedicated IAM service role was configured
for Amazon S3 replication.

Role name:

s3-crr-replication-role

The role trust relationship allowed the
Amazon S3 service to assume the role.

Trusted service principal:

s3.amazonaws.com

The replication role provided permissions
required to read source object versions and
replicate eligible objects to the destination.

Source bucket permissions included:

- s3:GetReplicationConfiguration
- s3:ListBucket

Source object permissions included:

- s3:GetObjectVersionForReplication
- s3:GetObjectVersionAcl
- s3:GetObjectVersionTagging
- s3:GetObjectRetention
- s3:GetObjectLegalHold

Destination object permissions included:

- s3:ReplicateObject
- s3:ReplicateTags
- s3:ReplicateDelete

These permissions were configured for the
replication architecture.

The presence of ReplicateDelete permission
does not independently enable delete marker
replication.

Delete marker replication was disabled in
the configured replication rule.

## 9. IAM PassRole Authorization

An inline IAM policy was configured to
authorize the laboratory IAM user to pass
the replication role to Amazon S3.

Policy name:

s3-crr-passrole-policy

The iam:PassRole permission allows an
authorized identity to specify an IAM role
that an AWS service will use.

Passing a role does not mean that the
IAM user directly assumes that role.

Production recommendations:

- Restrict PassRole to approved roles.
- Restrict the destination service where
  appropriate.
- Avoid unrestricted PassRole permissions.
- Review effective permissions regularly.

The exact deployed policy should be reviewed
before claiming that every recommended
restriction has been implemented.

## 10. Encryption at Rest

Amazon S3 server-side encryption was verified
through object metadata.

Observed encryption metadata:

ServerSideEncryption: AES256

This indicates server-side encryption using
Amazon S3 managed encryption keys (SSE-S3).

Encryption was verified on source and
replicated objects.

The encryption mechanism protects stored
object data at rest.

Encryption does not replace IAM authorization
or other access control mechanisms.

Customer-managed AWS KMS keys were not
implemented as part of this laboratory project.

## 11. Encryption in Transit

AWS CLI operations normally communicate
with AWS service endpoints using HTTPS.

HTTPS uses TLS to protect data transmitted
between the client and AWS endpoints.

The project used standard AWS CLI service
communication.

A dedicated bucket policy enforcing HTTPS
was not independently verified.

Production recommendations include:

- Require secure transport.
- Avoid disabling TLS certificate verification.
- Review bucket policies for insecure access.
- Monitor access configuration changes.

## 12. S3 Object Lock

S3 Object Lock was enabled on both buckets
to protect object versions against permanent
deletion during their retention periods.

The configured retention settings were:

- Retention mode: Governance
- Default retention period: One day

Object Lock implements a Write Once,
Read Many (WORM) data protection model.

Governance mode prevents protected object
versions from being permanently deleted
unless an appropriately authorized identity
explicitly bypasses governance retention.

Compliance mode provides stronger retention
restrictions and was not implemented in
this project.

The one-day retention period was selected
for laboratory testing.

Production retention periods should be
determined by business, regulatory and
operational requirements.

## 13. WORM Security Validation

A disposable test object was uploaded
to the primary S3 bucket.

Object name:

worm-test.txt

The object metadata was inspected to verify:

- Object version ID.
- Governance retention mode.
- Retention expiration timestamp.

A permanent deletion request was submitted
against the protected object version without
requesting a governance retention bypass.

AWS returned an AccessDenied error explicitly
indicating that the object was protected
by Object Lock.

The protected historical version was
subsequently retrieved successfully.

This demonstrated that the configured
retention protection operated as expected
during the controlled test.

The test did not demonstrate protection
against every privileged administrative
action or every possible attack scenario.

## 14. S3 Versioning

Versioning was enabled on both S3 buckets.

The original test object was modified
and uploaded again using the same object key.

Amazon S3 preserved the historical version
while creating a new current version.

Both versions were verified in the primary
and secondary buckets.

Versioning supports recovery from accidental
modification and certain deletion scenarios.

Versioning alone does not prevent authorized
permanent deletion of object versions.

Object Lock provides an additional
retention-based protection mechanism.

## 15. Cross-Region Data Protection

The architecture maintained object copies
in two AWS regions.

Primary region:

us-east-1

Secondary region:

us-west-2

The replication rule was configured to
replicate eligible objects asynchronously.

Historical object versions were verified
in both regions.

A previous object version was retrieved
directly from the secondary bucket.

The recovered file was compared with
the version recovered from the primary
bucket.

Validation results:

- Historical version retrieval: Successful
- SHA-256 checksum comparison: Matching
- Byte-by-byte comparison: Passed

This demonstrated successful recovery
of the tested historical object version.

Cross-Region Replication is not equivalent
to a complete independent backup strategy.

Both buckets were configured within the
same AWS account.

Cross-account isolation and automatic
application failover were not implemented.

## 16. Public Access Protection

Public access is not required for
S3 Cross-Region Replication.

The presence of an HTML file in a bucket
does not automatically make it a public
website.

Public access settings should be inspected
before final project publication.

Production recommendations include:

- Enable S3 Block Public Access where appropriate.
- Avoid unnecessary public bucket policies.
- Restrict access to authorized identities.
- Use controlled application access mechanisms.
- Review public access findings.

No claim of independently verified public
access settings is made in this document.

## 17. Local Development Security

The project was implemented using:

- Windows workstation
- Windows Subsystem for Linux
- Ubuntu Linux
- Visual Studio Code
- AWS CLI
- Bash shell

Terminal recording was used to preserve
implementation and troubleshooting evidence.

Raw terminal recordings may contain
sensitive authentication information.

The following must not be published:

- Authentication codes.
- Session tokens.
- AWS credential files.
- Passwords.
- Private keys.
- Unsanitized terminal logs.
- Sensitive screenshots.

Local evidence must be reviewed and
sanitized before public distribution.

## 18. Git and GitHub Security

A .gitignore file was created to exclude
sensitive local files and directories.

Configured exclusions included:

```gitignore
logs/
.env
.env.*
*.pem
*.key
.aws/
credentials
screenshots/
*.tmp
```

The .gitignore file helps prevent
untracked matching files from being
added to a Git repository.

It does not automatically remove files
that are already tracked by Git.

Before publication:

1. Review all project files.
2. Remove authentication information.
3. Sanitize AWS account identifiers.
4. Review IAM policy examples.
5. Inspect staged Git changes.
6. Verify that raw logs are excluded.
7. Publish only approved project content.

AWS account identifiers are not passwords,
but they will be sanitized for this
public portfolio.

## 19. Security Monitoring Recommendations

The following services and capabilities
are recommended for production environments:

- AWS CloudTrail
- Amazon CloudWatch
- IAM Access Analyzer
- AWS Config
- Amazon GuardDuty
- Amazon Macie
- AWS Security Hub

These services can support auditing,
monitoring, configuration assessment,
threat detection and sensitive data discovery.

Their dedicated deployment and configuration
were outside the scope of this laboratory.

They are recommendations rather than
completed project deliverables.

## 20. Security Validation Summary

| Security Control | Status |
|---|---|
| Dedicated IAM user | Implemented |
| IAM group | Implemented |
| Temporary CLI authentication | Verified |
| MFA configuration | Configured; final review required |
| S3 replication service role | Implemented |
| IAM PassRole policy | Implemented |
| SSE-S3 encryption | Verified |
| S3 Versioning | Verified |
| Governance retention | Verified during testing |
| WORM deletion protection | Tested successfully |
| Cross-region object recovery | Tested successfully |
| SHA-256 integrity validation | Passed |
| Byte-by-byte comparison | Passed |
| Git ignore configuration | Implemented |
| Public access review | Pending |
| Production least-privilege hardening | Recommended |
| Cross-account isolation | Not implemented |
| Dedicated security monitoring | Not implemented |
| Repository security review | Pending |

## 21. Security Limitations

This project was implemented as a practical
AWS infrastructure laboratory.

The following limitations apply:

- Broad S3 permissions were used for
  laboratory operations.
- Governance retention can be bypassed
  by appropriately authorized identities.
- The retention period was limited to one day.
- Replication was asynchronous.
- Both buckets were within the same AWS account.
- Customer-managed KMS encryption was not used.
- Dedicated security monitoring was not deployed.
- Automatic application failover was not implemented.
- Formal compliance certification was not performed.
- A complete production security audit was
  outside the project scope.

## 22. Conclusion

The project demonstrated practical
implementation of AWS identity management,
service authorization, encryption, object
versioning, retention protection and
cross-region data recovery.

Controlled validation confirmed that a
protected object version could not be
permanently deleted through the tested
request during its active retention period.

Historical data was successfully recovered
from the secondary AWS region and verified
using SHA-256 checksums and byte-by-byte
file comparison.

The implementation provides a foundation
for understanding secure cloud storage
and disaster recovery architectures.

## 23. Official References

- https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_use_passrole.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingServerSideEncryption.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/access-control-block-public-access.html
- https://git-scm.com/docs/gitignore
