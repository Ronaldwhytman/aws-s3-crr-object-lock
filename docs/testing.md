
# Infrastructure Testing and Validation

## 1. Testing Overview

This document describes the functional testing and validation
performed on an Amazon S3 Cross-Region Replication and
Object Lock architecture.

The objective was to verify that the infrastructure
successfully supports:

- Automated cross-region object replication
- Data protection
- Object version preservation
- Encryption at rest
- Historical object recovery
- Cross-region disaster recovery
- Data integrity verification
- IAM-based access control

## 2. Testing Environment

| Component | Configuration |
|---|---|
| Cloud provider | Amazon Web Services |
| Primary region | us-east-1 |
| Secondary region | us-west-2 |
| Storage service | Amazon S3 |
| Operating environment | Ubuntu on WSL |
| Command-line interface | AWS CLI |
| Development environment | Visual Studio Code |
| Authentication | Temporary IAM credentials |
| Object Lock mode | Governance |
| Default retention | 1 day |
| Encryption | SSE-S3 (AES-256) |
| Storage class | Standard |

## 3. Test Results Summary

| Test ID | Test Description | Result |
|---|---|---|
| TC-001 | IAM authentication | PASS |
| TC-002 | S3 bucket provisioning | PASS |
| TC-003 | Bucket versioning | PASS |
| TC-004 | Replication configuration | PASS |
| TC-005 | Automatic object replication | PASS |
| TC-006 | Server-side encryption | PASS |
| TC-007 | Object Lock retention | PASS |
| TC-008 | Permanent deletion protection | PASS |
| TC-009 | Historical version preservation | PASS |
| TC-010 | Previous version recovery | PASS |
| TC-011 | Cross-region version preservation | PASS |
| TC-012 | Disaster recovery simulation | PASS |
| TC-013 | SHA-256 integrity verification | PASS |
| TC-014 | Byte-by-byte file comparison | PASS |
| TC-015 | AWS Console verification | PASS |

## 4. IAM Authentication Testing

### Objective

Verify that AWS CLI requests are executed using the
intended IAM identity rather than the root account.

### Command

```bash
aws sts get-caller-identity --profile devops-iam
```

### Expected Result

AWS returns the authenticated IAM identity.

### Actual Result

The intended IAM user identity was successfully returned.

Expired authentication sessions were encountered during
the project and resolved through reauthentication.

### Status

PASS

## 5. S3 Bucket Provisioning Testing

### Objective

Verify that the primary and secondary S3 buckets exist
in their respective AWS regions.

### Expected Result

- Primary bucket located in Northern Virginia.
- Secondary bucket located in Oregon.

### Actual Result

Both buckets were successfully provisioned and accessed
through the AWS CLI and AWS Management Console.

### Status

PASS

## 6. Cross-Region Replication Testing

### Objective

Verify that objects uploaded to the primary bucket
are automatically replicated to the secondary bucket.

### Test Procedure

1. Create an HTML file locally.
2. Upload the file to the primary S3 bucket.
3. List objects in the primary bucket.
4. List objects in the secondary bucket.
5. Retrieve object metadata from both buckets.

### Expected Result

The uploaded object should appear in the secondary
bucket without a separate manual upload.

### Actual Result

The index.html file appeared in both buckets.

Replication metadata was inspected to verify
the replication operation.

The destination object returned the replication
status REPLICA.

### Status

PASS

## 7. Server-Side Encryption Testing

### Objective

Verify that uploaded and replicated objects
are encrypted at rest.

### Test Procedure

Retrieve object metadata using the S3 HeadObject
API operation.

### Expected Result

ServerSideEncryption should report AES256.

### Actual Result

Object metadata confirmed AES256 encryption.

### Status

PASS

## 8. Object Lock Retention Testing

### Objective

Verify that uploaded objects receive the
configured retention protection.

### Expected Result

Object metadata should contain:

- ObjectLockMode: GOVERNANCE
- ObjectLockRetainUntilDate: A retention expiration date

### Actual Result

Object metadata confirmed Governance mode and
the configured retention expiration timestamp.

### Status

PASS

## 9. WORM Protection Testing

WORM stands for Write Once, Read Many.

### Objective

Verify that a protected object version cannot
be permanently deleted during its active retention
period without an authorized governance bypass.

### Test Procedure

1. Create a disposable text file.
2. Upload the file to the primary bucket.
3. Retrieve its object version ID.
4. Confirm the active retention period.
5. Attempt to permanently delete the protected version
   without requesting a governance bypass.
6. Verify that the protected version remains accessible.

### Expected Result

AWS should reject the permanent deletion request.

### Actual Result

AWS returned an AccessDenied error indicating that
the object was protected by Object Lock.

The protected historical version was subsequently
retrieved successfully.

### Status

PASS

## 10. Object Versioning Testing

### Objective

Verify that uploading a modified file does not
destroy its previous version.

### Test Procedure

1. Upload the original worm-test.txt file.
2. Modify the local file.
3. Upload the modified file using the same object key.
4. List the available object versions.

### Expected Result

Both the original and modified versions should exist
with distinct version IDs.

### Actual Result

Two versions of worm-test.txt were preserved.

| Version | Size | Status |
|---|---|---|
| Original version | 46 bytes | Historical |
| Modified version | 45 bytes | Latest |

### Status

PASS

## 11. Historical Object Recovery Testing

### Objective

Recover a previous object version without
overwriting the current version.

### Test Procedure

1. Identify the historical object version ID.
2. Retrieve that specific version using GetObject.
3. Save the recovered file locally.
4. Compare its contents with the modified version.

### Actual Result

The original file was successfully recovered.

Original file content:

This file is protected by AWS S3 Object Lock.

Modified file content:

Version 2: Testing AWS S3 object versioning.

The original and modified versions remained distinct.

### Status

PASS

## 12. Cross-Region Version Preservation

### Objective

Verify that both historical and current object
versions are preserved in the secondary region.

### Actual Result

Both S3 buckets displayed:

- One version of index.html
- The original version of worm-test.txt
- The modified version of worm-test.txt

The AWS Management Console displayed matching
object version IDs across both regions.

### Status

PASS

## 13. Disaster Recovery Simulation

### Scenario

Simulate a situation where data must be recovered
from the secondary AWS region.

### Objective

Retrieve a historical object version directly
from the secondary S3 bucket in Oregon.

### Test Procedure

1. Identify the historical version in the secondary bucket.
2. Download that version directly from the secondary bucket.
3. Save it in the local disaster-recovery directory.
4. Compare it against the version previously recovered
   from the primary bucket.

### Actual Result

The historical object was successfully retrieved
directly from the secondary region.

No actual AWS regional outage was induced.

### Status

PASS

## 14. SHA-256 Data Integrity Verification

### Objective

Verify that the recovered files from both
regions have matching SHA-256 checksums.

### Command

```bash
sha256sum recovery/worm-test-v1.txt \
  recovery/disaster-recovery/worm-test-v1.txt
```

### Expected Result

Both files should produce identical SHA-256 hashes.

### Actual Result

The generated SHA-256 hashes matched.

### Status

PASS

## 15. Byte-by-Byte File Comparison

### Objective

Verify that the recovered files contain
identical bytes.

### Command

```bash
cmp -s recovery/worm-test-v1.txt \
  recovery/disaster-recovery/worm-test-v1.txt \
  && echo "PASS: Files are identical" \
  || echo "FAIL: Comparison unsuccessful"
```

### Actual Result

```text
PASS: Files are identical
```

### Status

PASS

## 16. AWS Management Console Verification

The AWS Management Console was used to independently
inspect the infrastructure configured through the AWS CLI.

Verification included:

- Primary and secondary S3 buckets
- Object version listings
- Replication rule status
- Replication destination region
- Replicated object availability

### Status

PASS

## 17. Testing Metrics

| Metric | Result |
|---|---|
| Documented functional test cases | 15 |
| Passed test cases | 15 |
| Failed test cases | 0 |
| Functional test pass rate | 100% |
| AWS regions involved | 2 |
| Object Lock retention configuration | 1 day |
| Cross-region file comparison | Identical |
| Historical recovery | Successful |

The functional test pass rate is calculated as:

Passed test cases / Total test cases x 100

15 / 15 x 100 = 100%

This pass rate applies only to the documented
laboratory test cases.

## 18. Testing Limitations

- No actual AWS regional outage was induced.
- Recovery Time Objective (RTO) was not measured.
- Recovery Point Objective (RPO) was not measured.
- Automatic application failover was not implemented.
- Replication Time Control was not configured.
- Replication is asynchronous.
- Governance retention can be bypassed by
  appropriately authorized identities.
- Large-scale performance and load testing
  were not performed.
- Production security and compliance certification
  were outside the scope of this project.

## 19. Evidence Management

Testing evidence includes:

- AWS CLI command outputs
- Local terminal logs
- AWS Management Console screenshots
- Recovered object files
- SHA-256 checksum comparison
- Byte-by-byte comparison results

Raw authentication logs, authorization codes,
credentials and unsanitized account information
must not be published to public repositories.

## 20. Conclusion

The documented functional tests demonstrated that
the implemented Amazon S3 architecture supports
automated cross-region replication, historical
object preservation, encryption at rest, retention
protection and cross-region object recovery.

The recovered historical files were verified
using SHA-256 checksums and byte-by-byte comparison.

The project demonstrates practical cloud infrastructure
configuration, security, operational troubleshooting,
data protection and disaster recovery validation.

## 21. Official References

- https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html
- https://docs.aws.amazon.com/cli/latest/reference/s3api/head-object.html
- https://docs.aws.amazon.com/cli/latest/reference/s3api/get-object.html
