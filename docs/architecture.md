
# System Architecture

## 1. Architecture Overview

This project implements a geographically distributed Amazon S3
storage architecture for data protection, historical version
preservation, and disaster recovery.

## 2. Architecture Diagram

```mermaid
flowchart TD
    A["Local Workstation - Windows and Ubuntu WSL"]
    B["VS Code and AWS CLI"]
    C["AWS IAM Authentication"]
    D["Primary S3 Bucket - us-east-1"]
    E["Secondary S3 Bucket - us-west-2"]
    F["S3 Replication IAM Role"]
    G["Historical Version Recovery"]
    H["SHA-256 Integrity Verification"]

    A --> B
    B -->|Authenticated API requests| C
    C -->|Authorized operations| D
    D -->|Cross-Region Replication| E
    F -.->|Replication permissions| D
    F -.->|Replication permissions| E
    D --> G
    E --> G
    G --> H
```

## 3. Infrastructure Components

| Component | Purpose |
|---|---|
| Ubuntu WSL | Local Linux execution environment |
| Visual Studio Code | Code and documentation editor |
| AWS CLI | Programmatic AWS resource management |
| AWS IAM | Authentication and authorization |
| Primary S3 bucket | Original object storage |
| Secondary S3 bucket | Geographically separated replica storage |
| S3 Versioning | Historical object version preservation |
| S3 Object Lock | Protection against unauthorized permanent deletion |
| Cross-Region Replication | Automatic asynchronous object replication |
| AES-256 encryption | Server-side data encryption |
| SHA-256 checksum | Recovered file integrity verification |

## 4. Regional Architecture

### Primary Region

- Region: us-east-1
- Location: Northern Virginia
- Storage class: S3 Standard
- Versioning: Enabled
- Object Lock: Enabled
- Retention mode: Governance
- Default retention: 1 day

### Secondary Region

- Region: us-west-2
- Location: Oregon
- Storage class: S3 Standard
- Versioning: Enabled
- Object Lock: Enabled
- Retention mode: Governance
- Default retention: 1 day

## 5. Data Flow

1. Files are created locally using Visual Studio Code.
2. AWS CLI authenticates using an authorized IAM identity.
3. Files are uploaded to the primary S3 bucket.
4. Amazon S3 assumes the configured replication IAM role.
5. Eligible object versions are replicated to the secondary bucket.
6. Historical object versions remain available for recovery.
7. Files can be retrieved directly from the secondary region.
8. SHA-256 checksums and byte comparisons verify recovered data.

## 6. Security Architecture

- IAM-based access control
- Temporary CLI authentication credentials
- Multi-factor authentication
- Server-side encryption using SSE-S3
- Object version retention
- Governance-mode deletion protection
- Private bucket access
- Dedicated replication service role

## 7. Disaster Recovery Validation

The disaster recovery exercise retrieved a historical object
version directly from the secondary S3 bucket.

The recovered file was compared with the historical version
previously retrieved from the primary bucket.

Validation results:

- Historical object retrieval: Successful
- SHA-256 checksum comparison: Matching
- Byte-by-byte file comparison: Passed

## 8. Architecture Limitations

- Replication is asynchronous.
- Automatic application failover was not implemented.
- Replication Time Control was not configured.
- Governance retention can be bypassed by explicitly authorized users.
- Recovery time and recovery point objectives were not measured.
- The disaster recovery exercise simulated regional recovery;
  an actual AWS regional outage was not induced.
- This architecture is a practical laboratory implementation,
  not a fully production-certified disaster recovery platform.
