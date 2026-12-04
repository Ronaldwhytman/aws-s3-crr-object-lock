
# AWS and Linux Command Reference Guide

## 1. Overview

This document provides a technical reference
for the Linux, Bash and AWS CLI commands
associated with the Amazon S3 Cross-Region
Replication and Object Lock project.

The commands cover:

- Local development environment management
- AWS authentication
- Cloud infrastructure provisioning
- Infrastructure configuration
- IAM authorization
- Object storage management
- Cross-region replication
- Object versioning
- WORM protection testing
- Disaster recovery
- Data integrity validation
- Terminal logging
- Technical documentation

Commands are organized by operational purpose.

This is a reconstructed command reference,
not a verbatim export of terminal history.

Resource creation and modification commands
should not be executed again against existing
infrastructure without reviewing their impact.

## 2. Execution Environment

The project was implemented using:

- Windows workstation
- Windows Subsystem for Linux (WSL)
- Ubuntu Linux
- Visual Studio Code
- Bash shell
- AWS CLI
- AWS Management Console

Unless otherwise stated, shell commands
are executed inside the Ubuntu terminal
within Visual Studio Code.

JSON, HTML and Markdown configurations
are written inside the VS Code editor.

## 3. Project Configuration

| Parameter | Value |
|---|---|
| Project | S3 Cross-Region Replication |
| Primary bucket | primary-web-crn-2026 |
| Secondary bucket | secondary-web-crn-2026 |
| Primary region | us-east-1 |
| Secondary region | us-west-2 |
| AWS CLI profile | devops-iam |
| Replication role | s3-crr-replication-role |
| Retention mode | Governance |
| Default retention | One day |
| Project tag key | Project |
| Project tag value | del-s12 |

Bucket names must be changed when reproducing
this project in another AWS environment.

AWS account identifiers and credentials
must not be copied into public documentation.

## 4. Linux Filesystem Commands

### 4.1 Display the current working directory

```bash
pwd
```

Purpose:

Displays the absolute path of the current
working directory.

Expected project directory:

/home/ronald/projects/s3-crr-object-lock

### 4.2 List files and directories

```bash
ls
```

Displays visible files and directories
in the current working directory.

```bash
ls -lh
```

Command components:

- ls: List directory contents.
- -l: Display detailed file information.
- -h: Display human-readable file sizes.

```bash
ls -la
```

The -a option includes hidden files,
such as .gitignore.

### 4.3 Create the project directory

```bash
mkdir -p ~/projects/s3-crr-object-lock
```

Command components:

- mkdir: Create a directory.
- -p: Create missing parent directories.
- ~: Current user's home directory.

### 4.4 Navigate into the project directory

```bash
cd ~/projects/s3-crr-object-lock
```

The cd command changes the shell's
current working directory.

### 4.5 Open the project in Visual Studio Code

```bash
code .
```

Command components:

- code: Launch Visual Studio Code.
- .: Represent the current directory.

### 4.6 Create project subdirectories

Equivalent directory creation command:

```bash
mkdir -p docs iam logs recovery screenshots website
```

Some project directories were created
through the VS Code graphical interface.

### 4.7 Create documentation files

```bash
touch README.md
touch docs/implementation.md
touch docs/architecture.md
touch docs/testing.md
touch docs/troubleshooting.md
touch docs/security.md
touch docs/commands.md
touch docs/cleanup.md
```

The touch command creates an empty file
if the specified file does not exist.

If the file already exists, touch normally
updates its timestamps without erasing
its contents.

### 4.8 Read file contents

```bash
cat website/index.html
```

The cat command displays the contents
of a file in the terminal.

### 4.9 Count lines in a file

```bash
wc -l README.md
```

Command components:

- wc: Word count utility.
- -l: Count newline characters.

This command was used to verify the
presence of documentation content.

It does not validate documentation accuracy.

## 5. Ubuntu Package Management

### 5.1 Refresh package information

```bash
sudo apt update
```

Command components:

- sudo: Execute with elevated privileges.
- apt: Ubuntu package management utility.
- update: Refresh available package information.

This command does not automatically
upgrade every installed package.

### 5.2 Verify AWS CLI installation

```bash
aws --version
```

Displays the installed AWS CLI version.

### 5.3 Locate the AWS CLI executable

```bash
which aws
```

Displays the executable path found
through the shell's PATH configuration.

## 6. AWS Authentication

### 6.1 Authenticate using browser-based login

```bash
aws login --remote \
  --profile devops-iam \
  --region us-east-1
```

Command components:

- aws: AWS Command Line Interface.
- login: Initiate AWS authentication.
- --remote: Use a browser-assisted remote
  authentication workflow.
- --profile: Specify a named CLI profile.
- --region: Specify the AWS region.

Authentication requires an AWS CLI version
that supports the login command.

Do not record or publish authorization codes,
session tokens or authentication credentials.

### 6.2 Verify the active AWS identity

```bash
aws sts get-caller-identity \
  --profile devops-iam
```

STS stands for Security Token Service.

This operation returns identity information
associated with the active credentials.

The response includes:

- UserId
- Account
- Arn

Actual account identifiers should be
sanitized before public publication.

### 6.3 Resolve an expired AWS session

Observed error:

Your session has expired.
Please reauthenticate using aws login.

Resolution:

Reauthenticate using the configured profile
and verify the active identity again.

Terminal recording should be stopped before
performing sensitive authentication actions.

## 7. IAM Authorization

### 7.1 Attempt to list IAM roles

```bash
aws iam list-roles \
  --profile devops-iam
```

Observed result:

AccessDenied

The laboratory IAM identity did not have
the required IAM role listing permission.

This demonstrated the difference between
authentication and authorization.

The replication role was subsequently
configured through the AWS Management Console
using an appropriately privileged identity.

## 8. S3 Bucket Provisioning

The following commands illustrate equivalent
bucket provisioning operations.

They are not instructions to recreate the
existing laboratory buckets.

### 8.1 Create the primary bucket

```bash
aws s3api create-bucket \
  --bucket primary-web-crn-2026 \
  --region us-east-1 \
  --object-lock-enabled-for-bucket \
  --profile devops-iam
```

The bucket is created in Northern Virginia.

### 8.2 Create the secondary bucket

```bash
aws s3api create-bucket \
  --bucket secondary-web-crn-2026 \
  --region us-west-2 \
  --create-bucket-configuration \
  LocationConstraint=us-west-2 \
  --object-lock-enabled-for-bucket \
  --profile devops-iam
```

The bucket is created in Oregon.

The location constraint identifies the
destination region for bucket creation.

### 8.3 List accessible S3 buckets

```bash
aws s3 ls \
  --profile devops-iam
```

Displays buckets available to the
authenticated identity.

### 8.4 Verify bucket region

```bash
aws s3api get-bucket-location \
  --bucket secondary-web-crn-2026 \
  --profile devops-iam
```

The expected location constraint is us-west-2.

For us-east-1, GetBucketLocation can
return a null location constraint.

## 9. S3 Versioning

### 9.1 Enable bucket versioning

Equivalent configuration command:

```bash
aws s3api put-bucket-versioning \
  --bucket primary-web-crn-2026 \
  --versioning-configuration Status=Enabled \
  --region us-east-1 \
  --profile devops-iam
```

Versioning preserves multiple versions
of an object stored under the same key.

### 9.2 Verify primary bucket versioning

```bash
aws s3api get-bucket-versioning \
  --bucket primary-web-crn-2026 \
  --region us-east-1 \
  --profile devops-iam
```

### 9.3 Verify secondary bucket versioning

```bash
aws s3api get-bucket-versioning \
  --bucket secondary-web-crn-2026 \
  --region us-west-2 \
  --profile devops-iam
```

Expected configuration:

```json
{
  "Status": "Enabled"
}
```

Versioning is required for S3 replication
and Object Lock.

## 10. S3 Resource Tagging

### 10.1 Apply project tags

Equivalent configuration command:

```bash
aws s3api put-bucket-tagging \
  --bucket primary-web-crn-2026 \
  --tagging '{"TagSet":[{"Key":"Project","Value":"del-s12"}]}' \
  --region us-east-1 \
  --profile devops-iam
```

This operation replaces the bucket's
existing tag set.

Existing tags must be reviewed before
using this command on other infrastructure.

### 10.2 Verify bucket tags

```bash
aws s3api get-bucket-tagging \
  --bucket primary-web-crn-2026 \
  --region us-east-1 \
  --profile devops-iam
```

Expected project tag:

Project=del-s12

AWS tag keys and values are case-sensitive.

## 11. S3 Object Lock

### 11.1 Configure default retention

Equivalent configuration command:

```bash
aws s3api put-object-lock-configuration \
  --bucket primary-web-crn-2026 \
  --object-lock-configuration \
  '{"ObjectLockEnabled":"Enabled","Rule":{"DefaultRetention":{"Mode":"GOVERNANCE","Days":1}}}' \
  --region us-east-1 \
  --profile devops-iam
```

The laboratory used Governance mode
with a one-day default retention period.

### 11.2 Verify primary retention configuration

```bash
aws s3api get-object-lock-configuration \
  --bucket primary-web-crn-2026 \
  --region us-east-1 \
  --profile devops-iam
```

### 11.3 Verify secondary retention configuration

```bash
aws s3api get-object-lock-configuration \
  --bucket secondary-web-crn-2026 \
  --region us-west-2 \
  --profile devops-iam
```

Expected configuration includes:

- ObjectLockEnabled: Enabled
- Mode: GOVERNANCE
- Days: 1

Governance retention can be bypassed
by appropriately authorized requests.

## 12. JSON Configuration Validation

### 12.1 Validate the replication configuration

```bash
python3 -m json.tool replication.json
```

Command components:

- python3: Python interpreter.
- -m: Execute a Python module.
- json.tool: JSON formatting and parsing utility.
- replication.json: Local configuration file.

This command validates JSON syntax.

It does not independently validate AWS
permissions, resource existence or the
complete AWS replication configuration schema.

## 13. Cross-Region Replication

### 13.1 Apply the replication configuration

```bash
aws s3api put-bucket-replication \
  --bucket primary-web-crn-2026 \
  --replication-configuration file://replication.json \
  --region us-east-1 \
  --profile devops-iam
```

Command components:

- s3api: Low-level S3 API operations.
- put-bucket-replication: Apply replication rules.
- --bucket: Identify the source bucket.
- --replication-configuration: Supply configuration.
- file://: Read configuration from a local file.
- --region: Specify the source AWS region.
- --profile: Select the authentication profile.

A successful request normally produces
no output.

The configuration must subsequently
be retrieved and verified.

### 13.2 Retrieve the replication configuration

```bash
aws s3api get-bucket-replication \
  --bucket primary-web-crn-2026 \
  --region us-east-1 \
  --profile devops-iam
```

Verified configuration included:

- Enabled replication rule
- Priority 1
- Entire bucket scope
- Destination bucket in us-west-2
- STANDARD storage class
- Disabled delete marker replication
- Dedicated IAM replication role

Replication configuration alone does
not establish successful object replication.

Object-level verification is required.

## 14. S3 Object Upload and Listing

### 14.1 Upload the HTML file

```bash
aws s3 cp website/index.html \
  s3://primary-web-crn-2026/index.html \
  --region us-east-1 \
  --profile devops-iam
```

Command components:

- s3: High-level S3 commands.
- cp: Copy a file.
- website/index.html: Local source file.
- s3://: Identify an S3 resource.
- primary-web-crn-2026: Destination bucket.
- index.html: Destination object key.

The HTML file was uploaded from Ubuntu
to the primary S3 bucket.

Uploading HTML does not automatically
create a publicly accessible website.

### 14.2 List primary bucket objects

```bash
aws s3 ls s3://primary-web-crn-2026/ \
  --region us-east-1 \
  --profile devops-iam
```

### 14.3 List secondary bucket objects

```bash
aws s3 ls s3://secondary-web-crn-2026/ \
  --region us-west-2 \
  --profile devops-iam
```

The replicated HTML object was verified
in the secondary bucket.

## 15. Object Metadata Verification

### 15.1 Inspect source object metadata

```bash
aws s3api head-object \
  --bucket primary-web-crn-2026 \
  --key index.html \
  --region us-east-1 \
  --profile devops-iam \
  --no-cli-pager
```

### 15.2 Inspect destination object metadata

```bash
aws s3api head-object \
  --bucket secondary-web-crn-2026 \
  --key index.html \
  --region us-west-2 \
  --profile devops-iam \
  --no-cli-pager
```

HeadObject retrieves object metadata
without downloading the object body.

Important metadata fields include:

| Field | Purpose |
|---|---|
| ContentLength | Object size in bytes |
| ContentType | Object media type |
| LastModified | Modification timestamp |
| VersionId | Unique object version identifier |
| ETag | Object entity tag |
| ServerSideEncryption | Encryption mechanism |
| ReplicationStatus | Replication state |
| ObjectLockMode | Retention mode |
| ObjectLockRetainUntilDate | Retention expiration |

Observed destination metadata included:

- ReplicationStatus: REPLICA
- ServerSideEncryption: AES256
- ObjectLockMode: GOVERNANCE

The ETag should not universally be
interpreted as an MD5 checksum.

## 16. Replication Status Interpretation

| Status | Meaning |
|---|---|
| PENDING | Replication has not completed |
| COMPLETED | Source object replication completed |
| FAILED | Replication failed |
| REPLICA | Object is a replicated copy |

S3 replication operates asynchronously.

A newly uploaded object might not
immediately appear in the destination.

## 17. WORM Protection Testing

### 17.1 Create a disposable test file

```bash
echo "This file is protected by AWS S3 Object Lock." \
  > website/worm-test.txt
```

The echo command writes text.

The > operator redirects output into a file,
replacing existing local file contents.

### 17.2 Upload the test object

```bash
aws s3 cp website/worm-test.txt \
  s3://primary-web-crn-2026/worm-test.txt \
  --region us-east-1 \
  --profile devops-iam
```

### 17.3 Inspect retention metadata

```bash
aws s3api head-object \
  --bucket primary-web-crn-2026 \
  --key worm-test.txt \
  --region us-east-1 \
  --profile devops-iam \
  --no-cli-pager
```

The object metadata was inspected before
attempting permanent deletion.

### 17.4 Capture the current object version ID

```bash
VERSION_ID=$(aws s3api head-object \
  --bucket primary-web-crn-2026 \
  --key worm-test.txt \
  --region us-east-1 \
  --profile devops-iam \
  --query VersionId \
  --output text \
  --no-cli-pager)
```

Command components:

- VERSION_ID: Bash variable.
- $(...): Command substitution.
- --query: Extract a specific response field.
- --output text: Return plain text.

Display the stored value:

```bash
echo "$VERSION_ID"
```

### 17.5 Test permanent deletion protection

WARNING:

The following command is destructive
if the object is not protected by
active retention.

It was used only against a disposable
test object during the controlled test.

Do not repeat it against an expired
retention period or important data.

```bash
aws s3api delete-object \
  --bucket primary-web-crn-2026 \
  --key worm-test.txt \
  --version-id "$VERSION_ID" \
  --region us-east-1 \
  --profile devops-iam \
  --no-cli-pager
```

Observed result:

AccessDenied because object protected
by object lock.

The request did not include a governance
retention bypass.

The rejection demonstrated that active
Object Lock protection operated as expected
for the tested deletion request.

### 17.6 Verify protected version survival

```bash
aws s3api head-object \
  --bucket primary-web-crn-2026 \
  --key worm-test.txt \
  --version-id "$VERSION_ID" \
  --region us-east-1 \
  --profile devops-iam \
  --no-cli-pager
```

A successful metadata response confirms
that the specified object version exists.

The historical version was subsequently
retrieved successfully during recovery testing.

## 18. Multiple-Version Testing

### 18.1 Modify the local test file

```bash
echo "Version 2: Testing AWS S3 object versioning." \
  > website/worm-test.txt
```

This changes the local file.

It does not modify AWS until the file
is uploaded again.

### 18.2 Upload the modified file

```bash
aws s3 cp website/worm-test.txt \
  s3://primary-web-crn-2026/worm-test.txt \
  --region us-east-1 \
  --profile devops-iam
```

Uploading under the same object key
creates a new version in a versioned bucket.

The historical object version is preserved.

### 18.3 List primary bucket versions

```bash
aws s3api list-object-versions \
  --bucket primary-web-crn-2026 \
  --prefix worm-test.txt \
  --region us-east-1 \
  --profile devops-iam \
  --no-cli-pager
```

### 18.4 List secondary bucket versions

```bash
aws s3api list-object-versions \
  --bucket secondary-web-crn-2026 \
  --prefix worm-test.txt \
  --region us-west-2 \
  --profile devops-iam \
  --no-cli-pager
```

Both versions were verified in both
AWS regions.

Observed object sizes:

- Original version: 46 bytes
- Modified version: 45 bytes

### 18.5 Display a readable version table

```bash
aws s3api list-object-versions \
  --bucket primary-web-crn-2026 \
  --prefix worm-test.txt \
  --region us-east-1 \
  --profile devops-iam \
  --query 'Versions[?Key==`worm-test.txt`].{Version:VersionId,Latest:IsLatest,Size:Size}' \
  --output table \
  --no-cli-pager
```

The --query option uses JMESPath
expressions to filter AWS CLI responses.

The --output table option presents
the selected fields in a readable table.

## 19. Historical Version Recovery

### 19.1 Create the recovery directory

```bash
mkdir -p recovery
```

### 19.2 Identify a historical version

```bash
OLD_VERSION_ID=$(aws s3api list-object-versions \
  --bucket primary-web-crn-2026 \
  --prefix worm-test.txt \
  --region us-east-1 \
  --profile devops-iam \
  --query 'Versions[?Key==`worm-test.txt` && IsLatest==`false`].VersionId | [0]' \
  --output text \
  --no-cli-pager)
```

This query selects the first matching
noncurrent version.

It was appropriate for the controlled
two-version laboratory exercise.

Production recovery should select a version
using an explicitly verified identifier
or recovery timestamp.

### 19.3 Display the selected version ID

```bash
echo "$OLD_VERSION_ID"
```

Verify that the returned identifier is
valid and is not empty or None.

### 19.4 Download the historical version

```bash
aws s3api get-object \
  --bucket primary-web-crn-2026 \
  --key worm-test.txt \
  --version-id "$OLD_VERSION_ID" \
  --region us-east-1 \
  --profile devops-iam \
  --no-cli-pager \
  recovery/worm-test-v1.txt
```

The GetObject operation retrieves
the selected historical object version.

The final argument specifies the
local destination file.

### 19.5 Verify recovered contents

```bash
cat recovery/worm-test-v1.txt
```

Observed original content:

This file is protected by AWS S3 Object Lock.

The historical version was recovered
without replacing the current S3 version.

## 20. Cross-Region Disaster Recovery

### 20.1 Create the disaster recovery directory

```bash
mkdir -p recovery/disaster-recovery
```

### 20.2 Identify the historical replica

```bash
DR_VERSION_ID=$(aws s3api list-object-versions \
  --bucket secondary-web-crn-2026 \
  --prefix worm-test.txt \
  --region us-west-2 \
  --profile devops-iam \
  --query 'Versions[?Key==`worm-test.txt` && IsLatest==`false`].VersionId | [0]' \
  --output text \
  --no-cli-pager)
```

### 20.3 Verify the selected replica version

```bash
echo "$DR_VERSION_ID"
```

### 20.4 Retrieve the historical replica

```bash
aws s3api get-object \
  --bucket secondary-web-crn-2026 \
  --key worm-test.txt \
  --version-id "$DR_VERSION_ID" \
  --region us-west-2 \
  --profile devops-iam \
  --no-cli-pager \
  recovery/disaster-recovery/worm-test-v1.txt
```

The file was retrieved directly from
the secondary AWS region.

No primary bucket download was required
for this specific retrieval operation.

### 20.5 Display the recovered replica

```bash
cat recovery/disaster-recovery/worm-test-v1.txt
```

Observed content matched the historical
version previously recovered from
the primary region.

This exercise simulated regional recovery.

An actual AWS regional outage was
not induced.

## 21. Data Integrity Verification

### 21.1 Calculate SHA-256 checksums

```bash
sha256sum recovery/worm-test-v1.txt \
  recovery/disaster-recovery/worm-test-v1.txt
```

SHA-256 generates a 256-bit cryptographic
hash represented by 64 hexadecimal characters.

The two recovered files produced
matching SHA-256 checksums.

### 21.2 Compare files byte by byte

```bash
cmp -s recovery/worm-test-v1.txt \
  recovery/disaster-recovery/worm-test-v1.txt \
  && echo "PASS: Files are identical" \
  || echo "FAIL: Comparison unsuccessful"
```

Command components:

- cmp: Compare two files byte by byte.
- -s: Suppress normal comparison output.
- &&: Execute the next command if successful.
- ||: Execute the next command if unsuccessful.

Observed result:

PASS: Files are identical

The checksum and byte comparison
confirmed that the tested historical
files were identical.

This result applies to the files tested,
not every possible object in the buckets.

## 22. Terminal Logging

### 22.1 Export shell command history

```bash
history > logs/command-history.txt
```

The history command displays available
Bash command history.

The > operator writes the output
into the specified file.

Shell history may be incomplete and
does not contain all command output.

### 22.2 Start terminal recording

```bash
script -a -f logs/terminal-output.log
```

Command components:

- script: Record a terminal session.
- -a: Append to an existing log.
- -f: Flush recorded output promptly.
- logs/terminal-output.log: Destination file.

### 22.3 Stop terminal recording

```bash
exit
```

When executed inside the shell started
by script, exit ends that recording session.

### 22.4 Verify log files

```bash
ls -lh logs/
```

Raw terminal recordings may contain
credentials, authentication codes and
terminal control characters.

They must remain private and must be
sanitized before public distribution.

## 23. Bash Command Operators

| Operator | Meaning |
|---|---|
| > | Redirect output and replace file contents |
| >> | Append output to a file |
| && | Execute next command after success |
| \|\| | Execute next command after failure |
| $(...) | Substitute command output |
| $VARIABLE | Access a variable value |
| ~ | User home directory |
| . | Current directory |
| .. | Parent directory |

A backslash at the end of a shell line
continues the command onto the next line.

## 24. Common AWS CLI Parameters

| Parameter | Purpose |
|---|---|
| --profile | Select named credentials |
| --region | Specify AWS region |
| --bucket | Identify an S3 bucket |
| --key | Identify an S3 object |
| --prefix | Filter object keys by prefix |
| --version-id | Select a specific version |
| --query | Filter response data |
| --output json | Return JSON output |
| --output text | Return plain text |
| --output table | Return formatted table |
| --no-cli-pager | Disable interactive output paging |

## 25. AWS CLI Operations and HTTP APIs

AWS CLI provides a command-line interface
for interacting with AWS service APIs.

| AWS CLI operation | Underlying S3 operation |
|---|---|
| create-bucket | CreateBucket |
| put-bucket-replication | PutBucketReplication |
| get-bucket-replication | GetBucketReplication |
| head-object | HeadObject |
| get-object | GetObject |
| delete-object | DeleteObject |
| list-object-versions | ListObjectVersions |
| get-bucket-versioning | GetBucketVersioning |

The CLI handles request construction,
authentication, signing and response processing.

High-level commands such as aws s3 cp
may perform multiple underlying API operations.

## 26. Troubleshooting Reference

| Problem | Diagnostic or resolution |
|---|---|
| Expired AWS session | aws login |
| Incorrect AWS identity | aws sts get-caller-identity |
| IAM authorization failure | Review IAM permissions |
| Invalid JSON syntax | python3 -m json.tool |
| Missing replicated object | Inspect replication status |
| Historical version required | list-object-versions |
| Object Lock deletion rejection | Inspect retention metadata |
| Log output buffering | script -a -f |
| File integrity verification | sha256sum and cmp |

## 27. Operational Safety

Before executing infrastructure commands:

1. Verify the active AWS identity.
2. Confirm the AWS account and region.
3. Confirm the target resource.
4. Understand the requested operation.
5. Review existing resource configuration.
6. Identify potentially destructive actions.
7. Protect authentication credentials.
8. Verify the result after execution.
9. Document errors and resolutions.
10. Review resource costs.

Commands that modify infrastructure
should not be treated as harmless
documentation verification commands.

## 28. Official References

- https://docs.aws.amazon.com/cli/latest/reference/
- https://docs.aws.amazon.com/cli/latest/reference/s3/
- https://docs.aws.amazon.com/cli/latest/reference/s3api/
- https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html
- https://docs.aws.amazon.com/AmazonS3/latest/API/Welcome.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html
- https://www.gnu.org/software/coreutils/manual/
- https://docs.python.org/3/library/json.html

## 29. Conclusion

This command reference documents the
operational techniques associated with
the AWS Cross-Region Replication and
Object Lock laboratory.

The project demonstrated practical skills
in Linux administration, AWS authentication,
API-based infrastructure configuration,
cloud storage management, security validation,
historical data recovery and troubleshooting.

The documented commands provide a reusable
foundation for future AWS infrastructure
and DevOps projects.
