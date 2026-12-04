
# Infrastructure Cleanup and Decommissioning Guide

## 1. Overview

This document defines the planned procedure for
safely decommissioning the Amazon S3 Cross-Region
Replication and Object Lock laboratory infrastructure.

The cleanup objectives are:

- Prevent unnecessary AWS charges.
- Preserve technical documentation.
- Preserve approved project evidence.
- Remove unnecessary cloud resources.
- Respect active Object Lock retention.
- Remove unused IAM permissions.
- Verify successful infrastructure removal.

## 2. Cleanup Status

Status: PLANNED

This document describes the intended cleanup procedure.

Infrastructure deletion has not been verified at the
time of writing.

Cleanup must only be performed after project evidence
has been preserved and deletion has been approved.

## 3. Resource Inventory

| Resource | Identifier |
|---|---|
| Primary S3 bucket | primary-web-crn-2026 |
| Secondary S3 bucket | secondary-web-crn-2026 |
| Primary region | us-east-1 |
| Secondary region | us-west-2 |
| Replication role | s3-crr-replication-role |
| Replication role policy | s3-crr-replication-rolePolicy |
| PassRole policy | s3-crr-passrole-policy |
| IAM user | devops-lab-user |
| IAM group | devops-lab-group |
| AWS CLI profile | devops-iam |
| Project tag | Project=del-s12 |

IAM resources must be reviewed for dependencies
before removal.

The IAM user and group may be retained for
future DevOps laboratory projects.

## 4. Cleanup Prerequisites

Before removing any infrastructure:

1. Complete technical documentation.
2. Preserve approved screenshots.
3. Preserve recovered historical files.
4. Preserve sanitized command references.
5. Review repository security.
6. Complete GitHub publication.
7. Verify the authenticated AWS identity.
8. Confirm the target bucket names.
9. Review active Object Lock retention periods.
10. Obtain explicit approval for resource deletion.

Raw authentication logs and sensitive credentials
must not be published.

## 5. Verify the AWS Identity

Execution environment:

Ubuntu WSL terminal inside Visual Studio Code.

Command:

```bash
aws sts get-caller-identity \
  --profile devops-iam \
  --no-cli-pager
```

Purpose:

Confirm the AWS identity associated with
the active CLI credentials.

The AWS account and identity must be verified
before executing destructive operations.

If the session has expired, reauthenticate
using the approved AWS login workflow.

## 6. Inspect Existing S3 Resources

List accessible buckets:

```bash
aws s3 ls --profile devops-iam
```

Inspect primary bucket versions:

```bash
aws s3api list-object-versions \
  --bucket primary-web-crn-2026 \
  --region us-east-1 \
  --profile devops-iam \
  --no-cli-pager
```

Inspect secondary bucket versions:

```bash
aws s3api list-object-versions \
  --bucket secondary-web-crn-2026 \
  --region us-west-2 \
  --profile devops-iam \
  --no-cli-pager
```

These commands are read-only operations.

Review all object versions and delete markers
before proceeding.

## 7. Verify Replication Completion

Inspect the replication configuration:

```bash
aws s3api get-bucket-replication \
  --bucket primary-web-crn-2026 \
  --region us-east-1 \
  --profile devops-iam \
  --no-cli-pager
```

Inspect source object metadata:

```bash
aws s3api head-object \
  --bucket primary-web-crn-2026 \
  --key worm-test.txt \
  --region us-east-1 \
  --profile devops-iam \
  --no-cli-pager
```

Review replication status for all relevant
object versions before cleanup.

A single HeadObject request does not verify
every historical version.

Any pending replication operations should
be investigated before decommissioning.

## 8. Remove the Replication Configuration

WARNING: This operation modifies AWS infrastructure.

Execute only during approved cleanup.

```bash
aws s3api delete-bucket-replication \
  --bucket primary-web-crn-2026 \
  --region us-east-1 \
  --profile devops-iam \
  --no-cli-pager
```

Purpose:

Remove the replication configuration from
the primary bucket.

This prevents future replication under
the removed configuration.

Removing the replication configuration
does not delete existing replicated objects.

Previously initiated replication operations
may require separate consideration.

Verify the configuration removal:

```bash
aws s3api get-bucket-replication \
  --bucket primary-web-crn-2026 \
  --region us-east-1 \
  --profile devops-iam \
  --no-cli-pager
```

Expected result:

ReplicationConfigurationNotFoundError

## 9. Inspect Object Lock Configuration

Inspect the primary bucket:

```bash
aws s3api get-object-lock-configuration \
  --bucket primary-web-crn-2026 \
  --region us-east-1 \
  --profile devops-iam \
  --no-cli-pager
```

Inspect the secondary bucket:

```bash
aws s3api get-object-lock-configuration \
  --bucket secondary-web-crn-2026 \
  --region us-west-2 \
  --profile devops-iam \
  --no-cli-pager
```

The configured default retention period
was one day in Governance mode.

Bucket-level default retention settings
do not establish whether every individual
object version has expired.

Each relevant object version must be
reviewed independently.

## 10. Inspect Individual Object Retention

Example command:

```bash
aws s3api get-object-retention \
  --bucket primary-web-crn-2026 \
  --key worm-test.txt \
  --version-id "REPLACE_WITH_VERIFIED_VERSION_ID" \
  --region us-east-1 \
  --profile devops-iam \
  --no-cli-pager
```

Inspect legal hold status where applicable:

```bash
aws s3api get-object-legal-hold \
  --bucket primary-web-crn-2026 \
  --key worm-test.txt \
  --version-id "REPLACE_WITH_VERIFIED_VERSION_ID" \
  --region us-east-1 \
  --profile devops-iam \
  --no-cli-pager
```

Repeat the appropriate checks for protected
versions in both buckets.

The preferred cleanup approach is to wait
until active retention periods expire.

Governance retention bypass is not part
of the planned cleanup procedure.

Any active legal holds must be investigated
and handled through an authorized process.

## 11. Understand Versioned Bucket Deletion

An S3 bucket with versioning enabled may
contain:

- Current object versions.
- Historical object versions.
- Delete markers.

Deleting an object without specifying its
version ID can create a delete marker.

This does not necessarily permanently
remove the underlying object versions.

All object versions and delete markers
must be removed before deleting the bucket.

## 12. Remove Individual Object Versions

WARNING: PERMANENT DATA DELETION.

The following is a reference command only.

Do not execute until:

- The target object has been verified.
- Its version ID has been verified.
- Required evidence has been preserved.
- Retention has expired.
- No applicable legal hold prevents deletion.
- Resource cleanup has been approved.

Example:

```bash
aws s3api delete-object \
  --bucket primary-web-crn-2026 \
  --key worm-test.txt \
  --version-id "REPLACE_WITH_VERIFIED_VERSION_ID" \
  --region us-east-1 \
  --profile devops-iam \
  --no-cli-pager
```

This operation permanently removes the
specified object version when authorized.

Repeat the approved procedure for the
remaining object versions and delete markers.

Use the correct bucket, region, object key
and version ID for each operation.

Do not use unrestricted bulk deletion
without reviewing the target resources.

## 13. Verify Both Buckets Are Empty

Primary bucket:

```bash
aws s3api list-object-versions \
  --bucket primary-web-crn-2026 \
  --region us-east-1 \
  --profile devops-iam \
  --no-cli-pager
```

Secondary bucket:

```bash
aws s3api list-object-versions \
  --bucket secondary-web-crn-2026 \
  --region us-west-2 \
  --profile devops-iam \
  --no-cli-pager
```

Expected result:

No remaining object versions or delete markers.

An ordinary object listing alone is not
sufficient to verify that a versioned
bucket is completely empty.

## 14. Delete the Primary S3 Bucket

WARNING: DESTRUCTIVE OPERATION.

Execute only after the bucket has been
verified as empty and cleanup approved.

```bash
aws s3api delete-bucket \
  --bucket primary-web-crn-2026 \
  --region us-east-1 \
  --profile devops-iam \
  --no-cli-pager
```

## 15. Delete the Secondary S3 Bucket

WARNING: DESTRUCTIVE OPERATION.

```bash
aws s3api delete-bucket \
  --bucket secondary-web-crn-2026 \
  --region us-west-2 \
  --profile devops-iam \
  --no-cli-pager
```

Both bucket deletion operations must be
independently verified.

Deleting a bucket does not guarantee that
its globally unique name will remain
reserved for future use.

## 16. IAM Resource Cleanup

Execution environment:

AWS Management Console using an
appropriately authorized identity.

Review the following resources:

- s3-crr-replication-role
- s3-crr-replication-rolePolicy
- s3-crr-passrole-policy

Before deleting the replication role:

1. Confirm replication has been removed.
2. Confirm no other resources depend on it.
3. Review its inline and attached policies.
4. Remove unnecessary role policies.
5. Delete the dedicated replication role.
6. Remove the obsolete PassRole permission.

The IAM user and group should not be
automatically deleted if they are required
for future laboratory projects.

Shared AWS managed policies should not
be treated as project-owned resources.

Administrative IAM permissions may be
required for these cleanup operations.

## 17. Verify Resource Removal

List accessible S3 buckets:

```bash
aws s3 ls --profile devops-iam
```

Expected result:

The two project buckets no longer appear.

Independently verify resource removal
through the AWS Management Console.

Review IAM to confirm that approved
project-specific roles and permissions
have been removed.

An AccessDenied response alone does not
prove that a resource has been deleted.

## 18. Local Project Preservation

The local project workspace should
remain available after AWS cleanup.

Project directory:

~/projects/s3-crr-object-lock

Preserve:

- README.md
- Technical documentation
- Sanitized IAM policy examples
- Sanitized replication configuration
- Sample website files
- Recovered test files
- Approved project evidence

Raw terminal logs and authentication
information must remain private.

Cloud infrastructure deletion does not
require deletion of the local project.

## 19. AWS Billing and Cost Review

Review the AWS Billing and Cost
Management Console after cleanup.

Potential project costs include:

- S3 storage.
- Object version storage.
- S3 API requests.
- Cross-region data transfer.
- Replication requests.

Review:

- Current month charges.
- Service-level cost breakdown.
- Applicable credits.
- AWS Budgets configuration.
- Unexpected resource usage.

Billing information may be delayed.

Resource deletion does not erase
previously incurred charges.

No guarantee of zero AWS charges
is made by this cleanup procedure.

## 20. Common Cleanup Errors

| Error | Possible Cause | Recommended Action |
|---|---|---|
| BucketNotEmpty | Remaining versions or delete markers | Inspect all object versions |
| AccessDenied | Insufficient IAM authorization | Review effective permissions |
| Object Lock deletion rejection | Active retention or legal hold | Inspect protection settings |
| Expired session | Temporary credentials expired | Reauthenticate |
| NoSuchBucket | Bucket does not exist | Verify bucket name and account |
| DeleteConflict | IAM resource dependencies remain | Review attached policies and dependencies |

Security controls should not be bypassed
simply to eliminate cleanup errors.

## 21. Cleanup Acceptance Criteria

Cleanup will be considered complete when:

- Required project evidence is preserved.
- GitHub publication has been verified.
- Replication configuration is removed.
- Required retention periods have expired.
- All approved object versions are removed.
- All delete markers are removed.
- Both project buckets are deleted.
- Unused project IAM permissions are removed.
- Shared IAM resources are preserved where needed.
- AWS billing has been reviewed.
- Cleanup results have been documented.

## 22. Cleanup Execution Record

| Activity | Status |
|---|---|
| Project evidence preservation | Pending final review |
| GitHub publication | Pending |
| Replication removal | Pending |
| Retention verification | Pending |
| Object version removal | Pending |
| Primary bucket deletion | Pending |
| Secondary bucket deletion | Pending |
| IAM cleanup | Pending |
| Billing review | Pending |
| Final cleanup verification | Pending |

Update this table only after each
operation has been executed and verified.

## 23. Production Considerations

Production infrastructure decommissioning
may require additional controls, including:

- Formal change management approval.
- Business owner authorization.
- Backup and recovery verification.
- Regulatory retention review.
- Dependency assessment.
- Audit logging.
- Data destruction policies.
- Financial impact assessment.

Permanent data deletion may not be reversible.

The laboratory cleanup procedure should
not be applied directly to production
without appropriate organizational approval.

## 24. Official References

- https://docs.aws.amazon.com/AmazonS3/latest/userguide/empty-bucket.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/delete-bucket.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/DeletingObjectVersions.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_manage_delete.html
- https://aws.amazon.com/s3/pricing/

## 25. Conclusion

This cleanup guide establishes a controlled
approach to decommissioning the AWS S3
Cross-Region Replication laboratory.

The procedure prioritizes evidence preservation,
data protection, dependency management,
authorized resource deletion and cost review.

Actual cleanup results will be documented
after execution and verification.
