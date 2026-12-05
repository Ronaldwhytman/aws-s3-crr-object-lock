
# AWS Cross-Region Replication and Object Lock

## Project Overview

This hands-on DevOps project demonstrates the implementation of a secure, geographically distributed object storage architecture using Amazon S3.

The project implements automated Cross-Region Replication (CRR), object versioning, WORM data protection, server-side encryption, and cross-region data recovery.

The infrastructure was configured and tested using AWS CLI, JSON configuration files, AWS IAM, Ubuntu WSL, Visual Studio Code, and the AWS Management Console.

## Business Problem

Organizations require reliable mechanisms to protect critical data against accidental deletion, unauthorized modification, data loss, and regional infrastructure disruptions.

This project addresses these requirements through automated replication, historical version preservation, retention policies, and geographically separated storage.

## Project Objectives

- Provision S3 buckets across two AWS regions.
- Implement automated Cross-Region Replication.
- Configure IAM roles and permissions.
- Enable S3 bucket versioning.
- Implement Object Lock in Governance mode.
- Verify WORM deletion protection.
- Verify server-side encryption.
- Recover historical object versions.
- Simulate cross-region disaster recovery.
- Validate recovered data using SHA-256 checksums.
- Document implementation and troubleshooting procedures.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Amazon S3 | Cloud object storage |
| AWS IAM | Identity and access management |
| AWS CLI | Programmatic infrastructure management |
| JSON | Replication configuration |
| Ubuntu | Linux working environment |
| WSL | Linux environment on Windows |
| Visual Studio Code | Code and configuration editing |
| Bash | Command execution and automation |
| HTML and CSS | Sample website content |
| SHA-256 | Data integrity verification |
| Markdown | Technical documentation |

## Infrastructure Configuration

| Component | Configuration |
|---|---|
| Primary region | us-east-1 (Northern Virginia) |
| Secondary region | us-west-2 (Oregon) |
| Replication | Cross-Region Replication |
| Versioning | Enabled |
| Object Lock | Enabled |
| Retention mode | Governance |
| Default retention | 1 day |
| Encryption | SSE-S3 (AES-256) |
| Storage class | Standard |
| Delete marker replication | Disabled |
| Project tag | Project=del-s12 |

## Architecture

The primary S3 bucket receives uploaded objects.

Amazon S3 assumes a dedicated IAM replication role to automatically replicate eligible objects to the secondary bucket in another AWS region.

Both buckets use versioning and Object Lock to preserve object versions and provide retention-based data protection.

Historical object versions can be retrieved directly from the secondary bucket for data recovery.

## Implementation Summary

1. Configured AWS CLI within Ubuntu WSL.
2. Configured IAM authentication and permissions.
3. Provisioned primary and secondary S3 buckets.
4. Enabled bucket versioning and Object Lock.
5. Created a dedicated S3 replication IAM role.
6. Created and validated a JSON replication configuration.
7. Applied the replication configuration using AWS CLI.
8. Created and uploaded sample HTML content.
9. Verified automatic cross-region replication.
10. Tested permanent deletion protection.
11. Created and recovered historical object versions.
12. Recovered an original object from the secondary region.
13. Verified recovered data integrity.
14. Validated infrastructure through the AWS Management Console.

## Testing and Validation

| Test | Result |
|---|---|
| AWS CLI authentication | Passed |
| Replication rule activation | Passed |
| Automatic object replication | Passed |
| Destination replication status | Passed |
| Server-side encryption verification | Passed |
| Object Lock retention verification | Passed |
| Protected version deletion rejection | Passed |
| Historical version preservation | Passed |
| Previous version recovery | Passed |
| Cross-region data recovery | Passed |
| SHA-256 checksum comparison | Passed |
| Byte-by-byte file comparison | Passed |
| AWS Console verification | Passed |

## Troubleshooting Experience

During implementation, the following operational issues were encountered and investigated:

- Expired AWS CLI authentication sessions.
- IAM permission restrictions.
- Terminal logging and output buffering.
- Replication service authorization requirements.
- Object version identification and recovery.
- Object Lock deletion restrictions.

Authentication failures were resolved through reauthentication.

Terminal logging was improved using the Linux script utility with append and flush options.

## Security Considerations

- IAM-based authentication and authorization.
- Temporary AWS CLI authentication sessions.
- Dedicated IAM replication role.
- Server-side encryption.
- Private S3 buckets.
- Version-specific retention protection.
- Exclusion of sensitive logs and credentials from version control.

Governance-mode retention can be bypassed by appropriately authorized users. It is not equivalent to Compliance-mode retention.

## Disaster Recovery Validation

A historical object version was retrieved directly from the secondary S3 bucket in Oregon.

The recovered object was compared against the corresponding version previously retrieved from the primary bucket in Northern Virginia.

SHA-256 checksums matched, and a byte-by-byte comparison confirmed that both recovered files were identical.

This demonstrated successful cross-region recovery and data integrity for the tested object.

The exercise simulated recovery from a secondary region. It did not involve an actual AWS regional outage or automated application failover.

## Project Documentation

- [Implementation Guide](docs/implementation.md)
- [Command Reference](docs/commands.md)
- [Troubleshooting Guide](docs/troubleshooting.md)
- [Testing and Validation](docs/testing.md)
- [Security Configuration](docs/security.md)
- [Architecture Documentation](docs/architecture.md)
- [Resource Cleanup](docs/cleanup.md)

## Skills Demonstrated

- AWS cloud infrastructure provisioning
- Cloud storage administration
- Infrastructure configuration through CLI and JSON
- Identity and access management
- Data protection and retention
- Cross-region replication
- Disaster recovery testing
- Data integrity validation
- Linux administration
- Infrastructure troubleshooting
- Technical documentation

## Project Status

Core infrastructure implementation and functional testing completed.

Technical documentation, architecture diagrams, repository publication, and resource cleanup are in progress.

## References

- [Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [S3 Replication](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html)
- [S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
- [AWS CLI Documentation](https://docs.aws.amazon.com/cli/)

# AWS Cross-Region Replication and Object Lock

## Project Overview

This hands-on DevOps project demonstrates the implementation of a secure, geographically distributed object storage architecture using Amazon S3.

The project implements automated Cross-Region Replication (CRR), object versioning, WORM data protection, server-side encryption, and cross-region data recovery.

The infrastructure was configured and tested using AWS CLI, JSON configuration files, AWS IAM, Ubuntu WSL, Visual Studio Code, and the AWS Management Console.

## Business Problem

Organizations require reliable mechanisms to protect critical data against accidental deletion, unauthorized modification, data loss, and regional infrastructure disruptions.

This project addresses these requirements through automated replication, historical version preservation, retention policies, and geographically separated storage.

## Project Objectives

- Provision S3 buckets across two AWS regions.
- Implement automated Cross-Region Replication.
- Configure IAM roles and permissions.
- Enable S3 bucket versioning.
- Implement Object Lock in Governance mode.
- Verify WORM deletion protection.
- Verify server-side encryption.
- Recover historical object versions.
- Simulate cross-region disaster recovery.
- Validate recovered data using SHA-256 checksums.
- Document implementation and troubleshooting procedures.

## Technologies and Tools

| Technology | Purpose |
|---|---|
| Amazon S3 | Cloud object storage |
| AWS IAM | Identity and access management |
| AWS CLI | Programmatic infrastructure management |
| JSON | Replication configuration |
| Ubuntu | Linux working environment |
| WSL | Linux environment on Windows |
| Visual Studio Code | Code and configuration editing |
| Bash | Command execution and automation |
| HTML and CSS | Sample website content |
| SHA-256 | Data integrity verification |
| Markdown | Technical documentation |

## Infrastructure Configuration

| Component | Configuration |
|---|---|
| Primary region | us-east-1 (Northern Virginia) |
| Secondary region | us-west-2 (Oregon) |
| Replication | Cross-Region Replication |
| Versioning | Enabled |
| Object Lock | Enabled |
| Retention mode | Governance |
| Default retention | 1 day |
| Encryption | SSE-S3 (AES-256) |
| Storage class | Standard |
| Delete marker replication | Disabled |
| Project tag | Project=del-s12 |

## Architecture

The primary S3 bucket receives uploaded objects.

Amazon S3 assumes a dedicated IAM replication role to automatically replicate eligible objects to the secondary bucket in another AWS region.

Both buckets use versioning and Object Lock to preserve object versions and provide retention-based data protection.

Historical object versions can be retrieved directly from the secondary bucket for data recovery.

## Implementation Summary

1. Configured AWS CLI within Ubuntu WSL.
2. Configured IAM authentication and permissions.
3. Provisioned primary and secondary S3 buckets.
4. Enabled bucket versioning and Object Lock.
5. Created a dedicated S3 replication IAM role.
6. Created and validated a JSON replication configuration.
7. Applied the replication configuration using AWS CLI.
8. Created and uploaded sample HTML content.
9. Verified automatic cross-region replication.
10. Tested permanent deletion protection.
11. Created and recovered historical object versions.
12. Recovered an original object from the secondary region.
13. Verified recovered data integrity.
14. Validated infrastructure through the AWS Management Console.

## Testing and Validation

| Test | Result |
|---|---|
| AWS CLI authentication | Passed |
| Replication rule activation | Passed |
| Automatic object replication | Passed |
| Destination replication status | Passed |
| Server-side encryption verification | Passed |
| Object Lock retention verification | Passed |
| Protected version deletion rejection | Passed |
| Historical version preservation | Passed |
| Previous version recovery | Passed |
| Cross-region data recovery | Passed |
| SHA-256 checksum comparison | Passed |
| Byte-by-byte file comparison | Passed |
| AWS Console verification | Passed |

## Troubleshooting Experience

During implementation, the following operational issues were encountered and investigated:

- Expired AWS CLI authentication sessions.
- IAM permission restrictions.
- Terminal logging and output buffering.
- Replication service authorization requirements.
- Object version identification and recovery.
- Object Lock deletion restrictions.

Authentication failures were resolved through reauthentication.

Terminal logging was improved using the Linux script utility with append and flush options.

## Security Considerations

- IAM-based authentication and authorization.
- Temporary AWS CLI authentication sessions.
- Dedicated IAM replication role.
- Server-side encryption.
- Private S3 buckets.
- Version-specific retention protection.
- Exclusion of sensitive logs and credentials from version control.

Governance-mode retention can be bypassed by appropriately authorized users. It is not equivalent to Compliance-mode retention.

## Disaster Recovery Validation

A historical object version was retrieved directly from the secondary S3 bucket in Oregon.

The recovered object was compared against the corresponding version previously retrieved from the primary bucket in Northern Virginia.

SHA-256 checksums matched, and a byte-by-byte comparison confirmed that both recovered files were identical.

This demonstrated successful cross-region recovery and data integrity for the tested object.

The exercise simulated recovery from a secondary region. It did not involve an actual AWS regional outage or automated application failover.

## Project Documentation

- [Implementation Guide](docs/implementation.md)
- [Command Reference](docs/commands.md)
- [Troubleshooting Guide](docs/troubleshooting.md)
- [Testing and Validation](docs/testing.md)
- [Security Configuration](docs/security.md)
- [Architecture Documentation](docs/architecture.md)
- [Resource Cleanup](docs/cleanup.md)

## Skills Demonstrated

- AWS cloud infrastructure provisioning
- Cloud storage administration
- Infrastructure configuration through CLI and JSON
- Identity and access management
- Data protection and retention
- Cross-region replication
- Disaster recovery testing
- Data integrity validation
- Linux administration
- Infrastructure troubleshooting
- Technical documentation

## Project Status

Core infrastructure implementation and functional testing completed.

Technical documentation, architecture diagrams, repository publication, and resource cleanup are in progress.

## References

- [Amazon S3 Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html)
- [S3 Replication](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html)
- [S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
- [AWS CLI Documentation](https://docs.aws.amazon.com/cli/)

---

## Professional Portfolio and Engineering Case Study

This project forms part of my professional Cloud Engineering
and DevOps portfolio, demonstrating hands-on experience in
AWS infrastructure, cloud security, multi-region storage,
disaster recovery, Linux and Git-based version control.

The professional case study provides a detailed overview of:

- Business problems and project objectives.
- Cloud infrastructure architecture.
- Engineering responsibilities and decisions.
- IAM security implementation.
- Cross-Region Replication.
- Object Lock and WORM data protection.
- Disaster recovery simulation.
- Testing and data integrity validation.
- Troubleshooting experience.
- Measurable project outcomes.
- Professional skills demonstrated.
- Technical interview preparation.
- Project limitations and future enhancements.

### View the Complete Professional Portfolio

[Professional Engineering Portfolio and Case Study](docs/portfolio.md)

### Professional Skills

`AWS` `Amazon S3` `IAM` `AWS CLI` `Linux` `Bash`
`JSON` `Git` `GitHub` `Cloud Security`
`Disaster Recovery` `Data Protection`
`Infrastructure Management` `Technical Documentation`
