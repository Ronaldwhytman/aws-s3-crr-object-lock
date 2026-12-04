
# Infrastructure Implementation Guide

## 1. Project Overview

This document describes the implementation of an Amazon S3
Cross-Region Replication and Object Lock architecture for
data protection, historical version preservation, and
cross-region disaster recovery.

## 2. Development Environment

The project was implemented using:

- Windows workstation
- Windows Subsystem for Linux (WSL)
- Ubuntu Linux
- Visual Studio Code
- Bash shell
- AWS CLI
- AWS Management Console

AWS CLI was installed inside Ubuntu and used to communicate
with AWS service APIs.

## 3. AWS Authentication

A dedicated IAM user and IAM group were configured for
the project.

The IAM user was assigned permissions for S3 operations
and temporary CLI authentication.

Multi-factor authentication was configured for console access.

The AWS CLI profile used for this project was:

    devops-iam

Authentication command:

    aws login --remote --profile devops-iam --region us-east-1

Identity verification:

    aws sts get-caller-identity --profile devops-iam

Expired authentication sessions were resolved by
reauthenticating through the browser.

## 4. Primary S3 Bucket

The primary bucket was provisioned in Northern Virginia.

Configuration:

- Region: us-east-1
- Versioning: Enabled
- Object Lock: Enabled
- Retention mode: Governance
- Default retention: 1 day
- Project tag: Project=del-s12

The primary bucket serves as the source of uploaded objects.

## 5. Secondary S3 Bucket

The secondary bucket was provisioned in Oregon.

Configuration:

- Region: us-west-2
- Versioning: Enabled
- Object Lock: Enabled
- Retention mode: Governance
- Default retention: 1 day
- Project tag: Project=del-s12

The secondary bucket serves as the replication destination
and cross-region recovery location.

## 6. IAM Replication Role

A dedicated IAM service role was created:

    s3-crr-replication-role

Amazon S3 was configured as the trusted service.

The replication role was granted permissions to:

- Read source bucket replication configuration.
- List source bucket objects.
- Retrieve source object versions.
- Retrieve object access control information.
- Retrieve object tags.
- Retrieve Object Lock retention information.
- Retrieve legal hold information.
- Replicate objects to the destination bucket.
- Replicate object tags.

The role also included ReplicateDelete permission, although
delete marker replication was disabled in the replication rule.

An IAM PassRole policy was configured for the lab user
to authorize passing the replication role to Amazon S3.

## 7. Local Project Workspace

A dedicated project directory was created inside Ubuntu:

    mkdir -p ~/projects/s3-crr-object-lock
    cd ~/projects/s3-crr-object-lock
    code .

Project directories included:

- docs/
- iam/
- logs/
- screenshots/
- website/
- recovery/

The workspace contains configuration files, website content,
recovery artifacts, technical documentation, and local logs.

## 8. Replication Configuration

A JSON configuration file named replication.json was created.

The replication rule included:

- Rule ID: primary-to-secondary-replication
- Priority: 1
- Status: Enabled
- Scope: Entire source bucket
- Destination region: us-west-2
- Destination storage class: STANDARD
- Delete marker replication: Disabled

The JSON file was validated using:

    python3 -m json.tool replication.json

The configuration was then applied using the AWS CLI.

    aws s3api put-bucket-replication \
      --bucket PRIMARY_BUCKET_NAME \
      --replication-configuration file://replication.json \
      --region us-east-1 \
      --profile devops-iam

The deployed configuration was verified using:

    aws s3api get-bucket-replication \
      --bucket PRIMARY_BUCKET_NAME \
      --region us-east-1 \
      --profile devops-iam

The AWS response confirmed that the replication rule
was enabled.

## 9. Sample Website Content

A sample HTML file was created:

    website/index.html

The file was uploaded to the primary S3 bucket.

    aws s3 cp website/index.html \
      s3://PRIMARY_BUCKET_NAME/index.html \
      --region us-east-1 \
      --profile devops-iam

The object was subsequently observed in both buckets.

Amazon S3 automatically replicated the uploaded object
without requiring a separate manual upload to the
secondary bucket.

The HTML file was stored as an S3 object. Public website
hosting was not part of this implementation.

## 10. Replication Verification

The source and destination object metadata were examined
using the HeadObject API operation.

    aws s3api head-object \
      --bucket PRIMARY_BUCKET_NAME \
      --key index.html \
      --region us-east-1 \
      --profile devops-iam

    aws s3api head-object \
      --bucket SECONDARY_BUCKET_NAME \
      --key index.html \
      --region us-west-2 \
      --profile devops-iam

Replication status, encryption, version identifiers,
and Object Lock metadata were inspected.

The destination object returned a replication status
of REPLICA.

## 11. WORM Protection Testing

A disposable test file was created:

    website/worm-test.txt

The file was uploaded to the primary bucket.

Its object metadata confirmed:

- Object Lock mode: GOVERNANCE
- Active retention expiration timestamp
- Replication status: COMPLETED
- Server-side encryption: AES256

A permanent deletion attempt was performed against
the protected object version.

AWS rejected the request with an AccessDenied error
explicitly identifying Object Lock protection.

The original version remained available after the
deletion attempt.

Governance-mode bypass was not used.

## 12. Object Versioning

The test file was modified and uploaded again using
the same object key.

Amazon S3 created a new object version while preserving
the original version.

Both versions were verified using the ListObjectVersions
API operation.

The original version was recovered without deleting
or replacing the current version.

## 13. Cross-Region Disaster Recovery

The historical object version was identified directly
in the secondary S3 bucket.

The original version was downloaded from Oregon into:

    recovery/disaster-recovery/worm-test-v1.txt

The corresponding version previously recovered from
Northern Virginia was stored in:

    recovery/worm-test-v1.txt

This demonstrated retrieval of historical data directly
from the secondary region.

No actual AWS regional outage was induced.

## 14. Data Integrity Validation

SHA-256 checksums were generated for both recovered files.

    sha256sum recovery/worm-test-v1.txt \
      recovery/disaster-recovery/worm-test-v1.txt

Both checksums matched.

A byte-by-byte comparison was also performed using cmp.

The terminal returned:

    PASS: Files are identical

The recovered copies were therefore confirmed to contain
identical data.

## 15. AWS Management Console Verification

The AWS Management Console was used to independently
inspect the deployed configuration and stored objects.

Verification included:

- Primary bucket objects.
- Secondary bucket objects.
- Historical object versions.
- Replication rule status.
- Replication destination region.
- Bucket versioning and Object Lock configuration.

Both buckets displayed the HTML object and two versions
of the WORM test object.

## 16. Operational Logging

Terminal activity was recorded locally using:

    script -a -f logs/terminal-output.log

The append option preserved existing log content.

The flush option reduced output buffering.

Raw terminal logs and authentication information are
excluded from the public project repository.

## 17. Implementation Outcome

The project successfully demonstrated:

- Automated cross-region object replication.
- Historical object version preservation.
- Governance-mode retention protection.
- Rejection of protected object version deletion.
- Historical data recovery from a secondary AWS region.
- SHA-256 and byte-by-byte data integrity validation.
- AWS CLI and Management Console verification.

## 18. Implementation Limitations

This project is a hands-on infrastructure lab rather
than a production deployment.

Replication is asynchronous.

Automated application failover was not implemented.

Recovery Time Objective (RTO) and Recovery Point
Objective (RPO) were not formally measured.

The one-day retention period was selected for lab testing.

Governance-mode retention can be bypassed by users
with appropriate permissions.

The lab IAM permissions require further least-privilege
hardening before production use.

## 19. Reproduction Notes

Replace PRIMARY_BUCKET_NAME and SECONDARY_BUCKET_NAME
with the appropriate bucket names.

Configure the replication IAM role ARN using the
appropriate AWS account information.

Review AWS pricing before deploying resources.

Never publish credentials, authentication codes,
or unsanitized terminal logs.

## References

- https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html
- https://docs.aws.amazon.com/cli/

# Infrastructure Implementation Guide

## 1. Project Overview

This document describes the implementation of an Amazon S3
Cross-Region Replication and Object Lock architecture for
data protection, historical version preservation, and
cross-region disaster recovery.

## 2. Development Environment

The project was implemented using:

- Windows workstation
- Windows Subsystem for Linux (WSL)
- Ubuntu Linux
- Visual Studio Code
- Bash shell
- AWS CLI
- AWS Management Console

AWS CLI was installed inside Ubuntu and used to communicate
with AWS service APIs.

## 3. AWS Authentication

A dedicated IAM user and IAM group were configured for
the project.

The IAM user was assigned permissions for S3 operations
and temporary CLI authentication.

Multi-factor authentication was configured for console access.

The AWS CLI profile used for this project was:

    devops-iam

Authentication command:

    aws login --remote --profile devops-iam --region us-east-1

Identity verification:

    aws sts get-caller-identity --profile devops-iam

Expired authentication sessions were resolved by
reauthenticating through the browser.

## 4. Primary S3 Bucket

The primary bucket was provisioned in Northern Virginia.

Configuration:

- Region: us-east-1
- Versioning: Enabled
- Object Lock: Enabled
- Retention mode: Governance
- Default retention: 1 day
- Project tag: Project=del-s12

The primary bucket serves as the source of uploaded objects.

## 5. Secondary S3 Bucket

The secondary bucket was provisioned in Oregon.

Configuration:

- Region: us-west-2
- Versioning: Enabled
- Object Lock: Enabled
- Retention mode: Governance
- Default retention: 1 day
- Project tag: Project=del-s12

The secondary bucket serves as the replication destination
and cross-region recovery location.

## 6. IAM Replication Role

A dedicated IAM service role was created:

    s3-crr-replication-role

Amazon S3 was configured as the trusted service.

The replication role was granted permissions to:

- Read source bucket replication configuration.
- List source bucket objects.
- Retrieve source object versions.
- Retrieve object access control information.
- Retrieve object tags.
- Retrieve Object Lock retention information.
- Retrieve legal hold information.
- Replicate objects to the destination bucket.
- Replicate object tags.

The role also included ReplicateDelete permission, although
delete marker replication was disabled in the replication rule.

An IAM PassRole policy was configured for the lab user
to authorize passing the replication role to Amazon S3.

## 7. Local Project Workspace

A dedicated project directory was created inside Ubuntu:

    mkdir -p ~/projects/s3-crr-object-lock
    cd ~/projects/s3-crr-object-lock
    code .

Project directories included:

- docs/
- iam/
- logs/
- screenshots/
- website/
- recovery/

The workspace contains configuration files, website content,
recovery artifacts, technical documentation, and local logs.

## 8. Replication Configuration

A JSON configuration file named replication.json was created.

The replication rule included:

- Rule ID: primary-to-secondary-replication
- Priority: 1
- Status: Enabled
- Scope: Entire source bucket
- Destination region: us-west-2
- Destination storage class: STANDARD
- Delete marker replication: Disabled

The JSON file was validated using:

    python3 -m json.tool replication.json

The configuration was then applied using the AWS CLI.

    aws s3api put-bucket-replication \
      --bucket PRIMARY_BUCKET_NAME \
      --replication-configuration file://replication.json \
      --region us-east-1 \
      --profile devops-iam

The deployed configuration was verified using:

    aws s3api get-bucket-replication \
      --bucket PRIMARY_BUCKET_NAME \
      --region us-east-1 \
      --profile devops-iam

The AWS response confirmed that the replication rule
was enabled.

## 9. Sample Website Content

A sample HTML file was created:

    website/index.html

The file was uploaded to the primary S3 bucket.

    aws s3 cp website/index.html \
      s3://PRIMARY_BUCKET_NAME/index.html \
      --region us-east-1 \
      --profile devops-iam

The object was subsequently observed in both buckets.

Amazon S3 automatically replicated the uploaded object
without requiring a separate manual upload to the
secondary bucket.

The HTML file was stored as an S3 object. Public website
hosting was not part of this implementation.

## 10. Replication Verification

The source and destination object metadata were examined
using the HeadObject API operation.

    aws s3api head-object \
      --bucket PRIMARY_BUCKET_NAME \
      --key index.html \
      --region us-east-1 \
      --profile devops-iam

    aws s3api head-object \
      --bucket SECONDARY_BUCKET_NAME \
      --key index.html \
      --region us-west-2 \
      --profile devops-iam

Replication status, encryption, version identifiers,
and Object Lock metadata were inspected.

The destination object returned a replication status
of REPLICA.

## 11. WORM Protection Testing

A disposable test file was created:

    website/worm-test.txt

The file was uploaded to the primary bucket.

Its object metadata confirmed:

- Object Lock mode: GOVERNANCE
- Active retention expiration timestamp
- Replication status: COMPLETED
- Server-side encryption: AES256

A permanent deletion attempt was performed against
the protected object version.

AWS rejected the request with an AccessDenied error
explicitly identifying Object Lock protection.

The original version remained available after the
deletion attempt.

Governance-mode bypass was not used.

## 12. Object Versioning

The test file was modified and uploaded again using
the same object key.

Amazon S3 created a new object version while preserving
the original version.

Both versions were verified using the ListObjectVersions
API operation.

The original version was recovered without deleting
or replacing the current version.

## 13. Cross-Region Disaster Recovery

The historical object version was identified directly
in the secondary S3 bucket.

The original version was downloaded from Oregon into:

    recovery/disaster-recovery/worm-test-v1.txt

The corresponding version previously recovered from
Northern Virginia was stored in:

    recovery/worm-test-v1.txt

This demonstrated retrieval of historical data directly
from the secondary region.

No actual AWS regional outage was induced.

## 14. Data Integrity Validation

SHA-256 checksums were generated for both recovered files.

    sha256sum recovery/worm-test-v1.txt \
      recovery/disaster-recovery/worm-test-v1.txt

Both checksums matched.

A byte-by-byte comparison was also performed using cmp.

The terminal returned:

    PASS: Files are identical

The recovered copies were therefore confirmed to contain
identical data.

## 15. AWS Management Console Verification

The AWS Management Console was used to independently
inspect the deployed configuration and stored objects.

Verification included:

- Primary bucket objects.
- Secondary bucket objects.
- Historical object versions.
- Replication rule status.
- Replication destination region.
- Bucket versioning and Object Lock configuration.

Both buckets displayed the HTML object and two versions
of the WORM test object.

## 16. Operational Logging

Terminal activity was recorded locally using:

    script -a -f logs/terminal-output.log

The append option preserved existing log content.

The flush option reduced output buffering.

Raw terminal logs and authentication information are
excluded from the public project repository.

## 17. Implementation Outcome

The project successfully demonstrated:

- Automated cross-region object replication.
- Historical object version preservation.
- Governance-mode retention protection.
- Rejection of protected object version deletion.
- Historical data recovery from a secondary AWS region.
- SHA-256 and byte-by-byte data integrity validation.
- AWS CLI and Management Console verification.

## 18. Implementation Limitations

This project is a hands-on infrastructure lab rather
than a production deployment.

Replication is asynchronous.

Automated application failover was not implemented.

Recovery Time Objective (RTO) and Recovery Point
Objective (RPO) were not formally measured.

The one-day retention period was selected for lab testing.

Governance-mode retention can be bypassed by users
with appropriate permissions.

The lab IAM permissions require further least-privilege
hardening before production use.

## 19. Reproduction Notes

Replace PRIMARY_BUCKET_NAME and SECONDARY_BUCKET_NAME
with the appropriate bucket names.

Configure the replication IAM role ARN using the
appropriate AWS account information.

Review AWS pricing before deploying resources.

Never publish credentials, authentication codes,
or unsanitized terminal logs.

## References

- https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html
- https://docs.aws.amazon.com/cli/
