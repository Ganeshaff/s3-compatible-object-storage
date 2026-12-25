
# S3-Compatible Object Storage Using MinIO and Docker

A hands-on Cloud Engineering project demonstrating how to deploy and manage an S3-compatible object storage service using MinIO AIStor, Docker, and Linux.

> This is a local S3-compatible storage project, not an actual AWS S3 deployment.

## Project Overview

The objective of this project was to build a private object storage environment, practice basic S3 operations, and verify data integrity and persistence.

### Technologies Used

- Linux — Ubuntu 22.04 on WSL2
- Docker Engine
- MinIO AIStor
- S3-compatible object storage
- Windows 11
- SHA-256 checksum verification

## Architecture

```text
        Windows 11 Laptop
                |
                v
          Ubuntu (WSL2)
                |
                v
         Docker Container
                |
                v
          MinIO AIStor
          /           \
         /             \
 S3 API :9000     Console :9001
         \             /
          \           /
          Persistent Storage
             D: Drive
```

## Implementation

1. Configured Ubuntu using Windows Subsystem for Linux (WSL2).
2. Installed and tested Docker Engine.
3. Organized project storage on the Windows D: drive.
4. Downloaded the MinIO AIStor container image.
5. Configured private directories and a separate license file.
6. Deployed MinIO using Docker with restricted container privileges.
7. Accessed the MinIO management dashboard.
8. Created a private bucket named `cloud-project`.
9. Uploaded and downloaded a sample text file.
10. Compared SHA-256 checksums to verify data integrity.
11. Restarted the Docker container and confirmed that the stored object remained available.
12. Practiced deleting a test object.

## Security Configuration

The local environment was configured with:

- Localhost-only network access for ports 9000 and 9001.
- A non-root Docker container user.
- Dropped Linux capabilities.
- Disabled privilege escalation.
- Private Linux directory permissions.
- Read-only license file mounting.
- Anonymous bucket access disabled.
- Custom administrator credentials.

Passwords and license files are not stored in this repository.

## Testing and Validation

| Test | Result |
|---|---|
| Docker container startup | Passed |
| MinIO dashboard access | Passed |
| Storage bucket creation | Passed |
| Object upload | Passed |
| Object download | Passed |
| SHA-256 integrity verification | Passed |
| Container restart | Passed |
| Persistent storage verification | Passed |
| Sample object deletion | Completed |

### Data Integrity Test

The original sample file and downloaded copy produced matching SHA-256 checksums.

**Result:** The file contents remained unchanged during the upload and download test.

## Object Storage Operations

| Operation | S3 API |
|---|---|
| Create bucket | CreateBucket |
| Upload object | PutObject |
| List objects | ListObjectsV2 |
| Download object | GetObject |
| Delete object | DeleteObject |

These operations were practiced through the MinIO web console.



## Project Screenshots

### 1. MinIO Dashboard
![MinIO Dashboard](assets/01-minio-dashboard.png.png)

### 2. Docker Container Deployment
![Running MinIO Docker Container](assets/02-docker-container.png.png)

### 3. SHA-256 Data Integrity Verification
![Matching SHA-256 Checksums](assets/03-data-integrity.png.png)



## Skills Demonstrated

- Linux system administration
- Docker container deployment
- Object storage concepts
- S3-compatible APIs
- Storage persistence
- Linux file permissions
- Basic container security
- Network port configuration
- Data integrity verification
- Troubleshooting

## Limitations

- This is a local learning environment, not a production deployment.
- It does not use an actual AWS S3 account.
- Server-side bucket encryption was not enabled.
- Local HTTP endpoints were used; TLS was not configured.
- Full container vulnerability scanning and image-signature verification were not completed.
- High availability, automated backups, and monitoring were not configured.

## Future Improvements

- Practice object storage operations using an S3-compatible CLI.
- Add sanitized screenshots and an architecture diagram.
- Implement monitoring and health checks.
- Explore TLS and least-privilege access.
- Practice backup and recovery.

---

**Author:** Ganesh Kumar S.

**Project:** Cloud Engineering Hands-on Lab
