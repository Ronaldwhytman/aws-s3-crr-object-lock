
# Infrastructure Troubleshooting and Incident Resolution

## 1. Overview

This document records technical incidents, configuration
challenges, diagnostic procedures, resolutions and
lessons learned during the implementation of an
Amazon S3 Cross-Region Replication and Object Lock
architecture.

The objective is to demonstrate practical infrastructure
troubleshooting, operational problem-solving, security
awareness and incident documentation.

## 2. Troubleshooting Methodology

The following troubleshooting methodology was applied:

1. Identify the problem.
2. Examine error messages and system behavior.
3. Investigate relevant configurations.
4. Identify the underlying cause where possible.
5. Implement an appropriate solution.
6. Verify the outcome.
7. Document the incident.
8. Identify preventive measures.

## 3. Incident Summary

| Incident | Description | Status |
|---|---|---|
| INC-001 | MFA authentication difficulties | Access restored |
| INC-002 | IAM ListRoles access denied | Diagnosed |
| INC-003 | Replication service authorization | Configured |
| INC-004 | Terminal log buffering | Resolved |
| INC-005 | Expired AWS CLI authentication | Resolved |
| INC-006 | Protected object deletion rejected | Expected behavior |
| INC-007 | Markdown preview shortcut failure | Workaround verified |

## 4. INC-001: AWS MFA Authentication Difficulties

### Problem

Authentication difficulties were encountered while
attempting to access AWS using an IAM identity
with multi-factor authentication.

### Observed Behavior

The authentication process did not initially
complete successfully.

### Investigation

The investigation involved reviewing:

- IAM user authentication settings
- MFA configuration
- Authenticator-generated codes
- AWS browser authentication
- AWS CLI profile configuration

### Root Cause

The precise cause of the initial MFA authentication
failure was not conclusively established.

### Resolution

AWS access was subsequently established using
the intended IAM identity and AWS CLI profile.

### Verification

The authenticated identity was verified using:

```bash
aws sts get-caller-identity --profile devops-iam
```

### Preventive Measures

- Maintain accurate device time.
- Verify the correct authenticator entry.
- Keep authentication recovery options available.
- Avoid exposing MFA codes or authentication secrets.
- Follow organizational authentication policies.

### Lessons Learned

Authentication should be verified before performing
cloud infrastructure operations.

## 5. INC-002: IAM ListRoles Access Denied

### Problem

The IAM user could not list IAM roles.

### Diagnostic Command

```bash
aws iam list-roles --profile devops-iam
```

### Observed Error

AccessDenied for the iam:ListRoles operation.

### Root Cause

The IAM identity did not have effective authorization
to perform the requested IAM operation.

The assigned S3 permissions did not automatically
grant administrative access to IAM resources.

### Resolution

The permission restriction was identified.

An appropriately privileged administrative identity
was used to configure the required replication role.

Unrestricted administrative permissions were not
granted to the laboratory IAM user as a workaround.

### Verification

The replication role was successfully created
and subsequently used by Amazon S3.

### Lessons Learned

Authentication and authorization are different.

Authentication establishes who is making a request.

Authorization determines what that identity
is permitted to do.

AccessDenied does not necessarily indicate
that AWS authentication has failed.

## 6. INC-003: S3 Replication Service Authorization

### Problem

Amazon S3 required authorization to replicate
objects between the primary and secondary buckets.

This was an implementation prerequisite rather
than a confirmed replication failure.

### Investigation

The following requirements were reviewed:

- S3 service trust relationship
- Source bucket permissions
- Destination bucket permissions
- Object version access
- Object Lock retention permissions
- IAM PassRole authorization

### Resolution

A dedicated IAM replication role was created.

The role was configured to allow Amazon S3
to assume it and perform replication operations.

The IAM user was also configured with authorization
to pass the replication role to Amazon S3.

### Verification

The replication configuration was applied
using the AWS CLI.

```bash
aws s3api get-bucket-replication \
  --bucket primary-web-crn-2026 \
  --region us-east-1 \
  --profile devops-iam \
  --no-cli-pager
```

The replication rule was confirmed as enabled.

Subsequent object uploads were successfully
replicated to the secondary bucket.

### Lessons Learned

AWS services require appropriate IAM authorization
when interacting with other AWS resources.

A service role provides permissions that an AWS
service can use to perform authorized operations.

## 7. INC-004: Terminal Logging Buffering

### Problem

The terminal output log initially appeared empty
while a recording session was active.

### Investigation

The log directory and file sizes were inspected.

```bash
ls -lh logs/
```

The recording behavior was consistent with
buffered terminal output.

### Resolution

The existing recording session was stopped.

Terminal recording was restarted using:

```bash
script -a -f logs/terminal-output.log
```

### Command Explanation

- script: Records a terminal session.
- -a: Appends output to the existing log.
- -f: Flushes output after each write.
- logs/terminal-output.log: Local destination file.

### Verification

Subsequent terminal activity appeared inside
the terminal output log.

### Preventive Measures

- Enable immediate flushing when recording.
- Verify that log files are being populated.
- Stop recording before authentication activities.
- Exclude raw terminal logs from public repositories.
- Sanitize evidence before publication.

### Lessons Learned

An empty log file does not necessarily indicate
that a logging process has failed.

Output buffering can delay when recorded
information becomes visible.

## 8. INC-005: Expired AWS CLI Authentication

### Problem

AWS CLI commands stopped executing successfully
after the temporary authentication session expired.

### Observed Error

```text
Your session has expired. Please reauthenticate
using 'aws login'.
```

### Diagnostic Command

```bash
aws sts get-caller-identity --profile devops-iam
```

### Root Cause

The temporary AWS authentication session
was no longer valid.

### Resolution

Terminal recording was stopped before
performing authentication.

The AWS CLI profile was reauthenticated using:

```bash
aws login --remote \
  --profile devops-iam \
  --region us-east-1
```

Browser-based authentication was completed.

### Verification

```bash
aws sts get-caller-identity --profile devops-iam
```

The intended IAM identity was successfully returned.

Terminal recording was subsequently resumed.

```bash
script -a -f logs/terminal-output.log
```

Previously interrupted AWS operations were resumed.

### Preventive Measures

- Verify authentication before deployment activities.
- Understand temporary credential expiration.
- Use appropriate workload identities for automation.
- Avoid embedding permanent credentials in scripts.
- Never publish authentication codes or tokens.

### Lessons Learned

Temporary credentials have a limited lifetime.

An expired authentication session does not mean
that the deployed infrastructure has stopped working.

Amazon S3 replication operates independently of
the local AWS CLI authentication session.

## 9. INC-006: Protected Object Deletion Rejected

### Scenario

A permanent deletion request was deliberately
submitted against a protected object version.

This was a controlled security validation exercise.

### Diagnostic Procedure

The object's metadata was inspected to confirm:

- Object version ID
- Object Lock mode
- Retention expiration date

A version-specific deletion request was submitted
without requesting a governance retention bypass.

### Observed Error

```text
AccessDenied: Access Denied because object
protected by object lock.
```

### Root Cause

The object version was protected by an active
S3 Object Lock retention configuration.

### Resolution

No corrective action was required.

AWS was operating according to the configured
data protection requirements.

### Verification

The protected historical object version
was subsequently retrieved successfully.

### Lessons Learned

Not every error indicates a system failure.

A rejected operation can demonstrate that
a security control is functioning correctly.

Governance mode can be bypassed by appropriately
authorized identities when explicitly requested.

## 10. INC-007: Markdown Preview Shortcut Failure

### Problem

The expected Markdown preview did not open
when the keyboard shortcut was used in VS Code.

### Investigation

The Markdown file was opened in the editor.

Alternative preview methods were examined.

### Root Cause

The precise reason the original keyboard shortcut
did not work was not conclusively established.

### Resolution

The VS Code Command Palette was opened using:

Ctrl + Shift + P

The following command was selected:

Markdown: Open Preview to the Side

### Verification

The Markdown source and formatted preview
were successfully displayed side by side.

### Lessons Learned

An alternative interface can be used to access
a feature when its keyboard shortcut fails.

Documentation should be visually inspected
before publication.

## 11. Diagnostic Command Reference

| Command | Diagnostic Purpose |
|---|---|
| aws sts get-caller-identity | Verify authenticated AWS identity |
| aws iam list-roles | Inspect IAM roles when authorized |
| aws s3 ls | Inspect S3 buckets and objects |
| aws s3api get-bucket-replication | Inspect replication configuration |
| aws s3api head-object | Inspect object metadata |
| aws s3api list-object-versions | Inspect historical object versions |
| aws s3api get-object | Retrieve an object or specific version |
| ls -lh | Inspect local files and file sizes |
| cat | Display file contents |
| sha256sum | Calculate file checksums |
| cmp | Compare files byte by byte |
| script -a -f | Record terminal activity |

## 12. Troubleshooting Decision Guide

### AWS CLI Command Fails

1. Read the complete error message.
2. Verify the AWS CLI profile.
3. Verify the authenticated identity.
4. Determine whether the issue involves
   authentication or authorization.
5. Inspect the resource configuration.
6. Correct the identified issue.
7. Repeat the operation when appropriate.
8. Verify the final result.

### S3 Object Does Not Replicate

1. Verify that the replication rule is enabled.
2. Verify source and destination bucket versioning.
3. Inspect the replication IAM role.
4. Verify the object matches the replication filter.
5. Inspect the object's replication status.
6. Review encryption and Object Lock requirements.
7. Allow for asynchronous replication.
8. Investigate failed replication events if available.

This procedure is a troubleshooting reference.
A replication failure was not observed in the
successful object replication tests.

## 13. Security Considerations

Troubleshooting must not compromise infrastructure
security or expose sensitive information.

The following practices are recommended:

- Use authorized IAM identities.
- Avoid unnecessary root account usage.
- Apply least-privilege access principles.
- Do not disable security controls simply to
  eliminate an error.
- Protect credentials and authentication tokens.
- Sanitize terminal logs and screenshots.
- Review configuration files before publication.

## 14. Evidence and Limitations

The incidents documented here are based on
observed terminal output, screenshots and
implementation activities.

Where a precise root cause was not established,
the uncertainty has been explicitly documented.

This document is a retrospective laboratory
troubleshooting report rather than a formal
production incident management record.

Incident resolution times and production service
availability metrics were not measured.

## 15. Key Technical Lessons

The project demonstrated the importance of:

- Reading and interpreting AWS error messages.
- Differentiating authentication from authorization.
- Understanding IAM service roles.
- Managing temporary AWS credentials.
- Verifying infrastructure configurations.
- Understanding expected security enforcement.
- Maintaining operational logs.
- Preserving technical evidence.
- Documenting troubleshooting procedures.
- Verifying outcomes after corrective actions.

## 16. Conclusion

The implementation provided practical experience
in diagnosing authentication problems, identifying
IAM permission restrictions, configuring AWS service
authorization and maintaining terminal logs.

The project also demonstrated that expected security
rejections must be distinguished from infrastructure
failures.

These troubleshooting activities supported the
successful implementation and validation of the
Amazon S3 cross-region data protection architecture.

## 17. Official References

- https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot.html
- https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html
- https://docs.aws.amazon.com/cli/latest/reference/login.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html
- https://code.visualstudio.com/docs/languages/markdown
