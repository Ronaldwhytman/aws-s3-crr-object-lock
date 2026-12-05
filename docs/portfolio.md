
# AWS S3 Cross-Region Replication, Data Protection and Disaster Recovery

## 1. Professional Project Profile

**Engineer:** Chijioke Ronald Nwokocha

**Project Category:** Cloud Engineering, DevOps and Infrastructure Security

**Project Type:** Independent Hands-On Cloud Engineering Project

**Completion:** December 2026

**Cloud Provider:** Amazon Web Services (AWS)

**Repository:**
https://github.com/Ronaldwhytman/aws-s3-crr-object-lock

---

## 2. Executive Summary

This project demonstrates the design, implementation,
configuration, security, testing and documentation of a
geographically distributed object storage architecture
using Amazon Web Services.

The solution uses Amazon S3 Cross-Region Replication
(CRR), Object Lock, object versioning, IAM security
controls and server-side encryption to strengthen
data protection and disaster recovery capabilities.

The infrastructure was implemented using AWS CLI,
JSON configuration files, Bash, Ubuntu WSL and
Visual Studio Code.

The project also demonstrates professional version
control, infrastructure troubleshooting, technical
documentation and GitHub repository management.

---

## 3. Business Problem

Organizations increasingly depend on cloud storage
to maintain business-critical information.

Potential risks include:

- Accidental data deletion.
- Unauthorized object modification.
- Loss of historical file versions.
- Regional service disruptions.
- Inadequate disaster recovery procedures.
- Misconfigured access permissions.
- Insufficient data integrity validation.
- Inconsistent infrastructure documentation.

This project addresses these risks through a
multi-region storage architecture with automated
replication and protected object versions.

---

## 4. Project Objectives

- Implement geographically distributed cloud storage.
- Configure automated cross-region replication.
- Protect object versions against premature deletion.
- Implement object versioning.
- Configure secure IAM permissions.
- Enable server-side encryption.
- Validate historical object recovery.
- Simulate regional disaster recovery.
- Verify recovered data integrity.
- Document infrastructure implementation.
- Maintain professional Git version control.
- Publish sanitized project documentation to GitHub.

---

## 5. Technology Stack

| Technology | Purpose |
|---|---|
| Amazon Web Services | Cloud infrastructure provider |
| Amazon S3 | Object storage |
| S3 Cross-Region Replication | Automated regional replication |
| S3 Object Lock | Retention and deletion protection |
| S3 Versioning | Historical object preservation |
| AWS IAM | Authentication and authorization |
| AWS CLI | Command-line infrastructure management |
| JSON | Infrastructure configuration and IAM policies |
| Bash | Command execution and validation |
| Ubuntu WSL | Linux engineering environment |
| Visual Studio Code | Development and documentation |
| Git | Distributed version control |
| GitHub | Remote repository and portfolio hosting |
| Markdown | Technical documentation |
| Mermaid | Architecture visualization |
| SHA-256 | Data integrity validation |

---

## 6. Infrastructure Architecture

The architecture consists of two Amazon S3 buckets
located in separate AWS regions.

### Primary Region

- AWS Region: us-east-1
- Location: Northern Virginia
- Purpose: Primary object storage

### Secondary Region

- AWS Region: us-west-2
- Location: Oregon
- Purpose: Replicated object storage and recovery

### Architecture Diagram

```mermaid
flowchart TD
    A[Engineer Workstation]
    B[Ubuntu WSL and VS Code]
    C[AWS CLI]
    D[AWS IAM Authentication]
    E[Primary S3 Bucket - us-east-1]
    F[Secondary S3 Bucket - us-west-2]
    G[S3 Replication IAM Role]
    H[Historical Object Recovery]
    I[SHA-256 Integrity Validation]

    A --> B
    B --> C
    C --> D
    D -->|Authorized operations| E
    D -->|Authorized recovery| F
    G -.->|Replication permissions| E
    G -.->|Replication permissions| F
    E -->|Cross-Region Replication| F
    E --> H
    F --> H
    H --> I
```

Detailed architecture documentation:
[Architecture](architecture.md)

---

## 7. Engineering Responsibilities

The project involved the following engineering
responsibilities:

### Cloud Infrastructure Engineering

- Provisioned Amazon S3 storage resources.
- Configured geographically separated AWS regions.
- Enabled bucket versioning.
- Configured automated replication rules.
- Verified infrastructure configuration.

### Cloud Security Engineering

- Configured IAM authentication.
- Implemented an S3 replication service role.
- Configured IAM trust policies.
- Configured replication permissions.
- Configured scoped IAM PassRole permissions.
- Enabled Object Lock in Governance mode.
- Verified server-side encryption.
- Excluded sensitive authentication information
  from the public-facing repository content.

### DevOps Engineering

- Implemented infrastructure configurations
  through AWS CLI and JSON.
- Used Bash for infrastructure operations.
- Maintained project files in Ubuntu WSL.
- Used Git for version control.
- Configured a remote GitHub repository.
- Authenticated GitHub CLI access.
- Published committed project files to GitHub.
- Created structured technical documentation.

### Disaster Recovery Engineering

- Preserved historical object versions.
- Retrieved historical objects.
- Simulated recovery from a secondary AWS region.
- Compared recovered files using SHA-256.
- Performed byte-level file comparisons.
- Verified recovered data integrity.

---

## 8. Key Engineering Decisions

### Decision 1: Multi-Region Architecture

Two geographically separated AWS regions were
selected to reduce dependence on a single regional
storage location.

Cross-Region Replication provides asynchronous
replication of eligible objects between buckets.

### Decision 2: Object Versioning

Object versioning was enabled to preserve historical
versions when objects are updated.

This allows previous versions to be retrieved
without depending exclusively on the latest version.

### Decision 3: Object Lock

S3 Object Lock was configured in Governance mode
with a one-day default retention period.

This provided a practical demonstration of
retention-based deletion protection.

Governance retention can be bypassed by an
appropriately authorized principal using the
required bypass mechanism.

### Decision 4: IAM Service Role

A dedicated S3 replication role was configured
to allow Amazon S3 to perform replication operations.

This separates replication service permissions
from ordinary user operations.

### Decision 5: Command-Line Implementation

AWS CLI and JSON configuration files were selected
to demonstrate programmatic infrastructure management
rather than relying entirely on graphical interfaces.

### Decision 6: Data Integrity Validation

SHA-256 checksums and byte-level comparisons were
used to verify that recovered files matched the
original historical object content.

### Decision 7: Secure Version Control

Sensitive local configuration files, raw terminal
logs and authentication-related information were
excluded from the intended publication scope.

Sanitized configuration templates were prepared
for the GitHub repository.

---

## 9. Security Implementation

The implemented security controls included:

- IAM-based access management.
- IAM service role trust relationships.
- Scoped replication permissions.
- Scoped PassRole permissions.
- Multi-factor authentication.
- S3 Object Lock in Governance mode.
- Object versioning.
- SSE-S3 server-side encryption.
- Controlled repository publication.
- Sanitized configuration templates.
- Preliminary credential scanning.

The project demonstrates practical security controls
but does not constitute a formal security audit
or regulatory compliance certification.

Detailed security documentation:
[Security](security.md)

---

## 10. Testing and Validation

| Test | Observed Result |
|---|---|
| IAM authentication | Successful |
| Primary bucket provisioning | Successful |
| Secondary bucket provisioning | Successful |
| Object versioning | Enabled |
| Replication configuration | Successful |
| Automatic object replication | Successful |
| Server-side encryption | Verified |
| Object Lock retention | Verified |
| Protected version deletion attempt | Denied as expected |
| Historical version preservation | Successful |
| Historical object recovery | Successful |
| Cross-region version verification | Successful |
| Secondary-region recovery simulation | Successful |
| SHA-256 integrity comparison | Matching checksums |
| Byte-level file comparison | Identical files |

These results represent functional lab validation
and not production-scale performance testing.

Detailed testing documentation:
[Testing and Validation](testing.md)

---

## 11. Disaster Recovery Scenario

A historical version of a test object was preserved
in the primary S3 bucket.

An updated version of the same object was uploaded,
allowing S3 versioning to retain the original content.

The historical version was subsequently retrieved
from the primary region.

The replicated historical version was also retrieved
from the secondary region.

Both recovered files were compared using SHA-256
checksums and a byte-level comparison.

The validation confirmed that the recovered files
contained identical data.

This demonstrated the feasibility of recovering
historical replicated objects from a secondary
AWS region.

The exercise simulated regional recovery rather
than an actual AWS regional outage.

---

## 12. Troubleshooting Experience

### IAM Permission Error

An IAM ListRoles operation returned AccessDenied
because the operating IAM user lacked the
required permission.

The replication role was created through an
authorized administrative session rather than
unnecessarily expanding the operating user's
permissions.

### Expired AWS Authentication Session

An AWS CLI authentication session expired during
the implementation.

The session was reauthenticated and verified
using AWS STS identity validation.

### Object Lock Deletion Protection

An attempt to permanently delete a protected
object version returned AccessDenied.

This was the expected security behavior rather
than an infrastructure failure.

### GitHub CLI Browser Integration

GitHub CLI could not automatically launch a
browser from the Ubuntu WSL environment.

Authentication was completed manually using
the browser-based device authorization process.

### Git Terminal Pager

Lengthy Git output was displayed through a
terminal pager.

The pager was exited before additional shell
commands were executed.

Detailed troubleshooting documentation:
[Troubleshooting](troubleshooting.md)

---

## 13. Measurable Project Outcomes

| Metric | Observed Outcome |
|---|---|
| AWS regions configured | 2 |
| S3 buckets configured | 2 |
| Historical test object versions | 2 |
| Default Object Lock retention | 1 day |
| Initial Git commit file count | 17 |
| Historical recovery validation | Successful |
| SHA-256 checksum comparison | Matching |
| Byte-level comparison | Identical |
| Protected deletion test | Denied as expected |

No production availability percentages, cost
savings, recovery time guarantees or performance
improvements were measured during this project.

---

## 14. Business Value

The architecture demonstrates capabilities that
can support organizations in:

- Improving data resilience.
- Reducing accidental data loss risks.
- Preserving historical information.
- Supporting disaster recovery planning.
- Strengthening storage security.
- Improving infrastructure repeatability.
- Supporting operational troubleshooting.
- Maintaining technical documentation.
- Improving infrastructure knowledge transfer.

Potential industry applications include:

- Healthcare information systems.
- Financial services.
- Insurance platforms.
- Enterprise backup systems.
- Government records management.
- E-commerce platforms.
- Research data repositories.
- Business-critical document storage.

These are potential applications of the architecture,
not claims of actual commercial deployments.

---

## 15. Professional Skills Demonstrated

### Cloud Engineering

- AWS infrastructure provisioning.
- Multi-region storage architecture.
- Object storage management.
- Cloud resource configuration.
- Infrastructure validation.

### DevOps Engineering

- Linux command-line operations.
- Bash command execution.
- JSON configuration management.
- Git version control.
- GitHub repository management.
- Technical documentation.
- Infrastructure troubleshooting.

### Cloud Security

- Identity and access management.
- IAM service roles.
- Trust policies.
- Permission policies.
- Retention-based data protection.
- Encryption validation.
- Credential protection practices.

### Disaster Recovery

- Cross-region replication.
- Historical object recovery.
- Data integrity verification.
- Recovery procedure documentation.

---

## 16. Resume Project Description

### AWS S3 Cross-Region Replication and Disaster Recovery

Technologies: AWS S3, IAM, AWS CLI, Linux, Bash,
JSON, Git and GitHub.

- Designed and implemented a geographically
  distributed AWS S3 storage architecture across
  two AWS regions using automated Cross-Region
  Replication.

- Configured S3 Object Lock, WORM data protection,
  object versioning and server-side encryption
  to strengthen data protection and recovery.

- Configured IAM roles, trust policies and
  replication permissions to enable secure
  cross-region data replication.

- Simulated regional disaster recovery by
  retrieving historical object versions from
  a secondary AWS region and validating data
  integrity using SHA-256 checksums and
  byte-level comparisons.

- Documented infrastructure architecture,
  implementation, security configurations,
  troubleshooting, testing and cleanup procedures
  using Git and GitHub.

---

## 17. Technical Interview Introduction

I designed and implemented a multi-region AWS S3
storage solution focused on data protection,
infrastructure security and disaster recovery.

I provisioned two S3 buckets in Northern Virginia
and Oregon, configured object versioning and
implemented automated Cross-Region Replication.

I also configured IAM service roles, Object Lock
in Governance mode and verified server-side
encryption.

To validate disaster recovery, I retrieved a
historical object version from the secondary
region and compared it with the original using
SHA-256 checksums and byte-level comparisons.

The project was implemented using AWS CLI, JSON,
Bash and Ubuntu, with technical documentation
and version control maintained through GitHub.

---

## 18. Project Limitations

This project was implemented as a hands-on
engineering lab.

The following were outside its implementation scope:

- Production workload deployment.
- Actual regional outage testing.
- Automatic application failover.
- Production-scale load testing.
- Measured recovery time objective (RTO).
- Measured recovery point objective (RPO).
- S3 Replication Time Control.
- Formal regulatory compliance assessment.
- Automated Terraform provisioning.
- CI/CD-based infrastructure deployment.

Cross-region replication is asynchronous and
does not guarantee immediate object replication.

---

## 19. Future Enhancements

Potential future improvements include:

- Terraform-based infrastructure provisioning.
- GitHub Actions infrastructure pipelines.
- Automated infrastructure testing.
- Amazon CloudWatch monitoring.
- AWS CloudTrail auditing.
- S3 replication metrics and notifications.
- S3 Replication Time Control.
- Automated disaster recovery validation.
- AWS KMS encryption.
- Cross-account replication.
- Automated security scanning.
- Infrastructure cost monitoring.
- Formal RTO and RPO measurement.

These enhancements are proposed future work
and are not represented as completed features.

---

## 20. Supporting Documentation

- [Project README](../README.md)
- [Architecture](architecture.md)
- [Implementation](implementation.md)
- [Commands](commands.md)
- [Security](security.md)
- [Testing and Validation](testing.md)
- [Troubleshooting](troubleshooting.md)
- [Resource Cleanup](cleanup.md)

---

## 21. Official Technical References

- [AWS S3 Replication](https://docs.aws.amazon.com/AmazonS3/latest/userguide/replication.html)
- [AWS S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html)
- [AWS S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- [AWS IAM Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [AWS CLI Documentation](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html)
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Documentation](https://docs.github.com/)

---

## 22. Conclusion

This project demonstrates practical cloud engineering,
DevOps, infrastructure security, disaster recovery
and technical documentation capabilities.

It provides a reproducible learning reference for
implementing multi-region Amazon S3 storage with
automated replication, historical object preservation,
retention-based deletion protection and validated
data recovery.

The project forms part of an ongoing professional
Cloud Engineering and DevOps portfolio.
