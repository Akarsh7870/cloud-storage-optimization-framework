# Cloud Storage Optimization Framework — MSc Thesis

Final-year MSc Cloud Computing research project, National College of Ireland.

## Problem
Cloud object storage bills grow quietly: duplicate files, uncompressed data and cold data sitting on hot storage tiers. This framework tackles all three while keeping data encrypted at rest.

## How it works
1. **Deduplication** — SHA-256 fingerprinting detects duplicate content before upload; only one physical copy is stored.
2. **Compression** — Gzip compression reduces object size before storage.
3. **Encryption** — AES-256 encryption with keys managed in AWS KMS.
4. **Lifecycle optimisation** — S3 lifecycle policies move infrequently accessed data to Glacier for cheaper long-term storage.

## Architecture
Built on AWS: **S3** (storage + lifecycle), **Lambda** (processing), **DynamoDB** (fingerprint/metadata index), **KMS** (key management), **EventBridge** and **Step Functions** (orchestration), **CloudWatch** (monitoring and logs).

## Testing
Evaluated with datasets up to 10 GB, measuring storage saved by deduplication and compression, processing time per object, and cost comparison against unoptimised S3 storage.
