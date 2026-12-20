# Architecture notes

Upload → EventBridge event → Step Functions workflow →
Lambda (hash + dedup check against DynamoDB) → Lambda (compress + encrypt) →
S3 (hot tier) → lifecycle rule → Glacier (cold tier after inactivity window).
Metadata (fingerprint, original name, storage location, encryption key id) is
kept in DynamoDB so retrieval can reverse the process transparently.
